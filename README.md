# four-market-api

The REST API for **Four Market**, a marketplace app. Go with [Gin](https://gin-gonic.com), a
[Turso](https://turso.tech) (libSQL) database, coloured structured logging ([tint](https://github.com/lmittmann/tint)
over `log/slog`), and hot reload with [Air](https://github.com/air-verse/air). The frontend is
[four-market-web](https://github.com/AbiXnash/four-market-web).

## What it does so far

- **Kill switch:** the app reads its on/off flag from the `application_status` table (row `app_id = $APP_ID`) at
  start and every 30 minutes. While it's off, every request gets `503` with `"status": "offline"`. Every response
  carries `X-Application-Status: online|offline`.
- **Client header:** every request must send `Client-App: 4M`, or it gets `401`.

| Method | Path | What it returns |
|--------|------|-----------------|
| `GET` | `/` | `Hello there!` |
| `GET` | `/api/check/app` | Re-reads and returns the application status |

## Configuration

Set in `.env` (loaded with godotenv, and by `just` through `dotenv-load`):

| Variable | What it is |
|----------|------------|
| `TURSO_DATABASE_URL` | libSQL URL of the Turso database |
| `TURSO_AUTH_TOKEN` | Turso auth token |
| `APP_ID` | This app's row in `application_status` |
| `PORT` | Port to listen on |

## Run it

```bash
go run ./cmd          # or:
just dev              # air: rebuilds ./tmp/main on save
curl -H 'Client-App: 4M' localhost:$PORT/api/check/app
```

## Layout

| Path | What it is |
|------|------------|
| `cmd/main.go` | Loads `.env`, sets the logger, connects to Turso, starts the status monitor and the server |
| `internal/db/` | Turso connection |
| `internal/status/` | Application on/off status and the 30-minute refresh |
| `internal/middleware/` | Status header / kill switch, and the `Client-App` check |
| `internal/routes/`, `internal/server/` | Routes and the Gin server |
| `internal/logger/` | `slog` with tint |
