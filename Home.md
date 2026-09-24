# Pi Controller Wiki

Remote supervisor for Raspberry Pi kiosks on an isolated LAN. Monitor health, execute commands, manage inventory, and deploy SSH keys — all from a terminal UI.

```
┌──────────────────────────────────────────┐
│  Textual TUI (terminal)                  │
└────────────────┬─────────────────────────┘
                 │ HTTP REST
┌────────────────▼─────────────────────────┐
│  FastAPI Backend                         │
│  Paramiko SSH executor (parallel)        │
└────────────────┬─────────────────────────┘
                 │
┌────────────────▼─────────────────────────┐
│  PostgreSQL                              │
│  raspberries · actions_log               │
└──────────────────────────────────────────┘
```

## Pages

- [[Installation]] — requirements, setup, running backend + TUI
- [[Web Page]] — browser UI at http://<server>/, development, releases
- [[Users and Access]] — roles, login, TUI break-glass key, activity log
- [[Configuration]] — config.yaml reference, .env
- [[TUI Guide]] — every screen, every keybinding
- [[API Reference]] — REST endpoints
- [[Database Schema]] — tables, indexes, constraints
- [[Deployment]] — systemd, production setup
- [[Development]] — project structure, running tests

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend API | FastAPI + Uvicorn |
| ORM | SQLAlchemy 2 |
| Database | PostgreSQL (psycopg2-binary) |
| SSH | Paramiko (parallel via ThreadPoolExecutor) |
| TUI | Textual |
| HTTP client | requests |
| Config | PyYAML + python-dotenv |
| Tests | pytest + httpx |
