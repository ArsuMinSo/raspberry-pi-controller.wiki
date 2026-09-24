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
3. Clones (or `git pull --ff-only` on re-run) into `/opt/pi-controller` — on re-run, `config.yaml` is backed up first (see below)
4. Creates venv at `/opt/pi-controller/.venv`, installs `requirements.txt`
5. Merges the backed-up settings into the new `config.yaml`
6. Creates `.env` if missing — prompts for `DB_PASSWORD` **3 times** (all must match, no `'`), stores it single-quoted, `chmod 600`
7. Runs `scripts/setup_db.sh`: creates role + DB, backs up the DB (`/var/backups/pi-controller/`) if migrations are pending, applies only new migrations
8. Writes `/etc/systemd/system/pi-controller.service`, enables + restarts it

Re-running the script is safe — it updates the existing install.

## Settings persist across updates

- **`.env`** (`DB_PASSWORD`) is gitignored and only created on first install — never overwritten.
- **`config.yaml`** is tracked in git but rewritten by the TUI Settings screen. Before `git pull`, `deploy.sh` copies it to `config.yaml.bak-<timestamp>` and resets the tracked file so the pull can fast-forward. After the pull it merges the two: **every existing value is kept**, and options newly added by the update get their defaults. If the pull fails, the backup is restored and the deploy stops.
- Backups are not deleted automatically — clean up old `config.yaml.bak-*` files when you like.

## Database updates

Only migrations not yet in `schema_migrations` run, each in its own transaction. If migrations are pending, a `pg_dump -Fc` backup is written to `/var/backups/pi-controller/pi_controller-<timestamp>.dump` first (restore: `sudo -u postgres pg_restore -c -d pi_controller <file>`).

If a migration fails: it is rolled back (DB unchanged), `/opt/pi-controller` is reset to the previous commit, `config.yaml` is restored, and the service is **not** restarted — it keeps running the old version. Fix the cause (the error says what, e.g. placeholder MACs) and re-run.

The first deploy after this change re-applies `001` and `002` once to fill `schema_migrations` — both are idempotent. See [[Database Schema]].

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
ExecStart=/opt/pi-controller/.venv/bin/uvicorn backend.main:app --host 0.0.0.0 --port 8000 --workers 1
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Notes

- **Keep `--workers 1`.** The scheduler and runtime settings are per-process: with N workers each scheduled task runs N times and Settings changes reach only one worker.

- TUI is a separate client — run it wherever an admin needs it (`python -m frontend.main`), pointed at the backend host. It is not installed by `deploy.sh`.
- No auth on the API — deploy only on a trusted/isolated network. See [[Home]].
- Check service status: `systemctl status pi-controller`
- Logs: `journalctl -u pi-controller -f`
