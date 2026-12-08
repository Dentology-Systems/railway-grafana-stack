# Grafana Stack on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/8TLSQD?referralCode=IFlm92)

## What is this template

This template deploys a complete Grafana observability stack on Railway with just one click! The stack includes four integrated services:

- **Grafana**: The leading open-source analytics and monitoring solution
- **Loki**: A horizontally-scalable, highly-available log aggregation system
- **Prometheus**: A powerful metrics collection and alerting system
- **Tempo**: A high-scale distributed tracing backend

This template is perfect for teams who need a comprehensive observability solution for their railway project without the hassle of manual configuration and infrastructure management.

### Key Features

- **Pre-configured Integration**: _All services come pre-connected_, so Grafana is ready to query your data immediately.
- **Persistent Storage**: All four services use Railway volumes to ensure your data, dashboards, and configurations persist between updates and deploys.
- **Version Control**: Pin specific Docker image versions for each service using environment variables.
- **Customizable**: Fork the repository to customize configuration files for any service. You can take full control and edit anything you'd need to as you scale.
- **One-Click Deploy**: Get a complete Grafana-based observability stack running in minutes.

---

## Dentology fork — deployment notes

> This fork (`Dentology-Systems/railway-grafana-stack`) runs on Railway inside the **Dentology** project. Beyond the upstream template it adds a **combined telemetry proxy**, an **Alloy buffer**, **bucket storage** for logs and traces, **per-tRPC-endpoint metrics** via Tempo's metrics-generator, and several Railway-specific fixes. This section documents how it's wired, what it costs, and the gotchas we hit, so they don't bite again. The reason for each individual setting is in a comment next to it in the service's config file.

### How telemetry flows

`dentology-app` runs on **Vercel** (not Railway), so it can't reach Railway's IPv6 private network directly. It ships telemetry to a public, authenticated **combined proxy**, which forwards pushes to **Alloy** over the private network. Alloy queues them in memory and retries until Loki or Tempo accepts them, so a restart of either loses nothing.

```
dentology-app (Vercel)
  │  traces:  POST ${OTEL_HOST}/v1/traces           (app/lib/otel.ts; OTEL_HOST + OTEL_API_KEY)
  │  logs:    POST ${LOKI_HOST}/loki/api/v1/push    (pino-loki; LOKI_HOST + LOKI_API_KEY)
  ▼   (public, X-API-Key auth)
dentology-telemetry-proxy.up.railway.app  ← Caddy (telemetry-proxy/), validates X-API-Key
  │  /v1/traces, /loki/api/v1/push ─▶ alloy.railway.internal   (alloy/config.alloy)
  │  /tempo/*  (TraceQL queries)   ─▶ tempo.railway.internal:3200
  │  /loki/*   (LogQL queries)     ─▶ loki.railway.internal:3100
  ▼
Alloy ─▶ Loki  ─▶ bucket `loki-logs`
      └▶ Tempo ─▶ bucket `tempo-traces`
         Tempo ─(metrics-generator, remote_write)─▶ Prometheus ─▶ Grafana
```

App-side env vars (set in **Vercel**); telemetry only ships when `NODE_ENV==='production'` and the vars are set:

| Signal | Code | Env vars | Endpoint |
|--------|------|----------|----------|
| Traces | `apps/dentology/app/lib/otel.ts` (OTLP HTTP) | `OTEL_HOST`, `OTEL_API_KEY` | `${OTEL_HOST}/v1/traces` |
| Logs | `apps/dentology/app/lib/log.ts`, `libs/shared/logger/` (pino-loki) | `LOKI_HOST`, `LOKI_API_KEY` | `${LOKI_HOST}/loki/api/v1/push` |

Both `OTEL_HOST` and `LOKI_HOST` point at the **same** combined proxy domain. The app drops two kinds of trace span that only repeat their parent before sending them (`isDuplicateSpan` in `otel.ts`, ~30% of all spans).

### The combined telemetry proxy (`telemetry-proxy/`)

A single pinned **Caddy** service that path-routes and authenticates. Every request needs `X-API-Key: $API_KEY`; `/health` is open for Railway's healthcheck. The routes are in `telemetry-proxy/Caddyfile`.

It replaced two hand-rolled **Bun-function** proxies that cached DNS / reused dead keep-alive connections and so **got stuck (15s timeouts → 502) after any Tempo/Loki redeploy**, needing manual restarts. Caddy's Go transport re-resolves DNS and retries dead connections, so it self-heals.

### The Alloy buffer (`alloy/`)

