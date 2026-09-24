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
5. Builds `config.yaml`: first install copies `config.example.yaml`; updates merge the backup over `config.example.yaml`
6. Creates `.env` if missing — prompts for `DB_PASSWORD` **3 times** (all must match, no `'`), stores it single-quoted, `chmod 600`
7. Runs `scripts/setup_db.sh`: creates role + DB, backs up the DB (`/var/backups/pi-controller/`) if migrations are pending, applies only new migrations
8. Installs the newest web page release (GitHub `web-*`, commit contained in the deployed code; checksum verified; keeps last 3) — see [[Web Page]]
8b. Creates the TUI break-glass key `/opt/pi-controller/.tui-key` if missing and lists web users
9. Installs nginx (if missing), writes `/etc/nginx/sites-available/pi-controller` + `snippets/pi-controller-proxy.conf`, disables the default site, `nginx -t`, reload
10. Writes `/etc/systemd/system/pi-controller.service` (uvicorn on `127.0.0.1:8000` when nginx is up), enables + restarts it

Re-running the script is safe — it updates the existing install.

## nginx

**nginx:** `deploy.sh` installs nginx and serves everything on **port 80**: the web page at `/` (from
`/opt/pi-controller/web-current`, a placeholder until the first web release) and the API at `/api/` (proxied to
uvicorn, which listens on `127.0.0.1:8000` only). nginx rate-limits logins per IP, adds security headers, overwrites
`X-Forwarded-For` (so the backend sees the real client IP) and strips the TUI key header. Config:
`deploy/nginx/`. If `nginx -t` fails, the site is disabled and uvicorn stays reachable on `0.0.0.0:8000`.

Logs: `/var/log/nginx/pi-controller.{access,error}.log`.

## Settings persist across updates

- **`.env`** (`DB_PASSWORD`) is gitignored and only created on first install — never overwritten.
- **`config.yaml`** is gitignored (template: `config.example.yaml`) and rewritten by the TUI Settings screen. Before `git pull`, `deploy.sh` copies it to `config.yaml.bak-<timestamp>`. After the pull it rebuilds `config.yaml` from `config.example.yaml` + the backup: **every existing value is kept**, and options newly added by the update get their defaults. If the pull fails, the backup is restored and the deploy stops.
- Installs from before `config.yaml` was untracked: the update's `git pull` removes the tracked file, and the step above recreates it from the backup — nothing to do by hand.
- Only the newest 10 `config.yaml.bak-*` files are kept; older ones are deleted on deploy.

## Database updates

Only migrations not yet in `schema_migrations` run, each in its own transaction. If migrations are pending, a `pg_dump -Fc` backup is written to `/var/backups/pi-controller/pi_controller-<timestamp>.dump` first (newest 10 kept; set `BACKUP_KEEP` to change) (restore: `sudo -u postgres pg_restore -c -d pi_controller <file>`).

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
ExecStart=/opt/pi-controller/.venv/bin/uvicorn backend.main:app --host 127.0.0.1 --port 8000 --workers 1 --proxy-headers --forwarded-allow-ips 127.0.0.1
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Notes

- **Keep `--workers 1`.** The scheduler and runtime settings are per-process: with N workers each scheduled task runs N times and Settings changes reach only one worker.

- First deploy with accounts: create an admin — `sudo /opt/pi-controller/scripts/manage.sh create-user <name> --role admin`.
- TUI: local break-glass only, on this server — `sudo /opt/pi-controller/scripts/tui.sh`. See [[Users and Access]].
- Web page + API: `http://<server>/` (nginx, port 80). Plain HTTP — logins cross the LAN unencrypted until HTTPS is added.
- Check service status: `systemctl status pi-controller`
- Logs: `journalctl -u pi-controller -f`
