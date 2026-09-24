# API Reference

Everything is under **`/api/v1`**. Full interactive docs at `http://localhost:8000/api/v1/docs`.
All endpoints need `Authorization: Bearer <token>` from `POST /api/v1/auth/login`, except login and `GET /health`.
Minimum role in the last column.

**Long operations run in the background** (health check, execute, kill, restart, discovery): the `POST` returns
`{action_id, status: "queued"}` at once; poll `GET /actions/{action_id}` (~1 s) — per-Pi results appear as each Pi
finishes (`done`/`total`), `finished: true` at the end. Jobs cut off by a backend restart are marked `interrupted`.

| Method | Path | Description | Role |
|--------|------|-------------|------|
| `POST` | `/auth/login` | Username + password → 12 h session token | public |
| `POST` | `/auth/logout` | End this session | any |
| `GET` | `/auth/me` | Current user | any |
| `POST` | `/auth/me/password` | Change own password (current + new twice) | any |
| `GET`/`DELETE` | `/auth/me/sessions[/{id}]` | List / end own sessions | any |
| `GET`/`POST` | `/users` | List / create users | admin |
| `PATCH` | `/users/{id}` | Change role, enable/disable (disable ends sessions) | admin |
| `POST` | `/users/{id}/password` | Reset password (ends sessions) | admin |
| `POST` | `/users/{id}/revoke-sessions` | Log a user out everywhere | admin |
| `GET` | `/health` | Backend + DB liveness | public |
| `GET` | `/actions/{action_id}` | Progress + per-Pi results of any background action | viewer |
| `POST` | `/pi/reboot` | Reboot selected Pis (background; see `pi_commands.reboot`) | operator |
| `POST` | `/diagnostics` | Throttling/under-voltage flags + root disk usage per Pi (background) | operator |
| `GET` | `/fleet/summary?stale_hours=24` | Counts, stale / never-seen Pis, top 5 by temp / CPU / RAM (DB only) | viewer |
| `GET` | `/pi/list` | List Pis (status/tags/version filter, paginated) | viewer |
| `GET` | `/pi/{position}/status` | Single Pi detail | viewer |
| `POST` | `/pi` | Create Pi | admin |
| `PATCH` | `/pi/{position}` | Update Pi fields | admin |
| `DELETE` | `/pi/{position}` | Delete Pi | admin |
| `POST` | `/pi/bulk` | Bulk create with MAC deduplication | admin |
| `POST` | `/pi/deploy-key` | Deploy SSH public key via password auth | admin |
| `POST` | `/command/execute` | Run shell command on Pis | admin |
| `GET` | `/command/{action_id}` | Get command results | viewer |
| `POST` | `/process/kill` | Kill process by name (SIGTERM or SIGKILL) | operator |
| `POST` | `/service/restart` | Restart systemd unit | operator |
| `POST` | `/health/trigger` | Trigger health check (selected or all) | operator |
| `GET` | `/health/{action_id}` | Get health check results | viewer |
| `POST` | `/discovery/scan` | Scan subnet, probe Pis, update DB (background → `action_id`) | operator |
| `GET` | `/discovery/scan/{action_id}` | Discovery result | viewer |
| `GET` | `/logs` | Pi operations log (actions_log) | operator |
| `GET` | `/logs/events` | Logins, edits, settings, user changes (audit_events) | operator |
| `GET` | `/tasks` | Scheduled tasks | operator |
| `POST`/`PATCH`/`DELETE` | `/tasks[/{id}]` | Manage scheduled tasks | admin |
| `GET` | `/settings` | Get current SSH + network config | admin |
| `PATCH` | `/settings` | Update config (persisted to config.yaml) | admin |
| `POST` | `/settings/test` | Test SSH connection to IP | admin |

Routes are grouped by file in `backend/routes/`. Roles, sessions and the audit trail: [[Users and Access]]. Design: `docs/design/web-service.md`.

