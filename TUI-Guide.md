# TUI Guide

## Home — Inventory Grid

The main screen. Lists all Pis with position, hostname, IP, MAC, status, Pi version, CPU/RAM/temp, Pi time, uptime, tags, and last-seen time. Pi time and uptime are populated by a health check (`h`) and blank until one has run.

| Key | Action |
|-----|--------|
| `r` | Refresh inventory |
| `Space` | Toggle selection on current row |
| `a` | Select all |
| `A` | Deselect all |
| `n` | Add new Pi (opens form) |
| `e` | Edit Pi under cursor |
| `d` | Delete selected Pi(s) — shows confirmation dialog |
| `x` | Execute command on selected Pi(s) |
| `h` | Health check on selected Pi(s) |
| `l` | View action logs |
| `D` | Open Discovery screen |
| `k` | Deploy SSH key to selected Pi(s) |
| `s` | Settings |

**Sorting:** Click any column header to sort ascending, click again to sort descending. Active column shows ▲ or ▼. IP column sorts numerically (`.9` before `.10`).

**Selection:** Selected Pis are marked ✓. Commands (`x`, `h`, `k`, `d`) operate on the selection; if nothing is selected, they act on the row under the cursor.

**Deletion safety:** `d` always shows a confirmation dialog listing targets (up to 10, then "… and N more"). Enter confirms, Esc cancels.

## Discovery — Scan & Add Pis

Scans a subnet for live hosts, SSH-probes each one for hostname / Pi version / MAC, and lets you add results to the database.

**Open:** `D` from Home.

| Key | Action |
|-----|--------|
| `s` | Start scan |
| `Space` | Toggle selection on current row |
| `a` | Bulk-add selected rows (or single-add row under cursor) |
| `Esc` | Back |

Click any column header to sort results (selections survive the sort).

### Scan range

Enter **From** and **To** IPs (e.g. `10.10.30.1` → `10.10.30.254`). **Save** persists the range, **Scan** saves-and-scans in one step. Accepts a CIDR block in `config.yaml` or a start–end range in the UI.

### Probe settings

Visible when *SSH probe* is checked:

| Field | Description |
|-------|-------------|
| User | SSH username for probe connections |
| Key / Password | Auth method. Key uses `config.yaml` key path. Password entered here, never saved to disk. |
| Deploy key | Password auth only. Copies the controller's public key to `~/.ssh/authorized_keys` on each Pi during the probe. |

### Adding discovered Pis

- **Single add** (`a`, no selection): opens Add Pi form pre-filled with IP, hostname, Pi version, MAC. Position defaults to next free `00-NNN` slot.
- **Bulk add** (`a`, rows selected): assigns sequential `00-NNN` positions automatically, skips already-registered MACs, reports skip reasons. Pis with no MAC (scanned without SSH probe) are skipped with a warning — MAC is required.

Already-registered Pis with matching IPs get hostname/MAC/Pi version/serial refreshed automatically after a scan. Non-responding Pis are marked `unreachable`.

## Execute — Run Commands

Runs a shell command on selected Pis in parallel via SSH.

**Open:** select Pis on Home → `x`.

Type a command, press **Enter**. Results table shows exit code, stdout preview, stderr preview per Pi.

| Field | Description |
|-------|--------------|
| Sudo | Runs as root. Password entered here is piped to `sudo -S` non-interactively (via a temp script, to sidestep heredoc/here-string conflicts). Blank password falls back to bare `sudo <command>` (needs passwordless sudo on the Pi). |
| Detach | Backgrounds the command (`nohup … </dev/null &>/dev/null & disown`) so SSH returns immediately instead of blocking until the command finishes. Needed for `reboot`/`shutdown`/long-running commands — the stdin redirect matters, without it the backgrounded process keeps the SSH channel open until timeout. |

Max concurrent SSH sessions is read from **Settings** (`s` on Home → Parallel) on screen mount — same `ssh.parallel_limit` used by health checks and discovery, not a separate per-run field.

| Key | Action |
|-----|--------|
| `v` / `Enter` | View full stdout/stderr for row under cursor |
| `Esc` | Back |

Results shown once all Pis respond. Failed Pis show error reason (auth failure, timeout, etc.).

Click any column header (Position, Exit, Stdout, Stderr, Error) to sort ascending, click again to sort descending — same behavior as the Home grid.

## Health Check

Collects CPU load %, RAM%, temperature, and the Pi's clock/uptime (both parsed from a single `uptime` SSH call) via SSH. Also refreshes hostname/MAC/Pi version/serial in the database from live values. Pi Time and Uptime also appear as columns on the Home grid once a check has run.

**Open:** select Pis on Home → `h`.

| Key | Action |
|-----|--------|
| `t` | Trigger check on all Pis |
| `Esc` | Back |

If Pis were selected on Home, check runs on those immediately; `t` checks every reachable Pi instead. Runs in parallel.

After completion: reachable → `status=reachable`, `last_seen` refreshed, hardware fields updated. Unreachable → `status=unreachable`.

## Deploy Key

Installs the controller's SSH public key on one or more Pis using password auth — equivalent to `ssh-copy-id`. Use during initial setup before switching to key auth.

**Open:** select Pi(s) on Home → `k`. Enter SSH password, press **Deploy Key**. Results show per-Pi success/failure with error reason.

## Logs

Append-only audit log of every action — commands, health checks, discoveries, key deployments. Nothing is ever deleted.

**Open:** `l` from Home. If Pi(s) are selected on Home, Logs opens pre-filtered to those Pi(s).

| Key | Action |
|-----|--------|
| `v` / `Enter` | View full stdout/stderr for selected row |
| `f` | Toggle the selected-Pi(s) filter on/off |
| `m` | Load more entries (fetch limit +300, capped at 1000) |
| `r` | Refresh |
| `Esc` | Back |

Filtering is client-side (matches any Pi in the entry's `pis_selected` against the Home selection) — the backend `/logs` endpoint only filters by a single position. "Load more" re-fetches from the server with a higher `limit` (server max 1000).

## Settings

Live-edit SSH and network config without restarting the backend. Saved to `config.yaml`, effective immediately.

**Open:** `s` from Home.

| Field | Description |
|-------|-------------|
| SSH key path | Path to private key on controller host |
| SSH username | Default user for command/health SSH sessions |
| SSH timeout | Per-connection timeout in seconds |
| Retry count | SSH retry attempts on failure |
| Retry delay | Seconds between retries |
| Parallel | Max concurrent SSH sessions — `ssh.parallel_limit`, applies to health checks, discovery, and Execute |

**Test connection** verifies SSH access to a specific IP before saving.

## Position Format

Every Pi has a **position**, either a plain number of 1–10 digits (e.g. `42`) or the legacy room-unit slot `XX-YYY` (e.g. `01-003` = room 1, unit 3; `00` = uncategorised). Positions are unique and can be renamed from the edit form. The Home grid sorts them numerically (`9` before `10`). Newly discovered, unassigned Pis get an auto `00-NNN` slot.

The **MAC address** is required and unique (it's the database key); the all-zeros placeholder is rejected. A health check refreshes a Pi's MAC from the device unless another Pi already holds it (logged, skipped).
