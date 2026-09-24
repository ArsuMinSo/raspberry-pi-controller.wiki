# Users and Access

The API requires a login. Every action is recorded with the name of whoever did it.

## Roles

| Role | Can |
|------|-----|
| **viewer** | See inventory, Pi status, health results, action results (no activity log) |
| **operator** | viewer + activity log, run health checks, kill processes, restart services, discovery scan, view scheduled tasks |
| **admin** | everything: run arbitrary commands (incl. sudo), add/edit/delete Pis, deploy SSH key, settings, scheduled tasks, users |

Full per-endpoint table: [[API Reference]].

## Logging in

`POST /api/v1/auth/login` with username + password → a session token, sent as `Authorization: Bearer <token>`.

- Sessions last **12 hours** from login, then log in again.
- 5 wrong passwords for the same username from the same address → locked for 15 minutes.
- Changing your password, an admin resetting it, or an admin disabling your account ends your other sessions.
- Passwords: at least 12 characters; setting or changing asks **twice** (entry + confirmation).

**Try it in the browser:** open `http://<server>/api/v1/docs` → `POST /auth/login` → *Try it out* → copy the
`token` from the response → **Authorize** (top right) → paste the token → every endpoint now runs as you.
Log out with `POST /auth/logout` when done.

## Managing users (on the server)

```bash
sudo /opt/pi-controller/scripts/manage.sh create-user <name> --role admin   # first admin
sudo /opt/pi-controller/scripts/manage.sh list-users
sudo /opt/pi-controller/scripts/manage.sh reset-password <name>
```

Admins can also do this in the web page (**Users**, admin only) or through the API (`/api/v1/users`). Users are never deleted
(their history refers to them); disable them instead. The last active admin can't be demoted or disabled.

## TUI — local break-glass access

The TUI is the backup way in when the web page or accounts are broken:

```bash
sudo /opt/pi-controller/scripts/tui.sh
```

- Runs **on the controller only**, with sudo. No account needed — it reads `/opt/pi-controller/.tui-key`
  (created by `deploy.sh`, mode 600) and talks to the backend on `127.0.0.1`.
- Has admin rights. Actions are logged as `local-tui (<your unix user>)`.
- The backend accepts the key only on direct connections from `127.0.0.1` without `X-Forwarded-For`, so it can't be
  used over the network (nginx also strips the key header).
- Rotate the key: `sudo /opt/pi-controller/scripts/manage.sh rotate-tui-key`.

## Activity log

- **Pi operations** (health, execute, kill, restart, discovery) → `actions_log`, column `user` + `user_id`.
  Scheduled tasks run as the user who last edited them (`scheduler` if none). API: `GET /api/v1/logs`.
- **Everything else** → `audit_events`: `login`, `login_failed`, `login_blocked`, `logout`, `password_changed`,
  `session_revoked`, `permission_denied`, `pi_created/updated/deleted`, `pi_bulk_created`, `deploy_key`,
  `settings_changed` (from → to), `task_created/updated/deleted`, `user_created/role_changed/enabled/disabled/password_reset`,
  `tui_key_rotated`. API: `GET /api/v1/logs/events`. Append-only (DB rule blocks deletes). Passwords are never logged.
