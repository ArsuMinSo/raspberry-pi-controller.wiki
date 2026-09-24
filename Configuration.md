# Configuration

Main config lives in `config.yaml`. `config.yaml` is not tracked in git — create it from the template: `cp config.example.yaml config.yaml` (`deploy.sh` does this on first install). Set `PI_CONTROLLER_CONFIG` to use a different path. `network.*` and `ssh.*` settings can also be changed live from the TUI **Settings** screen (`s` on Home) without restarting the backend — changes persist back to `config.yaml`.

```yaml
database:
  host: localhost
  port: 5432
  user: pi_controller
  password: ${DB_PASSWORD}   # reads from .env
  db_name: pi_controller
  pool_size: 10

ssh:
  private_key_path: /home/you/.ssh/id_rpi   # RSA, ECDSA, or Ed25519
  username: pi                               # default SSH user on Pis
  timeout_s: 30
  retry_count: 3
  retry_delay_s: 1
  parallel_limit: 50                         # max concurrent SSH sessions

network:
  subnet: 10.10.20.1-10.10.20.254            # CIDR or start-end range
  scan_interval_s: 86400
  probe_ssh: true                            # SSH-probe during discovery
  probe_timeout_s: 5
  probe_username: pi                         # user for probe connections
  probe_auth: key                            # "key" or "password"
  probe_deploy_key: false                    # copy pub key during probe

server:
  host: 0.0.0.0
  port: 8000
  log_level: INFO
  workers: 4
```

## Field Reference

| Section | Field | Notes |
|---|---|---|
| database | password | `${DB_PASSWORD}` resolved from `.env` / env var |
| ssh | private_key_path | supports RSA, ECDSA, Ed25519 |
| ssh | parallel_limit | max concurrent SSH sessions (ThreadPoolExecutor) |
| network | subnet | accepts CIDR (`10.10.20.0/24`) or a start–end IP range |
| network | probe_auth | `key` uses `ssh.private_key_path`; `password` prompts in TUI, never saved to disk |
| network | probe_deploy_key | one-pass key install during discovery scan |

## .env

```bash
cp .env.example .env
# edit .env → DB_PASSWORD=changeme
```

Only `DB_PASSWORD` is required by default; anything referenced as `${VAR}` in `config.yaml` is resolved from the environment.

## `pi_commands` (optional)

Commands run on the Pis for fleet actions. Missing keys use these defaults:

```yaml
# Optional — commands run on the Pis for fleet actions (defaults shown)
pi_commands:
  reboot: LC_ALL=C nohup sh -c 'sleep 3; systemctl reboot' >/dev/null 2>&1 &   # no sudo: polkit allows logind reboot on Raspberry Pi OS
  throttled: cat /sys/devices/platform/soc/soc:firmware/get_throttled 2>/dev/null || vcgencmd get_throttled
  disk: df -P /
```

Edited in `config.yaml` only — not through the API or UI. Reboot needs polkit to allow logind reboot for the SSH user (Raspberry Pi OS default); otherwise set your own command. See [[Web Page]].
