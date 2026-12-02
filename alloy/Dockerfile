# Pinned (no `latest`). Capitalized so Railway auto-detects the Dockerfile builder.
ARG VERSION=v1.22.0

FROM grafana/alloy:${VERSION}

COPY config.alloy /etc/alloy/config.alloy

# Experimental stability unlocks loki.write's queue_config (a bigger log queue).
# The UI/metrics server binds [::] so Railway's IPv6 private network reaches it.
CMD ["run", "/etc/alloy/config.alloy", "--storage.path=/var/lib/alloy/data", "--stability.level=experimental", "--server.http.listen-addr=[::]:12345"]
