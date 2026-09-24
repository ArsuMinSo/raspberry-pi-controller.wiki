# API Reference

Full interactive docs at `http://localhost:8000/docs` (Swagger UI, live from the running backend).

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Backend + DB liveness |
| `GET` | `/pi/list` | List Pis (status/tags/version filter, paginated) |
| `GET` | `/pi/{position}/status` | Single Pi detail |
| `POST` | `/pi` | Create Pi — `mac` required, unique, not all-zeros (409 on duplicate position/MAC) |
| `PATCH` | `/pi/{position}` | Update Pi fields; `position` in body renames it (409 if taken) |
| `DELETE` | `/pi/{position}` | Delete Pi |
| `POST` | `/pi/bulk` | Bulk create — skips duplicate positions/MACs per item |
| `POST` | `/pi/deploy-key` | Deploy SSH public key via password auth |
| `POST` | `/command/execute` | Run shell command on Pis |
| `GET` | `/command/{action_id}` | Get command results |
| `POST` | `/process/kill` | Kill process by name (SIGTERM or SIGKILL) |
| `POST` | `/service/restart` | Restart systemd unit |
| `POST` | `/health/trigger` | Trigger health check (selected or all) |
| `GET` | `/health/{action_id}` | Get health check results |
| `POST` | `/discovery/scan` | Scan subnet, probe Pis, update DB |
| `GET` | `/logs` | Query audit log |
| `GET` | `/settings` | Get current SSH + network config |
| `PATCH` | `/settings` | Update config (persisted to config.yaml) |
| `POST` | `/settings/test` | Test SSH connection to IP |

Routes are grouped by file in `backend/routes/`: `pi.py`, `health.py`, `command.py`, `process.py`, `service.py`, `logs.py`, `discovery.py`, `settings.py`. See [[Development]] for the full project structure.

No auth — backend trusts localhost / isolated LAN by design (see [[Home]] tech stack / locked decisions).