The app's senders give up after a few seconds, so anything pushed while Loki or Tempo restarted used to be lost. Alloy accepts every push at once and retries for up to ~1h. The queues live **in memory** (256 MiB for logs, 3 GiB for traces, about an hour of outage at Dec 2026 volume) and only use that memory while Loki or Tempo is down. A redeploy of Alloy itself drains its queues within 30s (`drainingSeconds` in `alloy/railway.json`). A disk-backed queue would need a volume, which Railway bills whether it is used or not.

### Storage and retention

| | Where | Kept | Volume holds |
|---|---|---|---|
| Logs (Loki) | bucket `loki-logs` | indefinitely (no retention set) | WAL and index caches |
| Traces (Tempo) | bucket `tempo-traces` | 90 days (`block_retention: 2160h`) | WAL and metrics-generator state |
| Metrics (Prometheus) | its volume | Prometheus default (15 days) | the TSDB |

Logs start on **25 May 2026**; everything earlier was lost, because Loki used to write chunks to the container's temporary disk, which every restart wiped. Logs from 25 May to 1 Dec 2026 were exported before the move to the bucket and pushed back in; they carry an extra label `source="archive"` (Loki rejects lines more than 1h older than the newest in their stream, and the live streams were at "now"). The raw export and its scripts are in Google Drive, "Loki log archive 2026-05-25 to 2026-12-01". Lines from 25 Aug 2026 02:43–02:45 UTC appear twice.

### Cost (Railway billing)

What drives the bill, and the traps we found:

- **Memory dominates.** RAM is ~$10/GB-month, and Railway counts the kernel's **page cache** as memory. Loki and Tempo used to keep their data on volumes, and reading it filled the page cache, which was billed. Moving the data to buckets removed most of that.
- **Uploads to a bucket are billed as egress** ($0.05/GB), because buckets are not on the private network. Bucket storage itself is cheap ($0.015/GB-month) and reading from it is free. Tempo is the big uploader: with the default 30s blocks, compaction re-uploaded each hour's traces through ~5 levels, ~1.3 GB/h on a weekday. `tempo.yml` now cuts 5m blocks.
- **Go runtimes hold freed memory** inside transparent huge pages, so it stays billed. Prometheus sat at ~3 GB for ~0.3 GB of live heap until `GODEBUG=disablethp=1` (`prometheus/dockerfile`).
- **Memory limits live in Railway, not in this repo.** As of Dec 2026, Prometheus is capped at **1 GB**; every other service runs at the plan's 32 GB ceiling. Railway applies a limit change live, without a redeploy.

The bill was ~$177/month in the 25 Oct–25 Nov 2026 cycle, mostly memory: Tempo $89, Loki $45, Prometheus $26.

After the moves to buckets, the Prometheus cap, Tempo's 5m blocks and the app's duplicate-span filter, the 24h to 3 Dec 2026 19:30 UTC ran at **~$57/month**: Tempo $31 (about half bucket uploads at ~0.4 GB/h, ~1 GB/h in working hours; half memory), Prometheus $9, Grafana $7, Loki $5, Alloy $2, proxy $1. Bucket storage is on top and grows: `tempo-traces` held 31 GB two days after Tempo moved to it, so 90 days of traces may approach ~1 TB (~$15/month at $0.015/GB); `loki-logs` held 26.5 GB for six months of logs. On a volume ($0.15/GB-month) the same traces would cost ten times as much to store, before the page cache.

### Inspecting the services

- **Tempo and Alloy images have no shell**, so `railway ssh` into them gets nowhere. Their HTTP endpoints are reachable from the Prometheus container, which has busybox `wget`:
  `railway ssh --service prometheus -- sh -c 'wget -qO- http://tempo.railway.internal:3200/metrics'` (or `/status/config` for the running config).
- **Per-service cost and resource metrics** come from Railway's internal GraphQL API (`https://backboard.railway.com/graphql/internal`), called from a signed-in browser tab: `usage(workspaceId, measurements, groupBy: [SERVICE_ID], …)` for cost per service, `metrics(serviceId, environmentId, …)` for memory/CPU over time, and `serviceInstanceLimits` / `serviceInstanceLimitsUpdate` to read or set limits. The CLI's token is refused for these.
- **Buckets** are managed with `railway bucket list|info|credentials`.

### Per-tRPC-endpoint metrics (Tempo metrics-generator)

There is **no "aggregation plugin"** — RED metrics per endpoint come from **Tempo's metrics-generator**, configured in `tempo/tempo.yml`:

- processors are enabled per-tenant via the **`overrides`** block — defining the `metrics_generator` block alone does nothing
- it **remote-writes** to Prometheus (`metrics_generator.storage.remote_write`)
- Prometheus must accept it (`--web.enable-remote-write-receiver`)

Generated series are labelled by `span_name` (= the tRPC procedure, e.g. `trpc.query.sidebar.getUnscreenedAppointments`):

