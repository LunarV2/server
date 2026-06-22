# MichaServ — Self-Hosted Home Server

A fully self-hosted home server running on an Intel NUC, built around Docker, Caddy, and Tailscale. All services are LAN/VPN-only with no public port forwarding.

## Stack

| Service | Purpose |
|---|---|
| **Caddy** | Reverse proxy with TLS for all services |
| **Nextcloud** | Personal cloud storage |
| **Jellyfin** | Video streaming with hardware transcoding (Intel Quick Sync) |
| **Navidrome** | Music server |
| **Immich** | Self-hosted Google Photos alternative |
| **Vaultwarden** | Self-hosted Bitwarden password manager |
| **Gitea** | Self-hosted Git server |
| **Pi-hole + dnscrypt-proxy** | Network-wide ad-blocking with DNS-over-HTTPS |
| **Prometheus + Grafana + node-exporter** | System metrics and dashboards |
| **Uptime Kuma** | Service uptime monitoring |
| **Watchtower** | Automated container updates |
| **Homepage** | Unified service dashboard |
| **Tailscale** | VPN for secure remote access |

## Architecture

- All backend services bind to `127.0.0.1` only — nothing is exposed on `0.0.0.0`
- Caddy is the single public entry point, serving HTTPS on custom ports
- Self-signed TLS cert covers both local IP and Tailscale IP as SANs
- Pi-hole runs in host network mode (required for DNS port 53)
- DNS-over-HTTPS via `klutchell/dnscrypt-proxy` (not cloudflared — dropped proxy-dns in v2026)
- Vaultwarden is excluded from Watchtower auto-updates via label

## Hardware

- **Device:** Intel NUC (i5-5250U, 8GB RAM, 180GB SSD)
- **External storage:** 1TB USB HDD mounted at `/mnt/ehdd`
- **Power draw:** ~10W average (~£22/year at UK rates)

## Setup

1. Clone this repo onto your server
2. For each service, copy any `.env.example` to `.env` and fill in your values
3. Replace all `<placeholder>` values in compose files with your actual IPs/credentials
4. Place your TLS cert and key at `/certs/server.crt` and `/certs/server.key`
5. `docker compose up -d` in each service directory

## Security Notes

- All passwords are managed in Vaultwarden — never hardcoded
- No services are exposed to the public internet
- Remote access is exclusively via Tailscale VPN
- UFW blocks all backend service ports externally

## Full Documentation

See [`DOCS.md`](./DOCS.md) for complete architecture decisions, network config, UFW rules, backup strategy, and known issues.
