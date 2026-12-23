# 🚀 Installation

*One `docker compose up`, and the fleet-herding begins.*

> [!TIP]
> **In a hurry?** `git clone`, then `python3 scripts/setup.py`. The wizard
> generates every secret, asks a few questions, starts the stack and
> creates the first admin. Five minutes, start to finish.

debcontrol runs as a Docker Compose stack: the web app, a Celery
**worker**, a Celery **beat** scheduler and Redis 8.12.2 always; the
database (bundled PostgreSQL 18.7, bundled TimescaleDB 2.32.3 or your own
PostgreSQL) and an optional Caddy reverse proxy are chosen with
[Compose profiles](#-what-runs-compose-profiles). There is no supported
way to run it outside Docker.

## ✅ Prerequisites

- Docker with Compose v2 (`docker compose`).
- A domain name — only for the bundled Caddy's automatic HTTPS.
- Python 3 on the host — only for the setup wizard (stdlib only).

## 🚀 Option A — setup wizard (recommended)

```bash
git clone https://github.com/sparkycz1/debcontrol.git
cd debcontrol
python3 scripts/setup.py
```

The wizard creates `.env` with fresh random secrets, asks for the time
zone, UI language, the database (bundled PostgreSQL, bundled
TimescaleDB, or your own — host, port, name and user; the password is
generated into `.env` and the wizard waits while you create the user
with it), bundled
Caddy (domain + Let's Encrypt email), whether
the app port is local-only, the check intervals, the admin password
(typed twice, masked, never printed) and the host port. It then runs `docker compose down
-v` (fresh secrets don't match an old database volume), starts the stack,
waits until it's healthy and creates `admin` with the password you typed.

Re-running on an existing `.env`: *overwrite* regenerates everything (and
wipes the volumes); *no* only adds missing variables and starts the stack.
If startup fails, the wizard reads `docker compose logs migrate` and
explains the likely cause.

## 🔧 Option B — manual setup

```bash
cp .env.example .env
python3 scripts/generate_secrets.py
```

Put the printed `SECRET_KEY`, `ENCRYPTION_KEY`, `POSTGRES_PASSWORD`,
`REDIS_PASSWORD` and `INFORM_TOKEN` into `.env`, set `TZ`, choose what runs
with `COMPOSE_PROFILES` ([below](#-what-runs-compose-profiles); the
example's `postgres` = bundled PostgreSQL, no Caddy) and, for Caddy,
`DOMAIN`/`ACME_EMAIL`, then follow *Run* and *Create the first
administrator* below. The app refuses to start
while a secret still looks like a placeholder.

### 🗂️ Environment variables

| Variable | Purpose |
|---|---|
| `APP_ENV` | `development` or `production` (HSTS, secure cookies). |
| `SECRET_KEY` | Signs short-lived tickets (pending 2FA, WebAuthn, OIDC flow). |
| `ENCRYPTION_KEY` | AES-256-GCM key for every stored secret. **Losing it makes them unreadable.** |
| `COMPOSE_PROFILES` | What runs besides the app and Redis: `postgres` or `timescaledb` (the bundled database; neither = your own) and `caddy`, comma-separated. See [below](#-what-runs-compose-profiles). |
| `POSTGRES_USER` / `_PASSWORD` / `_DB` / `_HOST` / `_PORT` | Database credentials and location (default host `db:5432`, the bundled database). `DATABASE_URL` overrides everything. |
| `POSTGRES_SHARED_BUFFERS`, `_EFFECTIVE_CACHE_SIZE`, `_WORK_MEM`, `_MAINTENANCE_WORK_MEM`, `_AUTOVACUUM_*`, `_MAX_CONNECTIONS` | Tuning of the bundled PostgreSQL or TimescaleDB — see [Host Requirements](Host-Requirements#database-tuning). |
| `TIMESCALEDB_MAX_BACKGROUND_WORKERS`, `TIMESCALEDB_MAX_WORKER_PROCESSES` | Bundled TimescaleDB only (4 / 16) — see [Host Requirements](Host-Requirements#database-tuning). |
| `DEBCONTROL_DB_IMPORT_FORCE` | `1` for one start: move the data although the old database was not shut down cleanly ([switching](#switching-between-postgresql-and-timescaledb)). |
| `REDIS_PASSWORD` / `_HOST` / `_PORT` / `_DB` | Redis (default `redis:6379/0`). `REDIS_URL` overrides everything. |
| `DB_POOL_SIZE`, `DB_MAX_OVERFLOW`, `CELERY_WORKER_CONCURRENCY` | Capacity — see [Host Requirements](Host-Requirements). |
| `CELERY_WORKER_MIN_CONCURRENCY`, `CELERY_WORKER_MAX_TASKS_PER_CHILD`, `CELERY_WORKER_MAX_MEMORY_PER_CHILD_MB` | Worker memory (2 / 200 / 400) — see [Host Requirements](Host-Requirements#worker-memory). |
| `INFORM_TOKEN` | Shared bearer token for `POST /api/inform` (self-registration). |
| `TZ` | Container clocks, the time zone the UI shows and the default for new scheduled tasks. Data is stored in UTC. |
| `DEFAULT_LANGUAGE` | UI language for accounts that haven't chosen one (`en`, `cs`, …). |
| `APP_PORT` / `APP_BIND_ADDRESS` | Published port (8080) and interface (`0.0.0.0`; `127.0.0.1` = local only). |
| `TRUSTED_PROXY_IPS` | Proxies whose `X-Forwarded-Proto` is trusted (needed for passkeys and OIDC behind TLS). Default `*`. |
| `TRUST_FORWARDED_FOR` | Also trust `X-Forwarded-For` so the audit log and rate limiter see the real client. Default `true`; turn off (or narrow `TRUSTED_PROXY_IPS`) if the app port is reachable without the proxy. With named proxies the address is read from the right end of the header, skipping those proxies, so a client can't prepend an invented one — list **every** proxy in the chain (a CDN too), or the CDN's address is taken for the client; with `*` the leftmost address is taken, so name your proxy if it appends to the header instead of replacing it. Trusting everyone (`*`) while the port is reachable from the network is reported on Health → Problems with the value to set. |
| `LOG_FILE_ALLOWED_PATHS` | Directories the Logs tab may read files from (default `/var/log,/var/lib/docker/containers`). |
| `CUSTOM_LOGO` / `CUSTOM_FAVICON` | Custom branding (below). |
| `BACKUP_DIR` / `BACKUP_RETENTION_DAYS` | `scripts/backup.sh` target and retention (14 days). |
| `LOG_LEVEL`, `SSH_DATA_DIR` | Logging level; data directory inside the container. |
| `DEBCONTROL_READ_ONLY` / `DEBCONTROL_PIDS_LIMIT` | The app containers' read-only root filesystem (`true`) and process limit (`1024`) — see [Architecture](Architecture#container-hardening). Turn read-only off only if something of your own writes into a container. |
| `DOMAIN` / `ACME_EMAIL` | Bundled Caddy only. |
| `UVICORN_HTTP` / `UVICORN_HTTP2` | `zttp` / `true` turn on experimental HTTP/2 between your proxy and the app — see [HTTP/2](#http2-experimental). Unset (default): HTTP/1.1 only. |

Check intervals, timeouts, retention, sign-in policy, LDAP/OIDC, SMTP and
the rest are set in the app under **Settings** and apply without a
restart.

### HTTP/2 (experimental)

Off by default (0.162.0+). With these two lines in `.env` and
`docker compose up -d`, uvicorn serves port 8080 with its own `zttp`
protocol, which speaks HTTP/1.1 **and** HTTP/2 on the same port, picked
per connection:

```bash
UVICORN_HTTP=zttp
UVICORN_HTTP2=true
```

- **Experimental**: `zttp` is a young project (0.0.x, marked alpha, pinned
  to one exact version in `pyproject.toml`) and uvicorn itself calls its
  HTTP/2 support experimental. It is the one deliberate exception to
  "stable releases only" here. If anything misbehaves, remove the two
  lines and `docker compose up -d` again.
- **Who uses it**: the app has no TLS of its own, so it offers HTTP/2 only
  as cleartext "prior knowledge" (h2c). Browsers never speak that; your
  browser keeps getting HTTP/2 or HTTP/3 from the reverse proxy as before.
  What changes is the hop between a proxy that can do h2c and the app —
  for Traefik see [Reverse proxy: Traefik](Reverse-Proxy-Traefik#http2-to-debcontrol-experimental).
  The bundled Caddy keeps using HTTP/1.1.
- **WebSockets** (terminal, live updates, log follow, AI chat) stay on
  HTTP/1.1 upgrades, which still work on the same port; HTTP/2 has no
  WebSockets in uvicorn (RFC 8441 is not supported).
- Check: `curl -s -o /dev/null -w '%{http_version}\n' --http2-prior-knowledge http://127.0.0.1:8080/healthz`
  prints `2`; the container log shows `"GET … HTTP/2"`.

## 🧩 What runs: Compose profiles

`web`, `worker`, `beat`, `migrate` and Redis always run. Everything else is
a [Compose profile](https://docs.docker.com/compose/how-tos/profiles/),
switched on by `COMPOSE_PROFILES` in `.env` (read by `docker compose`
itself, so no `--profile` or `-f` flags are ever needed):

| Profile | Service | What it is |
|---|---|---|
| `postgres` | `db` | the bundled PostgreSQL 18.7 (`pg_data` volume) |
| `timescaledb` | `timescaledb` | the bundled TimescaleDB 2.32.3 on PostgreSQL 18 (`ts_data` volume) — never together with `postgres` |
| `caddy` | `caddy` | the bundled Caddy reverse proxy with automatic HTTPS ([Reverse Proxy - Caddy](Reverse-Proxy-Caddy)) |

| `COMPOSE_PROFILES=` | Result |
|---|---|
| `postgres` | bundled PostgreSQL, no proxy (the default) |
| `postgres,caddy` | bundled PostgreSQL behind the bundled Caddy |
| `timescaledb` / `timescaledb,caddy` | bundled TimescaleDB, without / with Caddy |
| *(empty)* / `caddy` | your own PostgreSQL, without / with Caddy |

Both bundled databases answer to the host name `db` inside the stack, so
the app's settings don't change when you switch. Both are tuned for about
100 machines out of the box; [Host Requirements](Host-Requirements#database-tuning)
has the table of what to raise for 500, 1 000 or 5 000.

**PostgreSQL or TimescaleDB?** PostgreSQL is the default and is fine for
most fleets. TimescaleDB is PostgreSQL plus an extension for time-series
data; pick it for a fleet of several hundred machines or more, or long
monitoring retention. It is a drop-in: same version of PostgreSQL, same
backups, and you can switch either way at any time. On TimescaleDB the
monitoring, availability and endpoint check history is stored in one-day
chunks that are compressed after 7 days (typically to a fifth or less),
old days are dropped whole instead of row by row, and the status page
reads daily summaries instead of counting every sample
([Architecture](Architecture#timescaledb)). Charts, settings and the API
work the same on both.

### Your own PostgreSQL

Leave `postgres` and `timescaledb` out of `COMPOSE_PROFILES` and point the
app at an existing PostgreSQL (16 or newer) in `.env`:

```ini
COMPOSE_PROFILES=            # or: caddy
POSTGRES_HOST=pg.example.lan
POSTGRES_PORT=5432
POSTGRES_DB=debcontrol
POSTGRES_USER=debcontrol
POSTGRES_PASSWORD=…
# or one URL instead of the five above:
# DATABASE_URL=postgresql+asyncpg://debcontrol:…@pg.example.lan:5432/debcontrol
```

Create the user and an empty database owned by it first
(`CREATE ROLE debcontrol LOGIN PASSWORD '…'; CREATE DATABASE debcontrol
OWNER debcontrol;`); `migrate` creates the tables. The database must be
reachable from the containers (not `localhost` — that is the container
itself; use the host's LAN address, or `host.docker.internal` with an
`extra_hosts` override). The `POSTGRES_*` tuning variables don't apply —
tune your server yourself ([Host Requirements](Host-Requirements#database-tuning)
has the numbers). `scripts/backup.sh` skips the database dump for an own
database: back it up with your usual tools.

If your server has TimescaleDB (in `shared_preload_libraries`), run
`CREATE EXTENSION timescaledb;` in the database once (as a superuser) and
start the stack again: debcontrol notices the extension and sets up its
history tables the same way as on the bundled TimescaleDB.

### Switching between PostgreSQL and TimescaleDB

The data moves by itself. Easiest:

```bash
./scripts/switch_db.sh timescaledb        # or: ./scripts/switch_db.sh postgres
```

It stops `web`/`worker`/`beat`, makes sure the old database is at the
current migration, changes `COMPOSE_PROFILES` (keeping `caddy`), stops the
old database, removes its stopped container (0.138.0+; its volume stays,
and switching back creates the container again) and starts the stack.
`upgrade.sh` does the same for a database whose profile was switched off
by hand, so it no longer shows as a stopped service of the debcontrol
stack. By hand works too: stop the stack,
change `postgres` ↔ `timescaledb` in `COMPOSE_PROFILES`, `docker compose
up -d` (and `docker compose stop db` / `stop timescaledb` if the old one is
still running — Compose leaves a service of a switched-off profile
running).

How the automatic move works: when the stack starts, `migrate` creates the
schema in the new database, then the one-off service `import-from-postgres`
(or `import-from-timescaledb`) starts the old database from its volume
inside its own container (local socket only, never on the network),
copies every table and sequence over and marks the old volume as moved.
`web`, `worker` and `beat` wait for it. It only ever copies into a new
database nobody has used yet (no accounts) or one that was moved away from
earlier; when both hold data of their own, it leaves both alone and says
so. Follow it with `docker compose logs import-from-postgres`. It refuses,
and the stack doesn't start, when

- both databases are running (stop the one you are leaving),
- the old database was not shut down cleanly (its `postmaster.pid` is
  still there: stop it properly, or set `DEBCONTROL_DB_IMPORT_FORCE=1` in
  `.env` for one start if you are sure it is not running),
- the two are at different migrations (start the old profile once so it
  is upgraded — `switch_db.sh` does this for you).

The old volume (`debcontrol_pg_data` or `debcontrol_ts_data`) is kept,
untouched, as a backup. Once you are happy, remove it:
`docker volume rm debcontrol_pg_data`. Switching back later moves the
newer data back the same way.

## ▶️ Run

```bash
docker compose up -d --build
```

`migrate` applies database migrations before `web`, `worker` and `beat`
start. Without Caddy the app listens on plain HTTP at `APP_PORT` on every
interface — set `APP_BIND_ADDRESS=127.0.0.1` or firewall it, and put your
own proxy in front: [nginx](Reverse-Proxy-Nginx),
[Traefik](Reverse-Proxy-Traefik), [Caddy](Reverse-Proxy-Caddy). For
the bundled Caddy, point DNS at the host and open 80/tcp, 443/tcp and
443/udp.

> [!IMPORTANT]
> Run exactly **one** `beat`; `worker` can be scaled.

> [!WARNING]
> **Passkeys and terminal clipboard need HTTPS** (or `http://localhost`);
> a plain LAN IP won't do. On a LAN, Caddy can self-sign — in
> `./Caddyfile`:
> ```
> :443 {
>     tls internal
>     reverse_proxy web:8080
> }
> ```
> then open `https://<LAN-IP>` (accept the warning, or install Caddy's CA
> with `docker compose exec caddy caddy trust`).
> Behind any TLS proxy the app must also *know* the request was HTTPS —
> `TRUSTED_PROXY_IPS` does that (on by default).

## 👤 Create the first administrator

> [!NOTE]
> Only needed with Option B. The setup wizard already did this.


```bash
docker compose exec web python scripts/create_admin.py --username admin
```

Creates an "Administrator" role with every permission and asks for a
password (12+ characters); a password change is forced at first login.
Locked out later?

```bash
docker compose exec web python scripts/reset_account.py --username admin --disable-totp
```

## 🔎 Verify

```bash
docker compose ps
docker compose logs -f web
```

`/healthz` returns `{"status": "ok"}`; `/login` is the only page reachable
without a session.

## 🎨 Custom branding

Set `CUSTOM_LOGO` / `CUSTOM_FAVICON` to a URL or a path inside the
container, e.g. mount `./branding` in a compose override file:

```yaml
services:
  web:
    volumes:
      - ./branding:/app/branding:ro
```

```bash
CUSTOM_LOGO=/app/branding/logo.svg
CUSTOM_FAVICON=/app/branding/favicon.png
```

Then `docker compose up -d`. Any browser-renderable format; files aren't
resized.

## Updating

```bash
./scripts/upgrade.sh
```

Refuses on uncommitted changes, fast-forwards the checkout, adds new
`.env.example` variables to `.env` (never changes existing ones), rebuilds
and restarts what `COMPOSE_PROFILES` selects (and stops a bundled database
that is no longer selected); `migrate` runs on every
start. It says which pinned service images the release moves, pulls
them, and afterwards **cleans up everything debcontrol no longer uses**
(`scripts/upgrade_cleanup.sh`; `--no-cleanup` skips it):

- service images the stack used and no longer does. Which ones those are
  is remembered in `data/upgrade-images` (ignored by git), so an image an
  earlier upgrade left behind goes with the next one; one still in use is
  kept and tried again;
- previous debcontrol builds, tagged or not;
- finished one-off containers of the project (`docker compose run`);
- build cache older than a day.

Never a volume, a running container, an image any container uses, or an
image debcontrol did not use itself - there is no `docker system prune`.
Safe to re-run. By hand: `git pull && docker compose up -d --build`, then
`docker image prune`.

> [!IMPORTANT]
> **Updating to 0.128.0 or later by hand** (`git pull`, not `upgrade.sh`,
> the setup wizard or Settings → Update, which do this for you): add
> `COMPOSE_PROFILES=postgres` to `.env` first — `postgres,caddy` if you ran
> the bundled Caddy (`-f docker-compose.caddy.yml`), nothing if you use
> your own database. Without it `migrate` stops with "No database: the
> host 'db' does not exist". Your data is untouched either way.
> `docker-compose.caddy.yml` still works for old commands but is no longer
> needed.

Images are pinned to exact versions (`postgres:18.7`,
`timescale/timescaledb:2.32.3-pg18`, `redis:8.12.2`, `caddy:2.11.9`), so
an update never bumps them silently.

`./scripts/stop.sh` / `./scripts/start.sh` stop and start the stack
without rebuilding (stop takes every profile's services down).

### From the web UI

**Settings → Update** checks for a new release and installs it with one
click (also `GET /api/v1/settings/update`, `POST
/api/v1/settings/update/check` and `.../upgrade`). The app can't update
the stack it runs in — it has no Docker socket and no access to the
checkout — so a small systemd watcher on the host does it. Install it
once, as root, in the checkout:

```bash
sudo ./scripts/install_update_watcher.sh            # --uninstall removes it
```

- The page drops an empty `check` or `upgrade` file into
  `self-update/request/` (the only directory the `web` container may
  write). `debcontrol-update.path` notices it and runs
  [`scripts/self_update.py`](https://github.com/sparkycz1/debcontrol/blob/main/scripts/self_update.py)
  as the checkout's owner, which `git fetch`es (a check) or runs
  `./scripts/upgrade.sh` (an upgrade). Only the file's *name* matters;
  nothing in it reaches a command, and an upgrade only ever installs the
  checkout's own branch from `origin`.
- Results and the upgrade's output go to `self-update/status/`, mounted
  read-only into the container, so the page can follow along — debcontrol
  restarts in the middle and the page picks up once it's back.
- `debcontrol-update-check.timer` also checks once a day, so the page
  says an update is waiting without anyone pressing a button.
- The checkout's owner must be able to run `docker` (root or the `docker`
  group), same as running `upgrade.sh` by hand. Checking and updating
  take `settings.manage`; both are in the audit log
  (`settings.app_update.check`, `settings.app_update.upgrade`).
- Without the watcher the tab just shows the two commands above.
  `self-update/` is ignored by git. Rootless Docker isn't supported by
  the installer (the container's uid differs on the host).
- Logs: `journalctl -u debcontrol-update.service`.

## Backups

```bash
./scripts/backup.sh
```

Creates a timestamped directory under `./backups/` with `db.sql.gz` (a
live `pg_dump` of the bundled PostgreSQL or TimescaleDB; `db-kind` says
which; skipped with your own database), `ssh_data.tar.gz` (the app's SSH identity — without it
the restored app can't log in anywhere) and `env.backup` (including
`ENCRYPTION_KEY` — without it stored passwords are unrecoverable). Older
backups are pruned after `BACKUP_RETENTION_DAYS`. **Backups contain
secrets** — copy them somewhere access-controlled, ideally off-host.

Nightly with cron (as a user with Docker access):

```cron
15 3 * * * cd /path/to/debcontrol && ./scripts/backup.sh >> /var/log/debcontrol-backup.log 2>&1
```

**Restore** (destructive; the current `.env` is kept as
`.env.pre-restore`; `--yes` skips the prompt):

```bash
./scripts/restore.sh backups/20260909T031500Z
```

Restore onto the version the backup came from, then upgrade. A
TimescaleDB backup restores into TimescaleDB only (switch the profile
first); a PostgreSQL backup restores into either. The restored `.env`
keeps the current `COMPOSE_PROFILES`.

### From the web UI or the REST API

**Backup & restore → Whole application** (an account that holds every
permission) downloads one file (`debcontrol-backup-<time>.dcbak`) with
everything the database holds — machines and their credentials, groups,
accounts and roles, scheduled tasks, notification rules, settings, the SSH
identity key, the audit log and all history. It is encrypted with a
passphrase you choose (min. 12 characters; scrypt + AES-256-GCM in
authenticated chunks — a wrong passphrase or a damaged/truncated file is
refused). It also carries `ENCRYPTION_KEY`, so it restores onto a fresh
instance with *another* key too: every stored secret is re-encrypted under
the target's key. `.env` is not included (the target keeps its own); for
that, use `scripts/backup.sh` above.

For scheduled off-site copies:

```bash
curl -fsS -X POST https://debcontrol.example.com/api/v1/backup   -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json"   -d '{"passphrase": "…"}' -o "debcontrol-$(date +%F).dcbak"
```

**Automatic backups** (same page, same account): switch them on, choose
"every N hours" (1–744), how many to keep (1–365) and a passphrase. The
worker then writes the same `.dcbak` file to `backups/` on the data volume
(`SSH_DATA_DIR`, the `ssh_data` volume) and removes all but the newest N.

- The passphrase is stored encrypted in the database so backups can run
  unattended. It is never shown again; a restore asks for it.
- The page lists the stored files with download and delete, shows when the
  last run was and why it failed, and has **Back up now**.
- A failed run is recorded on the page, in the audit log
  (`backup.auto.run`) and sent to notification rules for the event
  "Automatic backup of debcontrol failed" (`app.backup_failed`).
- The files sit next to the application. They cover a bad change or a
  damaged database, not the loss of the host — copy them elsewhere:

```bash
# newest stored backup, through the REST API
NAME=$(curl -fsS -H "Authorization: Bearer $TOKEN" https://debcontrol.example.com/api/v1/backup/auto | jq -r '.backups[0].name')
curl -fsS -H "Authorization: Bearer $TOKEN" -o "$NAME" "https://debcontrol.example.com/api/v1/backup/auto/files/$NAME"
```

REST API: `GET`/`PUT /api/v1/backup/auto` (schedule; the passphrase is
write-only), `POST /api/v1/backup/auto/run`,
`GET`/`DELETE /api/v1/backup/auto/files/{name}`.

**Restore** (web only): upload the file, enter its passphrase and type
`RESTORE`. Every table is emptied and refilled in one transaction —
nothing changes if anything fails — then everyone is signed out and signs
in with an account from the backup. The backup must come from the same
version (database revision); restore onto that version, then upgrade.
Behind a reverse proxy, raise its upload limit first (nginx:
`client_max_body_size`). Both actions are audit-logged.

## 🩺 Troubleshooting

### The app won't start

- `docker compose logs migrate` first: a failed migration stops `web`,
  `worker` and `beat` from starting. The setup wizard reads it for you.
- The app refuses to start while a secret in `.env` still has its
  example value. Run `python3 scripts/generate_secrets.py` and paste the
  values.
- Locked out of the admin account:
  `docker compose exec web python scripts/reset_account.py --username admin --disable-totp`.

### "Read-only file system" in a container's log

Since 0.154.0 the app containers' own files are read-only. If something
you added (a mounted script, a plugin) writes into a container, set
`DEBCONTROL_READ_ONLY=false` in `.env`, run `docker compose up -d`, and
please report what it was.

### "No database" or "Two databases" from `migrate`

- *No database: the host 'db' does not exist* — `COMPOSE_PROFILES` in
  `.env` has neither `postgres` nor `timescaledb`, and no own database is
  configured. Usually an update by hand past 0.128.0: see the note under
  [Updating](#updating).
- *Two databases answer to 'db'* — both bundled databases run. Keep one
  profile, `docker compose stop db` (or `stop timescaledb`) and start
  again.
- `import-from-…` failed: `docker compose logs import-from-postgres` (or
  `-timescaledb`) says why; see
  [switching](#switching-between-postgresql-and-timescaledb).

### Passkeys or the terminal clipboard don't work

Both need HTTPS (or `http://localhost`). Put TLS in front (see the warning
under *Run* above) and make sure `TRUSTED_PROXY_IPS` covers your proxy.

### `db` won't start: "pg_ctlcluster" or "unused mount"

Only on a checkout older than the corrected `db` volume mount
(`/var/lib/postgresql`). With nothing to keep: `docker compose down -v`,
`git pull`, `docker compose up -d --build`. With data to keep, move it
into the new layout from a throwaway container (`mkdir -p 18 && mv data
18/docker` inside the volume) and start again.

### Secrets stored by a version before 0.45.0

Values encrypted by versions before 0.45.0 (AES-128/Fernet) are still read
forever; to convert them in one optional pass:

```bash
docker compose exec web python scripts/reencrypt_secrets.py --dry-run
docker compose exec web python scripts/reencrypt_secrets.py
```

Same `ENCRYPTION_KEY`, idempotent — a format upgrade, not a key rotation.
See [FIPS alignment](Access-and-Trust#fips-alignment).