```promql
# request rate per endpoint
sum by (span_name) (rate(traces_spanmetrics_calls_total{span_name=~"trpc.*"}[5m]))
# p95 latency per endpoint
histogram_quantile(0.95, sum by (span_name, le) (rate(traces_spanmetrics_latency_bucket{span_name=~"trpc.*"}[5m])))
```

(Prometheus datasource UID `grafana_prometheus`, Loki UID `grafana_lokiq`, Tempo UID `grafana_tempo`.)

### Inngest wait (`grafana/dashboards/inngest-wait.json`)

Shows how long Inngest takes to start our steps after queuing them. It reads Inngest's SQL endpoint (`https://api.inngest.com/v2/insights/query`) live, through the **Inngest** data source (UID `grafana_inngest`, Infinity plugin, installed by `grafana/dockerfile`).

- **Needs `INNGEST_SIGNING_KEY` on the Grafana service in Railway**: the production signing key, the same one the app uses. Without it every panel shows an error. To check it, open the data source in Grafana and press "Save & test"; that runs a real query.
- **Goes back 7 days**, which is all Inngest keeps. Nothing is stored here.
- A query returns at most 1,000 rows, so the time buckets grow with the time range.
- Inngest calls this API "Stable (In-development)", so a change on their side could break the panels.

### Railway gotchas & lessons learned

- **Pin every image — never `latest`.** Tempo was on `latest`, which floated to `v3.0.0-rc.1` and broke startup. Every service's Dockerfile now pins an exact version.
- **A dashboard `VERSION` variable overrides the Dockerfile `ARG VERSION`.** Where a Dockerfile takes its tag from `ARG VERSION` (Alloy does), a `VERSION` service variable silently wins. The others pin the tag in `FROM` directly, so the repo says what runs.
- **Railway's private network is IPv6-only — bind `[::]`, not `0.0.0.0`.** Services on `0.0.0.0` are unreachable via `*.railway.internal` (symptom: callers hang and time out). Tempo's OTLP receivers, Prometheus and Alloy all bind `[::]`.
- **Prometheus CMD flags** (`prometheus/dockerfile`): `--web.enable-remote-write-receiver` (accept Tempo's generated metrics), `--web.listen-address=[::]:9090` (IPv6), `--storage.tsdb.no-lockfile` (avoid the TSDB volume-lock deadlock when a redeploy's new container starts before the old releases the lock).
- **Deploying:** a push to `main` deploys each service whose folder changed (`watchPatterns` in its `railway.json`). `railway up <dir> --path-as-root --service "<name>"` deploys a folder by hand. Connecting a **GitHub repo** or a **custom domain** via the CLI fails with a misleading `Unauthorized` (those need the dashboard). A **capitalized `Dockerfile`** auto-detects; a lowercase `dockerfile` needs `RAILWAY_DOCKERFILE_PATH=/<dir>/dockerfile`. Mutating CLI commands need a non-expired `railway login`.
- **Railway UI service "groups" are cosmetic** — they don't affect private networking; all services in the same project+environment share the network.
- **Local dev:** `docker-compose.yml` runs the whole stack (including `telemetry_proxy` and `alloy`) locally; Railway does **not** use it — each service builds independently from its folder.

---

## Quick Start Guide

1. Click the "Deploy on Railway" button at the top of this page
2. Enter your desired Grafana admin username in the `GF_SECURITY_ADMIN_USER` variable
3. Leave all other variables at their defaults (or customize as needed)
4. Wait for your stack to deploy (this typically takes 3-5 minutes)
5. Navigate to the Grafana URL provided by Railway
6. Log in with your admin username and the auto-generated password found in the `GF_SECURITY_ADMIN_PASSWORD` environment variable
7. Hook up your applications to the datasources.
8. Create dashboards, alerts, and explore your data in Grafana!

## Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GF_SECURITY_ADMIN_USER` | Username for the Grafana admin account | Required input |
| `GF_SECURITY_ADMIN_PASSWORD` | Password for the Grafana admin account | Auto-generated secure string |
| `GF_DEFAULT_INSTANCE_NAME` | Name of your Grafana instance | `Grafana on Railway` |
| `GF_INSTALL_PLUGINS` | Comma-separated list of Grafana plugins to install | `grafana-simple-json-datasource,grafana-piechart-panel,grafana-worldmap-panel,grafana-clock-panel` |

### Internal Service URLs

The Grafana service exposes these environment variables that you can reference in your other Railway applications to easily send data to your observability stack:

| Variable | Description | Usage |
|----------|-------------|-------|
| `LOKI_INTERNAL_URL` | Internal URL for the Loki service | Use in your applications to send logs to and query Loki |
| `PROMETHEUS_INTERNAL_URL` | Internal URL for the Prometheus service | Use in your applications to send metrics to and query Prometheus |
| `TEMPO_INTERNAL_URL` | Internal URL for the Tempo service | Use in your applications to query Tempo |

