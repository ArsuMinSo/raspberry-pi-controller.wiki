# Database Schema

Defined in `migrations/001_init.sql`, applied automatically on first backend start (or run `scripts/setup_db.sh`).

## `raspberries`

| Column | Type | Notes |
|--------|------|-------|
| id | SERIAL PK | |
| mac | VARCHAR(17) | NOT unique — Pi models share prefixes / re-imaged devices |
| serial | VARCHAR(255) | /proc/cpuinfo serial |
| hostname | VARCHAR(255) | |
| position | VARCHAR(6) UNIQUE | `XX-YYY` room-unit slot, primary identifier |
| pi_version | SMALLINT | 2/3/4/5 |
| current_ip | INET | |
| status | VARCHAR(20) | `reachable` / `unreachable`, default `unreachable` |
| last_seen | TIMESTAMP | |
| tags | TEXT[] | default `{}` |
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

## Raw DDL

```sql
-- raspberries
CREATE TABLE IF NOT EXISTS raspberries (
    id          SERIAL PRIMARY KEY,
    mac         VARCHAR(17)  NOT NULL,
    serial      VARCHAR(255),
    hostname    VARCHAR(255),
    position    VARCHAR(6)   NOT NULL UNIQUE,
    pi_version  SMALLINT,
    current_ip  INET,
    status      VARCHAR(20)  NOT NULL DEFAULT 'unreachable'
                    CHECK (status IN ('reachable', 'unreachable')),
    last_seen   TIMESTAMP,
    tags        TEXT[]       NOT NULL DEFAULT '{}',
    created_at  TIMESTAMP    NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMP    NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_raspberries_status   ON raspberries (status);
CREATE INDEX IF NOT EXISTS idx_raspberries_tags     ON raspberries USING GIN (tags);
CREATE INDEX IF NOT EXISTS idx_raspberries_position ON raspberries (position);

-- actions_log
CREATE TABLE IF NOT EXISTS actions_log (
    id            SERIAL PRIMARY KEY,
    timestamp     TIMESTAMP    NOT NULL DEFAULT NOW(),
    "user"        VARCHAR(255) NOT NULL DEFAULT 'admin',
    pis_selected  TEXT[]       NOT NULL,
    action        VARCHAR(50)  NOT NULL
                      CHECK (action IN ('kill','restart','execute','health','status','discovery')),
    command       TEXT,
    exit_code     INT,
    stdout        TEXT,
    stderr        TEXT,
    status        VARCHAR(20)  NOT NULL
                      CHECK (status IN ('success','fail','partial_fail','running','queued')),
    retry_count   SMALLINT     NOT NULL DEFAULT 0,
    duration_ms   INT
);

CREATE INDEX IF NOT EXISTS idx_actions_log_timestamp ON actions_log (timestamp DESC);
CREATE INDEX IF NOT EXISTS idx_actions_log_user      ON actions_log ("user");
CREATE INDEX IF NOT EXISTS idx_actions_log_status    ON actions_log (status);

CREATE OR REPLACE RULE no_delete_actions_log AS
    ON DELETE TO actions_log DO INSTEAD NOTHING;
```
