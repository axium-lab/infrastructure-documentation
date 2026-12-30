# Installing Axium

> Full technical documentation —configuration, observability, API, operations— at
> **<https://doc.axium-lab.com/>**.

Axium is three pieces: **core** (the API), **ui** (the web console) and **PostgreSQL**.
Pick the route that matches where you are installing it:

| Route                     | Where                                              | What it does                                                        |
| ------------------------- | -------------------------------------------------- | ------------------------------------------------------------------- |
| **On-prem / any VM**      | [`deploy/docker-compose/`](deploy/docker-compose/) | Brings up the three pieces with Docker Compose.                     |
| **Google Cloud**          | [`deploy/gcp/`](deploy/gcp/)                       | Installs on Cloud Run + Cloud SQL from Cloud Shell, and upgrades it. |

Each folder has its own README with the steps.

## Quick start

**On-prem** — clone this repository, then:

```bash
cd deploy/docker-compose
cp env.example .env        # fill it in
docker login quay.io
docker compose up -d
```

**Google Cloud** — from Cloud Shell in your project:

```bash
wget https://raw.githubusercontent.com/axium-lab/infrastructure-documentation/refs/heads/main/deploy/gcp/gcp.sh && chmod +x gcp.sh && ./gcp.sh
```

## Images

Both routes use the same images, pulled with your Quay token:

| Piece | Image                   |
| ----- | ----------------------- |
| core  | `quay.io/axiumlab/core` |
| ui    | `quay.io/axiumlab/ui`   |

| Tag         | What it is                                                     |
| ----------- | -------------------------------------------------------------- |
| `vX.Y.Z`    | A specific version (`v0.1.0`). **Use this one in production.** |
| `vX-latest` | The latest of the major (`v1-latest`).                         |
| `latest`    | The latest published.                                          |

## Three things worth knowing beforehand

- **The master key cannot be rotated.** `MASTER_ENCRYPTION_KEY` encrypts the provider
  credentials stored in the database. If it is lost or changed, none of them can be
  decrypted and they all have to be entered again by hand.
- **Schema migrations run automatically, and only forward.** Rolling back an image after a
  migration means restoring the database backup. Back up before upgrading, and upgrade the
  core before the ui.
- **Change the initial credentials.** Every new installation starts with
  `admin@axium.local` / `admin123456` and full permissions.

## Also in this repository

- [`examples/`](examples/) — SDK examples (JavaScript, Java) against the Axium API.
- [`docs/`](docs/) — the static site published at <https://doc.axium-lab.com/>.
