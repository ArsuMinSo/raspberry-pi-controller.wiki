# Installation

## Requirements

- Python 3.10+
- PostgreSQL 13+
- An SSH key pair accessible by the controller host
- Pi(s) with SSH enabled and the controller's public key in `~/.ssh/authorized_keys`

## Setup

```bash
git clone https://github.com/ArsuMinSo/raspberry-pi-controller.git
cd raspberry-pi-controller

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt      # production
pip install -r requirements-dev.txt  # + dev / test tools
```

## Database

```sql
-- run as postgres superuser
CREATE USER pi_controller WITH PASSWORD 'changeme';
CREATE DATABASE pi_controller OWNER pi_controller;
GRANT ALL ON SCHEMA public TO pi_controller;
```

Then apply the migrations in order (see [[Database Schema]]):

```bash
for f in migrations/*.sql; do psql -v ON_ERROR_STOP=1 -U pi_controller -d pi_controller -f "$f"; done
```

`scripts/setup_db.sh` does both steps (create user/DB, apply migrations).

## Configuration

Copy `.env.example` to `.env` and set `DB_PASSWORD`:

```bash
cp .env.example .env
# edit .env → DB_PASSWORD=changeme
```

`config.yaml` is not tracked in git — create it from the template: `cp config.example.yaml config.yaml` (`deploy.sh` does this on first install). Set `PI_CONTROLLER_CONFIG` to use a different path.

Edit `config.yaml` to match your environment — see [[Configuration]] for the full reference.

## Running

### Backend

```bash
source .venv/bin/activate
DB_PASSWORD=changeme uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 1
```

Interactive API docs available at `http://localhost:8000/api/v1/docs`.

The API needs a login — create the first admin: `sudo /opt/pi-controller/scripts/manage.sh create-user <name> --role admin` (see [[Users and Access]]).

### TUI

Local break-glass tool, run on the controller: `sudo /opt/pi-controller/scripts/tui.sh` — see [[Users and Access]].

Run it from the project venv, not the system Python — distro packages can be far older (Ubuntu 25.04 ships Textual 2.1.1; the TUI needs ≥ 8) and fail with `MarkupError` or `Error in stylesheet`.

Press `q` to quit. Ctrl+C is intentionally ignored to prevent accidental exit.

## SSH Key Setup

Generate a dedicated key pair:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_rpi -C "pi-controller"
```

Distribute it to Pis using one of:

- **Manual:** `ssh-copy-id -i ~/.ssh/id_rpi.pub pi@10.10.20.x`
- **Deploy Key screen:** Add the Pi to inventory with its IP, select it on Home, press `k`, enter the Pi's password.
- **Discovery + Deploy key:** In the Discovery screen, set probe auth to *Password*, enter the Pi password, enable *Deploy key*, run a scan — probes and deploys in a single pass.

## Running Tests

```bash
bash scripts/run_tests.sh          # all tests
bash scripts/run_tests.sh -k mac   # extra args go to pytest
```

Run it on any machine with a local PostgreSQL server, including the production server: it only uses the separate `pi_test` role and `pi_controller_test` database, never `pi_controller`. First run creates role `pi_test` + database `pi_controller_test` (via `sudo -u postgres`) and a `.venv` with dev dependencies. SSH is mocked — no live Pis needed. The fixture drops and rebuilds tables from `migrations/*.sql`, so the script refuses any `TEST_DATABASE_URL` not pointing at `pi_controller_test`, and unsets `DB_PASSWORD`; tests also set `PI_CONTROLLER_DISABLE_SCHEDULER=1` so app startup doesn't start the scheduler against the real database.
