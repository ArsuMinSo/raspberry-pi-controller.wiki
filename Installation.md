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

Tables are created automatically on first backend start (see `migrations/001_init.sql`, or [[Database Schema]]).

There's also a helper script: `scripts/setup_db.sh`.

## Configuration

Copy `.env.example` to `.env` and set `DB_PASSWORD`:

```bash
cp .env.example .env
# edit .env → DB_PASSWORD=changeme
```

Edit `config.yaml` to match your environment — see [[Configuration]] for the full reference.

## Running

### Backend

```bash
source .venv/bin/activate
DB_PASSWORD=changeme uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 4
```

Interactive API docs available at `http://localhost:8000/docs`.

### TUI

```bash
source .venv/bin/activate
python -m frontend.main
```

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
source .venv/bin/activate
pytest tests/ -v
```

Tests use an in-memory SQLite database and mocked SSH. No live Pis or running PostgreSQL required.
