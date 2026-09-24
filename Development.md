# Development

## Project Structure

```
pi-controller/
├── backend/
│   ├── main.py              FastAPI app, route registration
│   ├── config.py            YAML loader, runtime overrides (persist to disk)
│   ├── database.py          SQLAlchemy engine, session factory
│   ├── models.py             Pi, ActionLog ORM models
│   ├── schemas.py            Pydantic request/response schemas
│   ├── routes/
│   │   ├── pi.py            /pi/* — CRUD, bulk add, deploy-key
│   │   ├── health.py        /health/* — trigger + results
│   │   ├── command.py       /command/* — execute + results
│   │   ├── process.py       /process/kill
│   │   ├── service.py       /service/restart
│   │   ├── logs.py          /logs — audit log query
│   │   ├── discovery.py     /discovery/scan
│   │   └── settings.py      /settings — live config PATCH + SSH test
│   └── services/
│       ├── ssh_executor.py  Paramiko wrapper, parallel execution
│       ├── discovery.py     Ping sweep + parallel SSH probe
│       ├── health_check.py  CPU/mem/temp/time/uptime collection + DB update
│       └── audit_log.py     Append-only action log helpers
├── frontend/
│   ├── main.py               Textual App, screen routing
│   ├── api_client.py         HTTP client for all backend endpoints
│   ├── config.py             Backend URL
│   └── screens/
│       ├── home.py           Inventory grid, sortable columns
│       ├── discovery.py      Subnet scan, probe settings, bulk add
│       ├── execute.py        Command input + parallel results table
│       ├── health.py         Health check results
│       ├── logs.py           Audit log viewer
│       ├── manage_pi.py      Add / edit Pi form (modal)
│       ├── deploy_key.py     SSH key deployment (modal)
│       ├── settings.py       SSH/network settings (modal)
│       ├── confirm.py        Yes/no confirmation dialog (modal)
│       └── detail.py         Full stdout/stderr viewer (modal)
├── tests/
│   ├── conftest.py
│   ├── test_api_routes.py
│   ├── test_database.py
│   └── test_ssh_executor.py
├── migrations/
│   ├── 001_init.sql          DDL — see [[Database Schema]]
│   └── 002_mac_pk.sql        MAC primary key, stats columns, scheduled_tasks
├── scripts/
│   ├── deploy.sh              see [[Deployment]]
│   └── setup_db.sh
├── systemd/
│   └── pi-controller.service
├── config.example.yaml       Config template → copy to config.yaml (gitignored, edited by Settings screen)
├── requirements.txt
├── requirements-dev.txt
└── .env.example
```

## Running Tests

```bash
bash scripts/run_tests.sh          # all tests
bash scripts/run_tests.sh -k mac   # extra args go to pytest
```

Run it on any machine with a local PostgreSQL server, including the production server: it only uses the separate `pi_test` role and `pi_controller_test` database, never `pi_controller`. First run creates role `pi_test` + database `pi_controller_test` (via `sudo -u postgres`) and a `.venv` with dev dependencies. SSH is mocked — no live Pis needed. The fixture drops and rebuilds tables from `migrations/*.sql`, so the script refuses any `TEST_DATABASE_URL` not pointing at `pi_controller_test`, and unsets `DB_PASSWORD`; tests also set `PI_CONTROLLER_DISABLE_SCHEDULER=1` so app startup doesn't start the scheduler against the real database.

## Locked Design Decisions

From project working memory (`CLAUDE.md`) — current implementation has evolved past some of these, noted where applicable:

- ~~Position (`XX-YYY`) is the primary identifier, MAC not unique~~ — **superseded:** MAC is the DB primary key (unique, required); position (number or legacy `XX-YYY`) is the unique, renameable handle used in UI/API
- Append-only audit log — no deletes (enforced by a DB rule, not just app logic)
- Trust admin: no shell sanitization on executed commands
- Single user (`admin`) — multi-user is a future v2 idea
- ~~No auth on the API~~ — **superseded:** users/roles/sessions + audit trail; TUI via local break-glass key ([[Users and Access]])
- SSH execution is **parallel** (`ThreadPoolExecutor`, `parallel_limit` in config) — superseded the original "serial v1" plan
- Frontend is **Textual**, not the originally planned PyRatatui
- Retry 3x immediate on SSH failure
- Unreachable Pi → marked `unreachable` (expected state if powered off)
- IP change with same MAC → update IP, mark reachable
