# SentIt

An email campaign app: sign in with Google, then create and send campaigns through Gmail.

**Live demo:** : link expired...

**Stack:** React (MUI), Express, PostgreSQL (Prisma), Redis, BullMQ

## Architecture

```text
browser ──▶ frontend (5173)
   │
   └──────▶ backend (5002) ──▶ postgres
                 │
                 └──▶ redis ◀── worker ──▶ Gmail API
```

The frontend is the web UI, and it calls the backend API. When a campaign is sent, the backend adds jobs to a BullMQ queue in Redis. The worker picks them up and sends the emails in the background, so the UI does not have to wait. PostgreSQL stores the application data.

## Getting started

You need Git, Docker with Compose, and a Google OAuth client.

### 1. Set up Google OAuth (required)

The API will not start without these credentials.

1. In [Google Cloud Console](https://console.cloud.google.com/), create an OAuth client of type **Web application**.
2. Add this authorized redirect URI:
   ```text
   http://localhost:5002/api/v1/auth/google/callback
   ```
3. Enable the **Gmail API** (needed to send campaigns).
4. Add the scope `https://www.googleapis.com/auth/gmail.send`.
5. If the app is **External** and in testing, add your account under **Test users**.

### 2. Run

```bash
git clone https://github.com/Tejasmagdum2309/SentIt.git
cd SentIt
cp .env.example .env
# add GOOGLE_CLIENT_ID and GOOGLE_CLIENT_SECRET to .env
docker compose up --build
```

Open the app at http://localhost:5173. The API runs at http://localhost:5002.

The first build takes longer because Docker downloads images and installs dependencies. Database migrations run automatically when the backend starts, so a new database gets its tables without extra steps.

**How configuration works:** you only provide the two Google values in the root `.env`. `docker-compose.yml` sets everything else (database, Redis, URLs and local default secrets) for you.

## Services

| Service  | Host port | Purpose             |
|----------|-----------|---------------------|
| Frontend | 5173      | Web UI (Nginx)      |
| Backend  | 5002      | REST API            |
| Worker   | none      | Background jobs     |
| Postgres | 5433      | Database            |
| Redis    | 6379      | BullMQ job queue    |

Inside Docker, services reach each other by name (`postgres:5432`, `redis:6379`). Postgres uses **5433** on your machine to avoid clashing with a local installation.

Data is kept in Docker volumes, so it survives restarts.

## Common commands

```bash
docker compose up -d --build     # run in the background
docker compose ps                # list containers
docker compose logs -f backend   # follow API logs
docker compose logs -f worker    # follow email job logs
docker compose up -d --build backend worker   # rebuild after backend changes
docker compose down              # stop, keep data
docker compose down -v           # stop and DELETE all data
```

## Configuration notes

- `docker-compose.yml` is for **local use only**. Its default database, JWT and encryption values are public, so never use them in production.
- `docker-compose.prod.yml` is for production and reads `backend/.env.production`, which you must create yourself.
- Frontend `VITE_*` values are set at build time, so rebuild after changing them.
- Never commit `.env` files containing real secrets.

## Troubleshooting

- **Backend exits on startup:** check the Google credentials in `.env`, then run `docker compose logs backend`.
- **Sending fails but login works:** check that the Gmail API is enabled and the `gmail.send` permission was granted.
- **`403: org_internal` on Google login:** set the OAuth audience to **External**.
- **`redirect_uri_mismatch`:** the redirect URI in Google Cloud must match the one above exactly.
- **Emails stay unsent:** check `docker compose logs worker`.
- **Port already in use:** change the host port in `docker-compose.yml`.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.