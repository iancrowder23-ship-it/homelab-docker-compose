# homelab-docker-compose

Docker Compose files for my self-hosted homelab services running on Proxmox.

## Services

| Service | Description |
|---------|-------------|
| [jellyfin](jellyfin/) | Media server |
| [homarr](homarr/) | Homepage dashboard |
| [npm](npm/) | Nginx Proxy Manager |
| [vaultwarden](vaultwarden/) | Bitwarden-compatible password manager |
| [netdata](netdata/) | Real-time server monitoring |
| [homepage](homepage/) | Homepage dashboard (gethomepage) |
| [uptime-kuma](uptime-kuma/) | Uptime monitoring |
| [it-tools](it-tools/) | Self-hosted IT tools collection |
| [filebrowser](filebrowser/) | Web-based file browser |
| [actual](actual/) | Actual Budget — self-hosted budgeting |
| [wallos](wallos/) | Subscription tracker |
| [unifi-db](unifi-db/) | UniFi Network controller |

## Usage

Each service has its own folder with a `docker-compose.yml`. Run any with:

```bash
cd <service>
docker compose up -d
```

## Setup

Most services are configured to bind to `unless-stopped` restart policy and store data in `/opt/<service>/`.
