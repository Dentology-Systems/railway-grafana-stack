# Pinned (no `latest`). Capitalized so Railway auto-detects the Dockerfile
# builder (no RAILWAY_DOCKERFILE_PATH needed).
FROM caddy:2.11.9-alpine

COPY Caddyfile /etc/caddy/Caddyfile

# Caddy's default entrypoint runs: caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
