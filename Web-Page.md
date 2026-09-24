# Web Page

`http://tv.omnika.home/` (nginx, port 80; or the server's IP) — log in with your account. Ionic + Angular app in `web/`.

- **Inventory:** search, status filter, numeric position sort, CPU/RAM/temp; select Pis → *Health check*
  (operator+) → live progress per Pi.
- **Menu** on the left: pinned open from 768 px wide; drag its right edge to resize (double-click resets); collapse with « (then ☰ opens it), pin again with 📌 — remembered per browser.
- **Fleet** (operator+): selection → *Diagnostics* (throttling / power / disk per Pi) or *Reboot* (confirm; a health
  check ~90 s later shows per Pi whether it really rebooted). Summary strip above the list: counts, stale Pis
  (click to select), hottest Pi, last health check.
- **Users** (admin): create (password twice, *must change at first login* on by default), change role, disable/enable,
  reset password, end sessions. Never deleted — disabled instead; the last active admin is protected.
- **Pi detail**, **Activity log** (operator+; Pi actions + logins/changes), **Account** (change password — entered twice —,
  sessions, logout). Accounts flagged *must change password* go to Account first.
- Session lives in the browser tab (sessionStorage), 12 h max.

**Develop:** `cd web && npm ci && npm start` → `http://localhost:4200`, `/api` proxied to the server
(`web/proxy.conf.json`). Tests: `npm test`. Build: `npm run build` → `web/www`.

## Release

**Release** (from a dev machine with `gh` logged in; working tree clean and pushed):

```bash
bash scripts/release_web.sh      # builds web/, publishes GitHub release web-<date>-<sha> (tar.gz + .sha256)
```

The server picks it up on the next `sudo ./scripts/deploy.sh`: it installs the newest `web-*` release whose commit
is part of the deployed code (so the page is never newer than the API), verifies the checksum, switches
`/opt/pi-controller/web-current` atomically and keeps the last 3. Offline / no release → keeps the current page.

Theme: Noctura graphite (dark, warm cream text, muted graphite accent) — `web/src/theme/variables.scss`.

Roles and login: [[Users and Access]]. Deploy: [[Deployment]].
