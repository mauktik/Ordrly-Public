# Ordrly

A self-hosted grocery list app with real-time household collaboration, smart sorting, and multi-store support.

## Features

- Shared grocery lists with household members
- Per-store item prioritization
- Smart sort that learns your shopping order per store
- Category-based organization with auto-suggestions
- Web and mobile (iOS/Android) clients

## Quick Start

1. Clone this repo:
   ```bash
   git clone https://github.com/mauktik/Ordrly-Public.git
   cd Ordrly-Public
   ```

2. Create your `.env` file:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set strong values for `JWT_SECRET` and `ADMIN_PASSWORD`.

3. Start the server:
   ```bash
   docker compose up -d
   ```

The app is now running at `http://localhost:8080`.

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `JWT_SECRET` | Secret key for signing auth tokens | **(required)** |
| `ADMIN_USERNAME` | Admin panel username | `admin` |
| `ADMIN_PASSWORD` | Admin panel password | **(required)** |

## Creating Users

Ordrly uses invite-based registration. To create the first user:

1. Go to the admin panel at `http://localhost:8080/api/admin/invites`
   (authenticate with your admin credentials)
2. Create an invite:
   ```bash
   curl -u admin:YOUR_ADMIN_PASSWORD \
     -X POST http://localhost:8080/api/admin/invites \
     -H "Content-Type: application/json" \
     -d '{"email": "you@example.com"}'
   ```
3. Use the returned invite code to register through the web UI.

## Updating

```bash
docker compose pull
docker compose up -d
```

## Data Persistence

Data is stored in Docker volumes:
- `orderly_data` — SQLite database
- `orderly_uploads` — uploaded icons

To back up your data:
```bash
docker compose exec ordrly cp /app/data/orderly.db /app/data/orderly.db.bak
docker cp $(docker compose ps -q ordrly):/app/data/orderly.db.bak ./backup.db
```

## Reverse Proxy (HTTPS)

For production use, put Ordrly behind a reverse proxy. Example with Caddy:

```
ordrly.example.com {
    reverse_proxy localhost:8080
}
```

## License

See [PRIVACY_POLICY.txt](PRIVACY_POLICY.txt) for the privacy policy.
