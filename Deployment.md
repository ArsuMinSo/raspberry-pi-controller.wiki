# Deployment

Automated install/update to an Ubuntu server via `scripts/deploy.sh`.

```bash
curl -fsSL https://raw.githubusercontent.com/ArsuMinSo/raspberry-pi-controller/main/scripts/deploy.sh | sudo bash
# -- or --
sudo bash scripts/deploy.sh
```

## What it does

1. Checks prerequisites: `git`, `python3`, `pip3`, `psql`
2. Creates system user `pi_controller` (no login shell, no home dir)
3. Clones (or `git pull --ff-only` on re-run) into `/opt/pi-controller`
4. Creates venv at `/opt/pi-controller/.venv`, installs `requirements.txt`
5. Creates `.env` (prompts for `DB_PASSWORD` if missing), `chmod 600`
6. Runs `scripts/setup_db.sh` to provision PostgreSQL
7. Writes `/etc/systemd/system/pi-controller.service`, enables + restarts it

Re-running the script is safe — it updates the existing install and reuses the existing `.env`.

## systemd unit

```ini
[Unit]
Description=Pi Controller API
After=network.target postgresql.service

[Service]
Type=simple
User=pi_controller
WorkingDirectory=/opt/pi-controller
EnvironmentFile=/opt/pi-controller/.env
ExecStart=/opt/pi-controller/.venv/bin/uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 4
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Notes

- TUI is a separate client — run it wherever an admin needs it (`python -m frontend.main`), pointed at the backend host. It is not installed by `deploy.sh`.
- No auth on the API — deploy only on a trusted/isolated network. See [[Home]].
- Check service status: `systemctl status pi-controller`
- Logs: `journalctl -u pi-controller -f`
