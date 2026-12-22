# Scanopy — Docker Compose Stack

A [Docker Compose](https://docs.docker.com/compose/) stack for **[Scanopy](https://scanopy.net/)** — an open-source (AGPL-3.0) network discovery and documentation platform that scans your network on a schedule and turns it into self-updating topology diagrams: L2 (physical), L3 (logical), workloads, and applications. No agent per device — a single daemon discovers hosts, fingerprints 400+ services, and maps how everything connects.

On the homelab estate this runs as a Dockhand git stack on the Docker host (192.168.1.50), served at **scanopy.miikonet.net** (Caddy → `192.168.1.50:60072`). The live stack's `.env.dockhand` currently carries no variables, so it runs on the compose defaults below (including the default `POSTGRES_PASSWORD` — set a real one via the env store before sharing this box's network map).

![Docker Compose](https://img.shields.io/badge/docker--compose-ready-2496ED?logo=docker&logoColor=white)
![Images](https://img.shields.io/badge/images-ghcr.io%2Fscanopy-blue)
![Database](https://img.shields.io/badge/database-postgres%2017-336791?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-AGPL--3.0-orange)

---

## Stack Highlights

- **Three-tier architecture** — scanning daemon, PostgreSQL 17 backend, and web server with a built-in UI
- **Integrated daemon** — scans out of the box via host networking; no separate agent install needed
- **Docker discovery** — read-only mount of the Docker socket lets the daemon detect containers, networks, and service relationships
- **Health-gated startup** — the server waits for PostgreSQL to report healthy before starting
- **Persistent state** — named volumes for the database and daemon identity; bind mount for server data
- **Optional `.env` passthrough** — SMTP and other server settings flow straight into the container
- **Predictable networking** — dedicated bridge network with a fixed `172.31.0.0/16` subnet

## Architecture

```javascript
┌────────────────────────────────────────────────────────────┐
│ Docker host                                                │
│                                                            │
│  ┌──────────────┐   host network    ┌──────────────────┐   │
│  │   daemon     │◄──────────────────│  your LAN/VLANs  │   │
│  │  (scanner)   │                   └──────────────────┘   │
│  └──────┬───────┘                                          │
│         │ 127.0.0.1:60072 (published port)                 │
│         ▼                                                  │
│  ┌──────────────┐        ┌──────────────┐                  │
│  │    server    │───────►│   postgres   │                  │
│  │  UI :60072   │  5432  │  (internal)  │                  │
│  └──────────────┘        └──────────────┘                  │
│         scanopy bridge (172.31.0.0/16)                     │
└────────────────────────────────────────────────────────────┘
```

- The **daemon** runs in `host` network mode (privileged) so it can see and scan the networks the host can reach. It reports to the server through the host-published port `60072`.
- The **server** serves the web UI on port `60072`, persists application data to `./data`, and reaches back to the integrated daemon at `host.docker.internal:60073` (mapped to the host via `host-gateway`).
- **PostgreSQL** is internal-only — it is never exposed to the host or the LAN.

## Prerequisites

- [Docker Engine](https://docs.docker.com/engine/install/) 20.10+
- [Docker Compose](https://docs.docker.com/compose/install/) v2 (`docker compose` plugin)
- Linux host recommended — the integrated daemon requires `network_mode: host` and `privileged: true`, which Docker Desktop on macOS/Windows cannot provide for LAN scanning (see Limitations below)

## Quick Start

1. **Create a directory** for the stack and place `docker-compose.yml` inside:

```bash
   mkdir -p scanopy && cd scanopy
```

2. **Create a `.env` file** and set a real database password (copy `.env.example` as a starting point):

```bash
   cat > .env <<'EOF'
   POSTGRES_PASSWORD=change-me-to-a-strong-password
   EOF
```

> **Important:** The compose file falls back to `POSTGRES_PASSWORD=password` if unset.
> Set it before the first launch — the value is baked into the database volume on
> first initialization, and changing it later requires updating the existing database.

3. **Launch the stack:**

```bash
   docker compose up -d
```

4. **Verify all three services are up:**

```bash
   docker compose ps
```

5. **Open the UI** at <http://localhost:60072> (or `http://<server-ip>:60072`) and register the first account. On first registration the server provisions the integrated daemon (site + API key) and discovery starts automatically.

## Configuration

### Environment Variables

All variables are interpolated from `.env` (or the shell environment) with the defaults shown:

| Variable | Default | Description |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | `password` | Password for the PostgreSQL `postgres` superuser. **Change this.** |
| `SCANOPY_LOG_LEVEL` | `info` | Log verbosity for both server and daemon (`trace`, `debug`, `info`, `warn`, `error`). |
| `SCANOPY_PUBLIC_URL` | `http://localhost:60072` | External URL of the server — used in links, shares, and redirects. Set to your real FQDN/IP when not testing locally. |

The server also loads `.env` **directly into the container** (`env_file`, optional), so any setting not listed above — notably every `SCANOPY_SMTP_*` variable for scan-digest emails — reaches the process without needing a line in the compose file.

> **Note:** `SCANOPY_DATABASE_URL`, `SCANOPY_WEB_EXTERNAL_PATH`, and
> `SCANOPY_INTEGRATED_DAEMON_URL` are wired for this stack's topology.
> Only touch them if you know why (see Troubleshooting for the Proxmox LXC exception).

### Ports

| Host | Container | Service | Description |
| --- | --- | --- | --- |
| 60072 | 60072 | server | Web UI, API, and daemon ingestion endpoint |
| 60073 | (host network) | daemon | Daemon health/API endpoint, bound on the host directly |

### Volumes

| Type | Host / Name | Container Path | Purpose |
| --- | --- | --- | --- |
| named | `postgres_data` | `/var/lib/postgresql/data` | PostgreSQL cluster — all discovered network state |
| named | `daemon-config` | `/root/.config/scanopy/daemon` | Daemon identity (site + API key). **Keep this volume when recreating containers**, or the daemon re-registers as a new device. |
| bind | `./data` | `/data` | Server application data |
| bind (ro) | `/var/run/docker.sock` | `/var/run/docker.sock` | Docker discovery — comment out to disable container detection |

### Service Detail

| Service | Image | Restart | Healthcheck |
| --- | --- | --- | --- |
| `daemon` | `ghcr.io/scanopy/scanopy/daemon:latest` | `unless-stopped` | `curl -f http://localhost:60073/api/health` every 5s (15 retries) |
| `postgres` | `postgres:17-alpine` | `unless-stopped` | `pg_isready -U postgres` every 10s (5 retries) |
| `server` | `ghcr.io/scanopy/scanopy/server:latest` | `unless-stopped` | via `depends_on` chain |

Startup order is enforced with `depends_on`: the server launches only after PostgreSQL is **healthy** and the daemon has **started**.

## Full Compose File

```yaml
name: scanopy

services:
  daemon:
    image: ghcr.io/scanopy/scanopy/daemon:latest
    container_name: scanopy-daemon
    network_mode: host
    privileged: true
    restart: unless-stopped
    environment:
      SCANOPY_LOG_LEVEL: ${SCANOPY_LOG_LEVEL:-info}
      SCANOPY_SERVER_URL: http://127.0.0.1:60072
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:60073/api/health || exit 1"]
      interval: 5s
      timeout: 3s
      retries: 15
    volumes:
      - daemon-config:/root/.config/scanopy/daemon
      # Comment out the line below to disable docker discovery
      - /var/run/docker.sock:/var/run/docker.sock:ro

  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: scanopy
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-password}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped
    networks:
      - scanopy

  server:
    image: ghcr.io/scanopy/scanopy/server:latest
    ports:
      - "60072:60072"
    # Pass a .env alongside this file straight through to the server. Compose otherwise
    # reads .env only to interpolate ${...} here, so settings that have no line below --
    # every SCANOPY_SMTP_* variable among them -- would never reach the container.
    # Optional: `docker compose up` works with no .env present.
    env_file:
      - path: .env
        required: false
    environment:
      SCANOPY_LOG_LEVEL: ${SCANOPY_LOG_LEVEL:-info}
      SCANOPY_DATABASE_URL: postgresql://postgres:${POSTGRES_PASSWORD:-password}@postgres:5432/scanopy
      SCANOPY_WEB_EXTERNAL_PATH: /app/static
      SCANOPY_PUBLIC_URL: ${SCANOPY_PUBLIC_URL:-http://localhost:60072}
      SCANOPY_INTEGRATED_DAEMON_URL: http://host.docker.internal:60073
    volumes:
      - ./data:/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
    depends_on:
      postgres:
        condition: service_healthy
      daemon:
        condition: service_started
    restart: unless-stopped
    networks:
      - scanopy

volumes:
  postgres_data:
  daemon-config:

networks:
  scanopy:
    driver: bridge
    ipam:
      config:
        - subnet: 172.31.0.0/16
          gateway: 172.31.0.1
```

## Maintenance

**Update to the latest images**

```bash
docker compose pull
docker compose up -d
```

**View logs**

```bash
docker compose logs -f server
docker compose logs -f daemon
docker compose logs -f postgres
```

**Check health status**

```bash
docker inspect --format='{{.State.Health.Status}}' scanopy-daemon
docker inspect --format='{{.State.Health.Status}}' scanopy-postgres 2>/dev/null || docker compose ps
```

**Back up your data**

```bash
docker compose stop server
docker compose exec postgres pg_dump -U postgres scanopy | gzip > scanopy-db-$(date +%F).sql.gz
tar -czvf scanopy-data-$(date +%F).tar.gz data .env
docker compose start server
```

The `daemon-config` named volume should also be backed up if you want to preserve the daemon's registered identity:

```bash
docker run --rm -v scanopy_daemon-config:/from -v "$PWD":/to alpine \
  tar -czf /to/scanopy-daemon-config-$(date +%F).tar.gz -C /from .
```

**Restore**

1. `docker compose down` (keeps volumes; use `down -v` only for a from-scratch rebuild — that
   deletes the database).
2. Database: either `gunzip -c scanopy-db-<date>.sql.gz | docker compose exec -T postgres
   psql -U postgres scanopy`, or wipe `postgres_data` and let first-init recreate the schema,
   then restore the dump.
3. Application data: untar the `data/` backup back into the stack directory.
4. Daemon identity (if backed up): untar into a fresh `daemon-config` volume, then
   `docker compose up -d` — the daemon must re-appear as the same device, not a new one.
5. Verify health with `docker compose ps` and confirm the last scan timestamp in the UI.

Note: scan state (discovered hosts, service fingerprints, diagrams) lives in the PostgreSQL
database — the `./data` bind mount holds server application data only. There are no NAS/remote
backup targets configured in this stack; point your host backup tooling (e.g. snapshots, rsync)
at the volumes and `./data` above.

**Full teardown** (keeps volumes; add `-v` to also delete them — destructive):

```bash
docker compose down
```

## Security Notes

- **The daemon is privileged and on the host network by design** — raw-socket scanning (ARP, port scans across all 65k ports) and interface discovery require it. Restrict the host to networks you are authorized to scan; an aggressive scan can trigger IDS/IPS alerts on managed networks.
- **PostgreSQL is not exposed** outside the `scanopy` bridge network, but its credentials live in `.env` — protect that file (`chmod 600 .env`) and never commit it.
- **The Docker socket is mounted read-only** — the daemon can inspect containers but cannot control them. Remove the mount entirely if you don't use Docker discovery.
- Set `SCANOPY_PUBLIC_URL` to an HTTPS URL (via a reverse proxy) before sharing links externally.

## Reverse Proxy (Optional)

Point your proxy of choice at `server:60072` (attach the proxy network to this compose file) or at `host:60072`, and update `SCANOPY_PUBLIC_URL` accordingly. Example with Caddy:

```javascript
scanopy.example.com {
    reverse_proxy localhost:60072
}
```

Then in `.env`:

```bash
SCANOPY_PUBLIC_URL=https://scanopy.example.com
```

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| Daemon scans nothing / can't reach server | The daemon uses host networking and reports to `127.0.0.1:60072`; verify the server published that port (`docker compose ps`) and no firewall blocks loopback traffic. |
| Server can't reach the integrated daemon | `SCANOPY_INTEGRATED_DAEMON_URL` points at `host.docker.internal`, mapped via `host-gateway`. On **Proxmox LXC**, change it to `http://172.31.0.1:60073` (the bridge gateway). |
| Running on Docker Desktop (macOS/Windows) | Host networking doesn't expose the LAN there — remove the `daemon` service, clear `SCANOPY_INTEGRATED_DAEMON_URL`, and install the daemon natively on a host in the target network. |
| Database auth failures after changing `POSTGRES_PASSWORD` | The password is fixed at first initialization of `postgres_data`. Either update it inside PostgreSQL (`ALTER USER postgres WITH PASSWORD ...`) or recreate the volume (data loss). |
| Daemon re-appears as a new device after recreation | The `daemon-config` volume was deleted; the daemon lost its provisioned identity and re-registered. Keep the volume across recreations. |
| Discovery is slow or heavy | Large subnets take minutes by nature (a /24 means 254 hosts x full port scans). Discovery concurrency can be tuned via daemon settings in the UI. |
| SMTP / digest emails not sending | `SCANOPY_SMTP_*` variables must live in `.env` (passed through via `env_file`), not only in the shell where you run Compose. |

## Resources

- [Scanopy Documentation](https://scanopy.net/docs/)
- [Scanopy on GitHub](https://github.com/scanopy/scanopy)
- [Scanopy Cloud (hosted option)](https://scanopy.net/)

## License

This compose stack is provided as-is for personal use. Scanopy Community Edition is licensed under [AGPL-3.0](https://github.com/scanopy/scanopy/blob/main/LICENSE); PostgreSQL is licensed under the PostgreSQL License.