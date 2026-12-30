# Axium — installing with Docker Compose

Official documentation: https://doc.axium-lab.com/

## Requirements

- Docker 24+ with Docker Compose
- Quay token for `quay.io/axiumlab` (provided by Axium)
- Axium license (40 hex characters)

## Steps

1. Create the configuration file:

   ```sh
   cp env.example .env
   ```

2. Fill in `.env`:

   - `POSTGRES_PASSWORD`: `openssl rand -hex 24`
   - `MASTER_ENCRYPTION_KEY`: `openssl rand -hex 32`
   - `AXIUM_LICENSE`: your license
   - `API_URL`: URL of the core as seen from the browser, ending in `/v1`

3. Start it up:

   ```sh
   docker login quay.io
   docker compose pull
   docker compose up -d
   ```

4. Check:

   ```sh
   docker compose ps
   curl http://localhost:3000/v1/install/status
   ```

   It must return the `installed` state.

5. Open http://localhost:3001 and log in with `admin@axium.local` / `admin123456`.
   **Change the password as soon as you log in.**

## Important

- Store `MASTER_ENCRYPTION_KEY` in a secrets manager: it cannot be rotated and, if it is lost, the stored credentials become unreadable.
- Do not commit `.env` to version control.

## Upgrading

The images use the `latest` tag, so it is enough to run:

```sh
docker compose pull && docker compose up -d
```

Back up the database first.
