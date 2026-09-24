# Database Schema

Defined in `migrations/*.sql`, applied in order by `scripts/setup_db.sh` (not automatically by the backend). Applied migrations are recorded in the `schema_migrations` table, so each runs once. Every migration runs in a single transaction with its record — if it fails, nothing is changed. When migrations are pending on a database that already has tables, a `pg_dump` backup is written to `/var/backups/pi-controller/` first.

| Migration | Does |
|-----------|------|
| `001_init.sql` | Initial `raspberries` + `actions_log` |
| `002_mac_pk.sql` | MAC becomes primary key (drops `id`), `position` widened to VARCHAR(20), MACs lowercased, health-stat columns, `scheduled_tasks` table. **Aborts without changes** if any Pi has the all-zeros placeholder MAC or two Pis share a MAC — fix those rows first. |

## `raspberries`

| Column | Type | Notes |
|--------|------|-------|
| mac | VARCHAR(17) PK | lowercase `xx:xx:xx:xx:xx:xx`, required, never all-zeros |
| serial | VARCHAR(255) | /proc/cpuinfo serial |
| hostname | VARCHAR(255) | |
| position | VARCHAR(20) UNIQUE | plain number (1–10 digits) or legacy `XX-YYY`; renameable; used in API paths |
| pi_version | SMALLINT | 2/3/4/5 |
| current_ip | INET | |
| status | VARCHAR(20) | `reachable` / `unreachable`, default `unreachable` |
| last_seen | TIMESTAMP | |
| tags | TEXT[] | default `{}` |
| cpu_1m / cpu_5m / cpu_15m | DOUBLE PRECISION | load %, from last health check |
| mem_percent / temp_c | DOUBLE PRECISION | from last health check |
| created_at / updated_at | TIMESTAMP | |

Indexes: `status`, `tags` (GIN), `position`.

## `actions_log`

Append-only audit log — a `DO INSTEAD NOTHING` rule blocks all `DELETE`s.

| Column | Type | Notes |
|--------|------|-------|
| id | SERIAL PK | |
| timestamp | TIMESTAMP | default NOW() |
| user | VARCHAR(255) | default `admin` |
| pis_selected | TEXT[] | position strings, NOT NULL |
| action | VARCHAR(50) | `kill` / `restart` / `execute` / `health` / `status` / `discovery` |
| command | TEXT | |
| exit_code | INT | |
| stdout / stderr | TEXT | |
| status | VARCHAR(20) | `success` / `fail` / `partial_fail` / `running` / `queued` |
| retry_count | SMALLINT | default 0 |
| duration_ms | INT | |

Indexes: `timestamp DESC`, `user`, `status`.

## `schema_migrations`

| Column | Type | Notes |
|--------|------|-------|
| filename | VARCHAR(255) PK | e.g. `002_mac_pk.sql` |
| applied_at | TIMESTAMP | default NOW() |

Created by `setup_db.sh`, not by a migration.

## `scheduled_tasks`

| Column | Type | Notes |
|--------|------|-------|
| id | SERIAL PK | |
| name | VARCHAR(255) | |
| cron | VARCHAR(100) | cron expression |
| task_type | VARCHAR(20) | `command` / `health` / `discovery` |
| command | TEXT | for `command` tasks |
| pis | TEXT[] | positions, default `{}` |
| enabled | BOOLEAN | default true |
| last_run | TIMESTAMP | |
| last_status | VARCHAR(20) | |
| last_action_id | INT | `actions_log.id` of last run |
| created_at | TIMESTAMP | |

## Raw DDL

See [`migrations/`](https://github.com/ArsuMinSo/raspberry-pi-controller/tree/main/migrations) — `001_init.sql` then `002_mac_pk.sql`.
