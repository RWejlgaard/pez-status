# pez-status

Public status page for [status.pez.sh](https://status.pez.sh).

Shows the health of pez.sh services based on Caddy reverse proxy upstream health metrics from Prometheus.

## How it works

- Static HTML/CSS/JS page served by Caddy at `/srv/status` on helsinki-a
- A shell script (`update-status.sh`) runs every minute via cron
- The script queries `caddy_reverse_proxy_upstreams_healthy` from Prometheus on london-a
- Results are written to `status.json` which the page fetches every 30 seconds
- No runtime dependencies — pure shell + jq

## Services monitored

Bitwarden, Authelia, Nextcloud, Grafana, Plex, Jellyfin, Jellyfin Requests, Navidrome, Soulseek, Overseerr, Radarr, Sonarr, Lidarr, Readarr, Prowlarr, Transmission

## Deployment

Hosted on helsinki-a (100.67.6.27). Caddy serves the static files directly.
