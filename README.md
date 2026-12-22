# punt.sh

[![npm version](https://img.shields.io/npm/v/@lance0/punt.svg)](https://www.npmjs.com/package/@lance0/punt)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Sponsor](https://img.shields.io/badge/Sponsor-lance0-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/lance0)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/lance0)

Share terminal output with ANSI colors, syntax highlighting, and expiring pastes.

> **Hosted service retired.** Punt is no longer deployed at `punt.sh`. The source remains available and the repository is not archived. To use Punt, [self-host it](#self-hosting) and set `PUNT_API_URL` to your instance before using the CLI.

## Features

- **ANSI color preservation** - Terminal output looks exactly as intended
- **Syntax highlighting** - Opt-in code highlighting for 66 languages
- **CLI tool** - First-class command line experience
- **GitHub authentication** - Extended limits and paste management
- **Burn after read** - Self-destructing pastes
- **Private pastes** - View key required for access
- **No account required** - Anonymous pastes work out of the box

## Install

```bash
# npm
npm install -g @lance0/punt

# bun
bun install -g @lance0/punt

# or run without installing
npx @lance0/punt
```

## Quick Start

Start your [self-hosted instance](#self-hosting), then point the CLI at it. The CLI still defaults to the former hosted endpoint if you leave `PUNT_API_URL` unset.

```bash
export PUNT_API_URL=http://localhost:3000
```

```bash
# Pipe any command output
npm test 2>&1 | punt
docker logs myapp | punt
kubectl describe pod mypod | punt

# Custom expiry
command | punt --ttl 1h    # 1 hour
command | punt --ttl 7d    # 7 days

# Burn after read (auto-delete on first view)
cat secret.txt | punt --burn

# Private paste (requires view key)
echo "secret" | punt --private

# Syntax highlighting (auto-detects from file extension)
cat src/index.ts | punt              # Detects TypeScript
cat script.py | punt --lang python   # Or specify explicitly
```

## Authentication

Sign in with GitHub for extended limits:

```bash
punt login     # Sign in with GitHub
punt whoami    # Show current user
punt logout    # Sign out
```

**Benefits:**
- Extended TTL: up to 30 days (vs 7 days anonymous)
- Higher rate limits: 1000/day (vs 100/day)
- Manage pastes from your dashboard at `/me` on your instance

## CLI Commands

| Command | Description |
|---------|-------------|
| `punt` | Create paste from stdin |
| `punt --ttl <duration>` | Set expiry (30m, 2h, 7d, etc.) |
| `punt --burn` | Delete after first view |
| `punt --private` | Require view key |
| `punt --lang <lang>` | Syntax highlighting (ts, py, go, etc.) |
| `punt --cat <id>` | Fetch paste content |
| `punt --show <id>` | Open paste in browser |
| `punt --delete <id> <key>` | Delete a paste |
| `punt login` | Sign in with GitHub |
| `punt logout` | Sign out |
| `punt whoami` | Show current user |

## API Usage (curl)

No CLI? Use curl directly:

```bash
# Create paste
command | curl -X POST --data-binary @- http://localhost:3000/api/paste

# With options
command | curl -H "X-TTL: 1h" -H "X-Burn-After-Read: 1" \
  -X POST --data-binary @- http://localhost:3000/api/paste

# Syntax highlighting
cat file.ts | curl -H "X-Language: typescript" \
  -X POST --data-binary @- http://localhost:3000/api/paste
```

### Response

```
🏈 Punted!

   URL  http://localhost:3000/abc123
   Raw  http://localhost:3000/abc123/raw
   Expires in 24h
   Delete key: xyz789abc
```

Response headers include:
- `X-Paste-Id`: The paste ID
- `X-Delete-Key`: Key to delete the paste
- `X-RateLimit-Remaining`: Remaining requests today

## API Reference

Open `/docs` on your self-hosted instance for full API documentation.

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/paste` | Create paste |
| GET | `/:id` | View paste (HTML) |
| GET | `/:id/raw` | Raw content |
| DELETE | `/api/paste/:id/:key` | Delete paste |
| GET | `/swagger` | OpenAPI documentation |

### Headers

| Header | Description |
|--------|-------------|
| `X-TTL` | Expiry duration (e.g., `1h`, `7d`) |
| `X-Burn-After-Read` | `1` to delete after first view |
| `X-Private` | `1` to require view key |
| `X-Language` | Language for syntax highlighting |
| `Authorization` | `Bearer <token>` for auth |

## Self-Hosting

### Prerequisites

- [Bun](https://bun.sh) v1.0+
- [Turso](https://turso.tech) database (or local SQLite)

### Setup

```bash
git clone https://github.com/lance0/punt.git
cd punt
bun install
cp .env.example .env
# Edit .env with your credentials
bun run db:setup
bun run dev
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `TURSO_DATABASE_URL` | Turso database URL |
| `TURSO_AUTH_TOKEN` | Turso auth token |
| `BASE_URL` | Set to your instance’s public URL (or `http://localhost:3000` for local development) |
| `PORT` | Server port (default: 3000) |
| `TRUSTED_PROXY` | Set to `true` when behind a trusted proxy (Vercel, Cloudflare) |
| `GITHUB_CLIENT_ID` | GitHub OAuth client ID |
| `GITHUB_CLIENT_SECRET` | GitHub OAuth secret |
| `BETTER_AUTH_SECRET` | Session signing secret |
| `ADMIN_GITHUB_IDS` | Comma-separated GitHub user IDs for admin access |
| `ADMIN_TOKEN` | Token for admin API endpoints |
| `CRON_SECRET` | Secret for Vercel cron job authentication |

### Deployment

Configured for Vercel with Bun runtime. See `vercel.json`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup and guidelines.

## License

[MIT](LICENSE)
