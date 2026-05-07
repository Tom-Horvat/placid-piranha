# Infrastructure

## Hardware

| Machine | Role | Specs |
|---|---|---|
| System76 Oryx (2017) | Prod + Caddy + Sentry + DB | x86_64, 32GB RAM, Ubuntu Server |
| Raspberry Pi 4B | Dev + Staging | ARM64, 4GB RAM, NVMe via USB 3.0 |

## Environments

| Environment | Host | Branch | Subdomain |
|---|---|---|---|
| dev | Pi 4B | `develop` | `api-dev.<existingdomain>` |
| staging | Pi 4B | `staging` | `api-staging.<existingdomain>` |
| prod | Oryx | `main` | `api.<projectdomain>` (TBD — subdomain until project domain acquired) |

## Network Topology

```
Internet
  └─▶ Router (ports 80 + 443 forwarded to Oryx)
        └─▶ Oryx — Caddy (TLS termination, reverse proxy)
                ├─▶ api.<projectdomain>          ─▶ localhost:8080  (prod Ktor)
                ├─▶ api-staging.<existingdomain> ─▶ <pi-lan-ip>:8080  (staging Ktor)
                └─▶ api-dev.<existingdomain>     ─▶ <pi-lan-ip>:8081  (dev Ktor)
```

Pi is not directly internet-facing. All inbound TLS terminates at Caddy on the Oryx.

## DNS Strategy

One A record updated by the DDNS client. Everything else is a CNAME:

```
home.<existingdomain>            A      → dynamic public IP   ← DDNS manages only this
api-dev.<existingdomain>         CNAME  → home.<existingdomain>
api-staging.<existingdomain>     CNAME  → home.<existingdomain>
api.<existingdomain>             CNAME  → home.<existingdomain>
errors.<existingdomain>          CNAME  → home.<existingdomain>
```

When the project domain is acquired, add its A record pointing to the same IP. Update Caddy config. No code changes required.

## TLS

Caddy with xcaddy-built Porkbun DNS plugin. Certificates issued and renewed via DNS-01 ACME challenge — no inbound port 80 required, no HTTP challenge timing issues with dynamic IP.

## Services per Machine

### Oryx
- Caddy (reverse proxy + TLS, single ingress point)
- Prod Ktor backend (port 8080)
- PostgreSQL (single container, databases: `app_dev`, `app_staging`, `app_prod`, `sentry`)
- Redis (single container, databases: 0=dev, 1=staging, 2=prod, 3=sentry)
- Sentry (self-hosted, own internal PostgreSQL + Redis instances)

### Pi 4B
- Dev Ktor backend (port 8081, JVM heap: `-Xmx256m`)
- Staging Ktor backend (port 8080, JVM heap: `-Xmx256m`)
- DDNS client (Porkbun official Python client, runs every 5 minutes via systemd timer)

## CI/CD Pipeline

```
push → develop  ──▶ build (amd64 + arm64) ──▶ deploy Pi:8081   (dev)
push → staging  ──▶ build + unit + integration tests ──▶ deploy Pi:8080  (staging)
push → main     ──▶ build + full tests ──▶ manual approval ──▶ deploy Oryx:8080  (prod)
```

Docker images pushed to GitHub Container Registry (GHCR). Free for public repositories.

Manual approval for prod uses GitHub Environments (`production` environment with required reviewer).

## Secrets (GitHub Actions)

| Secret | Used by | Description |
|---|---|---|
| `SSH_PRIVATE_KEY` | all deploy workflows | Private key for SSH deployment |
| `DEV_SSH_HOST` | deploy-dev | Pi LAN IP |
| `STAGING_SSH_HOST` | deploy-staging | Pi LAN IP |
| `PROD_SSH_HOST` | deploy-prod | Oryx LAN IP or localhost |
| `SSH_USER` | all deploy workflows | Deploy user on each machine |

## Server Directory Layout

```
/opt/
├── caddy/
│   ├── Caddyfile
│   └── data/              ← TLS cert storage (persisted volume)
├── app/
│   ├── dev/               ← Pi only
│   │   ├── docker-compose.yml
│   │   └── .env
│   ├── staging/           ← Pi only
│   │   ├── docker-compose.yml
│   │   └── .env
│   └── prod/              ← Oryx only
│       ├── docker-compose.yml
│       └── .env
├── postgres/
│   └── docker-compose.yml
├── redis/
│   └── docker-compose.yml
└── sentry/
    └── docker-compose.yml
```

## Setup Order

1. GitHub repo + branch structure + Projects  ← current
2. Oryx baseline (Docker, UFW, lid-close disable)
3. Pi baseline (Docker, DDNS client)
4. Caddy on Oryx with Porkbun plugin — verify all subdomains get certs
5. PostgreSQL + Redis on Oryx
6. Sentry on Oryx
7. Placeholder Ktor health check — wired into GitHub Actions deploy workflows
8. Verify end-to-end: push to `develop` → Pi dev endpoint returns 200
