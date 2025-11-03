# Game Master Core — Feature Outline

A modern, Linux-first Ultima Online server core (ServUO lineage) built for Docker, Redis, and MySQL with clean integration to a website and real-time WebSocket services.

## Highlights

- Linux-first, Docker-native deployment
- Redis world persistence, MySQL website sync
- Real-time WebSocket bridge for game, admin, and site features
- Clean separation of engine, scripts, and services

## Gameplay & Engine

- Entity system for Mobiles, Items, Containers, Equipment
- Parent/child ownership with safe reconstruction on load
- Region services, timers, and scheduler
- Command system and GM tooling (gumps, remote admin hooks)
- Packet handling with extensible handlers

## Networking & WebSockets

- Secure WebSocket gateway for real-time features:
  - Authenticated sessions (token/API key) with per-account/role channels
  - Live shard status and presence updates
  - Chat relay (global, guild, party), with moderation hooks
  - Event stream: logins/logouts, deaths, looting, achievements, alerts
  - Admin console: broadcast messages, kick/page handling, soft actions
  - Metrics feed: population, TPS, save/load progress, health pings
  - In-game notifications to the web (mail, auctions, vendors, paging)
- Reliability and flow control:
  - Heartbeats, ping/pong, idle timeouts, backpressure handling
  - Reconnect with session resume (graceful recovery on network blips)
  - Rate limiting per channel and per-IP
  - Versioned JSON schemas and event types for forward/backward compatibility
- Extensibility:
  - Topic-based subscriptions (rooms/channels) and fine-grained ACLs
  - Pluggable serializers and message middleware (logging, auditing)

## Persistence & Data

- Redis-backed world save/load with two-phase hydrate/deserialize
- Deterministic reconstruction order so equipment and parent references persist
- Safe lookups via `World.FindItem`/`World.FindMobile` during deserialization
- Snapshot-friendly boot with recovery logging and metrics
- Results are typically 0.04ms binary save, no save messages in-game, and no world freeze at all.  Every 5 minutes (by default)!

## Accounts & Website Sync

- In-game account creation mirrored to MySQL for the website
- Website registration creates synchronized game accounts
- Password changes in-game (`[Password`) propagate to the website
- Centralized sync helper used by prompts, commands, GM tools, and remote admin

## Security

- Role-based permissions across commands, WebSocket channels, and admin endpoints
- Sanitized input for web-driven flows and rate-limited sensitive actions
- Environment-driven secrets; no credentials in code

## Operations & Deployment

- Docker Compose stack for shard, Redis, and MySQL
- Health checks (e.g., MySQL) for reliable startup
- Structured logs suitable for container platforms
- Graceful shutdown and safe world saves

## Developer Experience

- Scripted C# content with clear extension points
- Fast inner loop in VS Code with integrated tests
- Diagnostics for load/save, WebSocket sessions, and sync operations

## Extensibility

- Pluggable persistence strategies (default: Redis)
- Modular systems for services, events, and admin tooling
- Web/API integration points for custom dashboards and automations

## AI Bots & Admin (Ollama)

- Scalable Ollama inference pool:
  - Multiple Ollama containers (`ollama1`..`ollama20`) with optional GPU reservation via NVIDIA runtime.
  - Default ports mapped `11435–11454` to `11434` for parallel model serving.
  - Configurable via environment: `OLLAMA_HOST`, `OLLAMA_MODEL` (e.g., `qwen2.5:0.5b`, `deepseek-r1:8b`).
- AI Bot Spawner API (`src/bots/bot-api.js`):
  - Endpoints: `POST /spawn`, `GET /status`, `POST /shutdown`, `GET /health`.
  - Spawns N AI-driven player bots connected to the shard.
  - Uses Redis (`redis-bots`) for bot coordination and `GAME_WS_URL`/`GAME_API_URL` for shard integration.
  - Sample usage:

    ```bash
    curl -X POST http://localhost:9001/spawn \
      -H "Content-Type: application/json" \
      -d '{"count":10}'
    ```

- AI Shard Admin API (`src/bots/admin-api.js`):
  - Chat-based world-building/admin interface powered by Ollama.
  - Endpoints: `POST /admin/chat`, `GET /admin/history`, `POST /admin/clear`, `GET /admin/stats`, `GET /health`.
  - Scans server `Scripts` to build a knowledge base; maintains conversation memory; can request confirmation for impactful changes.
  - Sample usage:

    ```bash
    curl -X POST http://localhost:9003/admin/chat \
      -H "Content-Type: application/json" \
      -d '{
        "message":"add a wooden bridge here",
        "adminName":"Kalan",
        "location":{"x":1000,"y":1000,"z":0}
      }'
    ```

- Key environment variables:
  - `OLLAMA_HOST`, `OLLAMA_MODEL`
  - `GAME_WS_URL`, `GAME_API_URL`, `GAME_EVENTS_WS_URL`
  - `REDIS_URL` (bots), `BOT_API_PORT` (default `9001`), `ADMIN_API_PORT` (default `9003`)

## Roadmap (suggested)

- Snapshot pruning and backup/restore tooling
- WebSocket replay/backfill buffers for dashboards
- Prometheus/OpenTelemetry metrics and tracing
- CI/CD pipelines and prebuilt container images

---

If you enjoy this project, consider supporting it:

- Donations: <https://square.link/u/RkJd6gbG>

---

❤️ Thank you to all our supporters ❤️
