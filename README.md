# n8n Local Setup

Run [n8n](https://n8n.io/) locally using Docker — no Node.js required.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose installed

## Quick Start

1. Copy the example env file and adjust values if needed:

   ```bash
   cp .env.example .env
   ```

2. Start n8n:

   ```bash
   docker compose up -d
   ```

3. Open your browser at **http://localhost:5678**

4. Log in with the default credentials (change these in `.env`):
   - User: `admin`
   - Password: `changeme`

## Stop n8n

```bash
docker compose down
```

## Persistent Data

Workflow data is stored in the `n8n_data` Docker volume. It persists across restarts. To fully reset, remove the volume:

```bash
docker compose down -v
```
