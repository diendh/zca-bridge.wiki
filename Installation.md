🇻🇳 Tiếng Việt: [[Installation-vi]]

# Installation

## Prerequisites

- **A running Chatwoot you control.** This project does **not** bundle or distribute Chatwoot. You must already have a Chatwoot instance the bridge can reach.
- **A dedicated PostgreSQL database for the bridge**, separate from Chatwoot's own database. The bridge **auto-runs its migrations on startup**.
- **Docker** (recommended) or **Node 24+**.

## Run methods

### 1. Prebuilt image, one file (`docker-compose.full.yml`)

The fastest path. Download just `docker-compose.full.yml` plus the example env file, then configure and start. This launches the bridge (image `ghcr.io/diendh/zca-bridge:latest`) together with its own Postgres.

```bash
# Download docker-compose.full.yml and .env.example into a directory, then:
cp .env.example .env
# edit .env and set the required values (see [[Configuration]])
docker compose -f docker-compose.full.yml up -d
```

> **Note:** the `ghcr.io` package must be public, or you must authenticate first with `docker login ghcr.io`.

### 2. Build from source (`docker-compose.example.yml`)

Builds the image locally from the repository.

```bash
cp .env.example .env
# edit .env (see [[Configuration]])
docker compose -f docker-compose.example.yml up -d --build
```

### 3. Single container

Run only the bridge container against a Postgres and Chatwoot you already operate.

```bash
docker run --env-file .env -p 4000:4000 ghcr.io/diendh/zca-bridge:latest
```

> Requires a reachable PostgreSQL and Chatwoot.

### 4. Direct (Node)

```bash
npm ci && npm run build && npm start
```

This auto-runs migrations and listens on `$PORT` (default `4000`).

## First-run admin UI

Open `PUBLIC_BASE_URL/admin/` or `http://localhost:4000/admin/` after the bridge starts. The first
visit creates the admin account; later visits show the account dashboard.

| First-run setup | Account dashboard |
| --- | --- |
| <img src="images/admin-preview/first-run-setup.png" alt="First-run admin setup" width="420"> | <img src="images/admin-preview/dashboard-desktop.png" alt="Account dashboard after login" width="420"> |

## Next steps

After installing, continue with:

1. [[Chatwoot-Setup]] — connect Chatwoot to the bridge.
2. Then connect a Zalo account: [[Zalo-Personal-Account]] or [[Zalo-OA-Setup]].