These variables make it easy to configure your other Railway services to send telemetry data to your observability stack.

Tempo also exposes a few variables to make it easier to push tracing information to the service using either HTTP or GRPC

| Variable | Description | Usage |
|----------|-------------|-------|
| `INTERNAL_HTTP_INGEST` | Internal HTTP ingest server URL for Tempo | Use in your applications to send traces to tempo via HTTP |
| `INTERNAL_GRPC_INGEST` | Internal GRPC ingest server URL for Tempo | Use in your applications to send traces to tempo via GRPC |

### Version Control

Each service has its own `VERSION` environment variable that can be set independently in each service's settings in the Railway dashboard:

- **Grafana Service**: Set `VERSION` to control the Grafana Docker image tag
- **Loki Service**: Set `VERSION` to control the Loki Docker image tag
- **Prometheus Service**: Set `VERSION` to control the Prometheus Docker image tag
- **Tempo Service**: Set `VERSION` to control the Tempo Docker image tag

By default, all services use the `latest` tag, but you can pin specific versions for stability:

Examples:
- Grafana: `VERSION=11.5.2`
- Loki: `VERSION=3.4.2`
- Prometheus: `VERSION=v3.2.1`
- Tempo: `VERSION=v2.7.1`

This allows you to update each component independently as needed.

## Project Structure & Services

This template deploys four interconnected services:

### Grafana
- The central visualization and dashboarding platform
- Pre-configured with connections to all other services
- Persistent volume for storing dashboards, users, and configurations
- Comes with useful plugins pre-installed
- Exposes internal URLs for other Railway services to connect to Loki, Prometheus, and Tempo

### Prometheus
- Time-series database for metrics collection
- Configured with sensible defaults for monitoring
- Persistent volume for metrics data

### Loki
- Log aggregation system designed to be cost-effective
- Horizontally scalable architecture
- Persistent volume for log storage

### Tempo
- Distributed tracing system for tracking requests across services
- High-performance trace storage
- Persistent volume for trace data

All services are deployed using official Docker images and configured to work together seamlessly.

## Connecting Your Applications

### Using [Locomotive](https://railway.com/template/jP9r-f) for Loki

You can easily ingest *all* of your railway logs into Loki from *any* service using [Locomotive](https://railway.com/template/jP9r-f). Just spin up their template, drop in your Railway API key, the ID of the services you want to monitor, and a link to your new Loki instance and logs will start flowing! no code changes needed anywhere!

### Using OpenTelemetry libraries for Tempo 

Tempo is a bit different than both Prometheus and Loki in that exposes separate GRPC and HTTP servers on ports `:4317` and `:4318` respectively specifically for ingesting your tracing data or "spans".

When configuring your application to send traces to Tempo, please use one of the preconfigured variables in the Tempo service: `INTERNAL_HTTP_INGEST` or `INTERNAL_GRPC_INGEST`.

Another thing to note is that the ingest API endpoint for the HTTP server is `/v1/traces`. For a working example of this in a node.js express API, see `/examples/api/tracer.js` in our GitHub repository.

### Using otherwise standard observability tooling

To send data from your other Railway applications to this observability stack:

1. In your application's Railway service, add environment variables that reference the internal URLs:
   ```
   LOKI_URL=${{Grafana.LOKI_INTERNAL_URL}}
   PROMETHEUS_URL=${{Grafana.PROMETHEUS_INTERNAL_URL}}
   TEMPO_URL=${{Grafana.TEMPO_INTERNAL_URL}}
   ```
2. Configure your application's logging, metrics, or tracing libraries to use these URLs
3. Your application data will automatically appear in your Grafana dashboards

## Customizing Your Stack

To customize the configuration of Loki, Prometheus, or Tempo:

1. Fork the [GitHub repository](https://github.com/yourusername/grafana-railway-template)
2. Modify the configuration files in their respective directories
3. In Railway, disconnect the service you want to customize
4. Reconnect the service to your forked repository
5. Deploy the updated service

The pre-configured Grafana connections will continue to work with your customized services.

## Additional Resources

- [Locomotive: a loki transport for railway services](https://railway.com/template/jP9r-f)
- [Grafana Documentation](https://grafana.com/docs/grafana/latest/)
- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [Tempo Documentation](https://grafana.com/docs/tempo/latest/)
- [Grafana Community Forums](https://community.grafana.com/)
- [Grafana Plugins Directory](https://grafana.com/grafana/plugins/)

---

Developed and maintained by [Mykal](https://mykal.codes). For issues or suggestions, please open an issue on the [GitHub repository](https://github.com/MykalMachon/grafana-stack-railway).
