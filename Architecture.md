# 🏗️ Architecture

*The stack, project layout and cross-cutting security. Start at
[Home](Home) for the feature map.*

> [!NOTE]
> This page is for people who run, audit or change debcontrol. To *use*
> it, the feature pages linked from [Home](Home) are enough.

## 🗺️ Where to find things

| Page | Covers |
|---|---|
| [🔐 Authentication & RBAC](Authentication-RBAC) | Logins, sessions, roles, scoping, 2FA, API tokens, UI language, the REST API |
| [🖥️ Machine Management](Machine-Management) | The machine list and the map to: [Access and Trust](Access-and-Trust), [Updates](Updates), [Inventory](Inventory), [Monitoring](Monitoring), [Docker](Docker), [Proxmox](Proxmox), [Checks and Status Page](Checks-and-Status-Page), [Terminal, Logs and Runbooks](Terminal-Logs-and-Runbooks), [Scheduling and Power](Scheduling-and-Power) |
| [🔌 REST API](REST-API) | Conventions, examples and the list of endpoints |
| [📝 Audit Log](Audit-Log) | What's recorded, hash chain, retention, export, syslog |
| [🔔 Notifications](Notifications) | Events, conditions, recipients, templates, delivery, maintenance windows |
| [🧠 AI Assistant](AI-Assistant) | The assistant, its permission model, the fleet summary |
| [🔑 SSH Host Key Verification](SSH-Host-Key-Verification) | Why there's no trust-on-first-use |

## 🧱 Stack

| Layer | Choice | Notes |
|---|---|---|
| Language | Python 3.15.3 | |
| Web | FastAPI + Jinja2 + [htmx](https://htmx.org) 4 | server-rendered, no SPA, everything vendored |
| Database | PostgreSQL 18.7, or TimescaleDB 2.32.3 on it, or your own PostgreSQL | asyncpg + SQLAlchemy 2.1 async, Alembic; picked with Compose profiles ([Installation](Installation#-what-runs-compose-profiles)) |
| Broker / cache | Redis 8.12.2 | Celery broker **and** result backend, login rate limiter, Dashboard cache |
| Background work | [Celery](https://docs.celeryq.dev/) + Beat | see [below](#background-tasks-celery-and-celery-beat) |
| SSH | [AsyncSSH](https://asyncssh.readthedocs.io/) | strict host-key pinning |
| Auth | argon2-cffi, ldap3, Authlib, pyotp + qrcode, py_webauthn | |
| Outbound HTTP | [httpx2](https://github.com/pydantic/httpx2) | notifications, endpoint checks, GeoIP, OIDC (via Authlib), and every AI SDK; TLS verified against the system trust store. Plain httpx is no longer used |
| Cron | croniter 8 | |
| Proxy (optional) | [Caddy](https://caddyproxy.com/) 2.11.9 | automatic HTTPS, Compose profile `caddy` |
| Packaging | [uv](https://docs.astral.sh/uv/) | `uv.lock` committed |
| Deployment | Docker multi-stage build + Compose | |

```mermaid
flowchart LR
    Browser["Browser<br/>htmx"]
    Web["web<br/>FastAPI"]
    DB[("PostgreSQL")]
    Redis[("Redis")]
    Worker["worker<br/>Celery"]
    Beat["beat"]
    Machines[["Managed machines<br/>SSH"]]

    Browser <-->|HTTP / WebSocket| Web
    Web <--> DB
    Web -->|enqueue| Redis
    Redis --> Worker
    Beat -->|periodic jobs| Redis
    Worker <--> DB
    Worker -->|AsyncSSH| Machines
```

Managed machines are reached from `worker` tasks; `web` connects directly
only for the two streaming features, the terminal and live log follow.

### Dependency version notes

- `pyproject.toml` has lower bounds; exact versions come from `uv.lock`.
- **redis-py** has no upper pin — `kombu[redis]` sets the real ceiling
  (`<9` since kombu 5.7). The floor is 8.0.1: 8.x has its own type hints,
  and 8.0.1 fixed `PubSub.listen()` against the new 5 s default socket
  timeout. The client version is independent of the Redis *server* version.
- **Celery 5.7** pins `python-dateutil==2.9.0.post0`, so the lock stays on
  that release although dateutil 4 exists.
- **google-genai 3** builds on httpx2 and defaults to the Gemini `v1` API,
  which lacks the `*-latest` model aliases; `GeminiClient` pins `v1beta`
  so a model picked before the upgrade keeps working.
- **croniter 7** (0.137.1) fixed a few cron bugs that change what some
  valid expressions mean. The one that can touch a debcontrol schedule: a
  field that starts at its maximum followed by `/` (`59/15` in minutes,
  `23/6` in hours, `6/1` in day-of-week) now means just that one value,
  not the whole field — write `*/15`, `*/6` or `*` for "every". Day-of-month
  `0` and non-ASCII digits or spaces are now rejected. A stored expression
  that no longer has any future run disables its task (logged) instead of
  stopping the scheduler.
- **croniter 8** (0.153.4) fixed more cron bugs. Expressions that now fire
  at different times: a day-of-month `*/N` with a restricted day-of-week
  (or the other way round) is ORed like any other pair (`0 0 */5 * 1`
  fires every 5th day *and* every Monday); a stepped range that wraps
  keeps its step (`0 23-3/2 * * *` is 23:00, 01:00, 03:00); `31-L` is just
  the 31st; `W`/`#` with a restricted other day field needs both.
  Expressions that are now rejected: a weekday mixed with an nth/last entry
  for the same weekday (`5,5#3`) and a month or day-of-month range with a
  `0` bound (`6-0`). A stored task with such an expression is disabled by
  the scheduler (logged); turning it back on opens its edit form with the
  reason (the API's `POST /api/v1/scheduling/{id}/enable` answers 422)
  instead of failing. Saving an expression that can never fire
  (`0 0 31 2 *`) is refused up front.
- **AI SDKs are imported lazily** (`app/core/lazy_import.py`): the four
  SDKs cost ~110 MB per process and every worker child reaches
  `app/ai/providers.py`, so each is loaded on first use only.
- **Python 3.15**: every dependency ships a 3.15 wheel (PyYAML since
  6.0.4, with its libyaml speed-up) except **Atheris**, so the fuzz
  workflow alone still runs on Python 3.14.
- Stateful images (`postgres:18.7`, `timescale/timescaledb:2.32.3-pg18`, `redis:8.12.2`, `caddy:2.11.9`) and
  the Python base image are pinned to exact versions and bumped
  deliberately — see [Installation](Installation#updating).
- Vendored front-end libraries: htmx 4.0.2 (0.162.0+; npm still tags it
  `next`, but 4.0.2 is a stable release), xterm.js 6.0.0 (+ fit 0.11.0,
  webgl 0.19.0), Swagger UI 5.36.0.

### Front end: server-rendered + htmx

- Jinja2 pages, htmx for partial updates and polling; no build step, no
  CDN, one stylesheet. Colors come from `--color-*` variables, each a
  `light-dark(<light>, <dark>)` pair (0.156.0+): the theme only sets
  `color-scheme` — `dark` (default), `light`, or `light dark` for
  `data-theme="system"`, which follows the operating system. The theme is
  kept per account (`User.theme`, `app/services/ui_theme.py`; the `theme`
  cookie covers the login page and accounts that never chose).
- `style.css` (0.160.0+) is plain modern CSS, still without a build
  step. Two cascade layers, declared at its top: `base` (the colour
  tokens and element defaults: body, headings, paragraphs) and `components`
  (everything else, in order), so a component rule never has to
  out-specify an element default. Only the `@view-transition` switch sits
  outside them; vendored CSS (xterm.js, Swagger UI) stays unlayered and so
  wins over both. Rules of one component are nested under its class
  (`.tab-nav { & a { … } }`, same specificity as before). The content
  column (`main.container`) is a size container named `main`, and the
  layout of panels, grids and tables inside it follows
  `@container main (…)` queries, by the room the content really has
  rather than the window's width (the sidebar takes 15rem of a desktop
  window). Tables that turn into cards query their own wrapper, the
  container `cards`; `static/js/table-cards.js` gives each cell its
  column's name for that (1.0.0+: every table with four or more columns,
  see [Development](Development#-conventions)). `tests/test_css_structure.py`
  keeps every rule in a layer, every `@container` query named and the
  white text on buttons readable (4.5:1) in both themes.
- A script only one kind of page needs (AI chat, rule form, mail settings)
  is loaded by that page's `extra_scripts` block, not by `base.html`
  (1.0.0+, `tests/test_page_scripts.py`).
- The strict CSP forbids inline scripts and styles, so every script is a
  file under `static/js/`, htmx's own indicator stylesheet is off
  (`.htmx-indicator` is styled in `style.css`), and widths use classes
  instead of `style=`.
- **htmx 4** (0.162.0+) runs with the settings in `<meta name="htmx-config">`
  (`base.html`) that keep htmx 2's behaviour where this app relies on it:
  no history snapshots or back/forward interception (`history: false`),
  no client-side request time limit (`defaultTimeout: 0`; some actions
  wait on SSH for longer than htmx 4's 60 s), and an error answer
  (4xx/5xx) is not swapped into the panel (`noSwap`). Attribute
  inheritance is explicit in htmx 4; no template relies on it.
- htmx is locked down behind the CSP as well. Only one extension may
  register (`extensions`): `static/js/htmx-hardening.js`, which replaces
  the Function constructor htmx 4 compiles `hx-on:*`, `js:` values and
  `[…]` trigger filters with, so no expression from an attribute is ever
  evaluated (htmx 2's `allowEval: false`). A `<script>` in a swapped
  fragment, which htmx 4 would re-create, is refused by Trusted Types
  (below; htmx 2's `allowScriptTags: false`). Templates use none of those
  features; `tests/test_htmx_hardening.py` keeps it that way and also
  fails when debcontrol's own JavaScript hands an HTML string to the DOM
  (`innerHTML`, `insertAdjacentHTML`, `eval`, …) — the listed
  exceptions are `live-fleet.js` and `command-palette.js` parsing a
  same-origin page they fetched (moving nodes or copying text, never
  strings, into the page). The browser tests (`e2e/`) check that an
  `hx-on` handler does not run and a script in a fragment does not either.
- JavaScript that reacts to htmx uses htmx 4's events: `htmx:before:request`,
  `htmx:finally:request`, `htmx:before:swap` (fired on the element that
  asked, the elements to replace are `event.detail.tasks[].target`),
  `htmx:after:swap`, and `htmx:after:settle` (fired on each new target).
  Request details live in `event.detail.ctx`. The shared files
  `confirm.js` and `monitoring-chart.js` handle both htmx 2 and 4 event
  names, so honeypot-shelf can keep them word for word.
- **Trusted Types, enforced** (0.162.0+; report-only in 0.159.0–0.161.0):
  every page's `Content-Security-Policy` starts with
  `require-trusted-types-for 'script'; trusted-types default` (not the API
  docs page, whose Swagger UI renders through `innerHTML`; it keeps the
  rest of the policy). `static/js/trusted-types.js`, loaded first,
  creates the one allowed policy, `default`: it vouches only for
  `Document.parseHTMLUnsafe` and `DOMParser.parseFromString` (an inert
  parse: how htmx 4 reads every swap, and how live-fleet.js and the
  command palette read their pages). Every other HTML sink, every script
  text or URL and every `eval` gets nothing back, so the browser blocks it
  and reports it to `/csp-report`, where it shows on Health → Problems as
  `require-trusted-types-for` with the sink's name (never the HTML).
- Jinja doesn't check template files for changes on each render
  (`auto_reload` off): templates only change with a new image.
- Static URLs carry a content hash (`static_url()`, `?v=…`) and are cached
  as immutable; unversioned ones revalidate. `tests/test_static_assets_exist.py`
  checks every reference.
- Navigation (0.156.0+): a sidebar menu in sections — Overview, Fleet,
  Operations, Administration — with a slim top bar (search, theme, account).
  Links appear only with their permission; a section with none is left
  out. Machine and group pages share a tab row (`partials/_tabnav.html`);
  a tab you lack permission for isn't shown. Settings is one route with
  `?tab=`. A machine's Overview is two columns on a wide screen: what is
  going on (live, health, facts, packages) and what the machine is
  (details, connection, host key, hardware).
- Below 1000 px the sidebar slides in from the left (a CSS-only checkbox
  menu); phone widths (≤ 640 px) move the account and sign-out into it.
  Inside the page, a content column under 37rem (a 640 px phone) makes tab
  rows scroll, hides `.col-optional` table columns and turns the machine
  table into cards; monitoring charts sit two side by side from 46rem and
  a machine's Overview gets its second column from 62rem.
- "Are you sure?" is a native `<dialog>` (`static/js/confirm.js`, 0.156.0+),
  never `window.confirm`: `data-confirm` on a form or a submit button,
  `hx-confirm` on an htmx element. Cancel has the focus, Escape or a click
  outside says no, the confirm button names the action and is red for a
  `.button-danger`.
- Feedback (`static/js/ux.js`): a thin loading bar while a request the
  person started runs (not a panel's background refresh), and the button
  that sent it stays disabled until it ends — htmx requests until the
  answer (or an error), classic POST forms until the next page (or 15 s,
  for a download). A panel that refreshed itself flashes briefly
  (`.is-refreshed`, for panels whose `hx-swap` carries `settle:`); an
  explicit `hx-indicator` ("Running…") shows only while its request runs.
- Page to page: a short cross-document view transition
  (`@view-transition`, off with reduced motion; the sidebar and top bar
  stay put), and links are prefetched when the pointer rests on them —
  the `Speculation-Rules` header on signed-in pages points at
  `/speculation-rules.json` (prefetch only, never prerender; not sign-out,
  the API, downloads, exports or the terminal; `data-no-prefetch` opts a
  link out). Browsers without either simply load the page.
- The numbers in the menu (`app/services/nav_counts.py`, 0.164.0+) are two
  counting queries, run for a full page load only and kept in process for
  ten seconds per set of visible groups. What needs attention
  (`app/services/attention.py`) is computed from the stored health on each
  load, never stored.
- <a id="tasks"></a>**Tasks** (`/tasks`, `app/services/task_center.py`,
  0.165.0+, `machine.view`) reads the run tables of every kind (updates,
  Docker jobs, tune-ups, configuration backups, audits, runbooks, scheduled
  tasks) and stores nothing itself. Runbooks need `runbook.run` or
  `action.terminal`, scheduled tasks `scheduling.view`; machines follow the
  account's groups. The header icon asks again every 15 s only while
  something is active. A new kind of run is one more `_Source` there.
- <a id="access"></a>**Access and jobs** (0.167.0+): one SSH command per
  machine reads logins, accounts, keys, sudoers, timers and cron
  (`app/ssh/access.py`, parsers in `logins.py`, `accounts.py`,
  `timers.py`); `app/services/machine_access.py` stores it and says what is
  new. The sudo grants are full command lines without a wildcard, so the
  journal window is fixed and what is already known is dropped on the
  machine. Removing a key runs as the account that owns the file, never as
  root in a home directory somebody else controls
  ([Access and Scheduled Jobs](Access-and-Scheduled-Jobs)).
- <a id="log-search"></a>**Asking many machines while somebody waits**
  (0.168.0+): the log search and the network scan are one Celery task each
  that asks everybody at once with its own deadline, so 200 machines don't
  fill the worker's queue. The page loads first and fetches the answer as a
  fragment; one machine's failure is a line in the answer, never a failed
  search (`app/tasks/log_search.py`, `app/tasks/network_scan.py`).
- <a id="mcp"></a>**External AI** (`app/web/routes/mcp.py`, 0.168.0+) calls
  the same `execute_read_only_tool` as the assistant and offers only tools
  whose spec is not `mutating`. A new read-only tool in `app/ai/tools.py`
  appears there by itself, so mark one that changes something.
- Errors are announced to screen readers (`role="alert"`), confirmations
  politely (`role="status"`).
- Self-polling fragments swap `innerHTML` into a stable wrapper; the live
  WebSocket "doorbell" ([Monitoring → Live updates](Monitoring#live-updates-a-websocket-doorbell))
  triggers them early; fleet pages swap their `data-live-fleet` blocks,
  and job panels marked `data-live-doorbell` (update batches, runbook
  runs, tune-ups, audits, the AI chat) wait for it instead of polling
  every few seconds (0.155.0+). A background refresh (a poll or a
  doorbell) whose answer is the same as the last one swapped into that
  panel from the same URL is not swapped again (`static/js/ux.js`,
  0.158.1+): no highlight flash and no re-render under the pointer when
  nothing changed. One that is swapped keeps what the person changed in
  the panel: open or closed `<details>`, how far a table or log inside
  it is scrolled, and the focused field with its cursor
  (`static/js/keep-state.js`, also used by `live-fleet.js`; found again
  by id, a `data-keep` name, a `<details>`' summary text or position).
- Every page is checked for horizontal overflow at 390, 768 and 1280 px
  (0.135.0); a scroll box that holds a table is `position: relative`, so
  an absolutely placed visually-hidden label can't widen the page.

### Background tasks: Celery and Celery Beat

| Kind | Examples | Triggered by |
|---|---|---|
| Periodic sweeps | reachability, facts, packages, update checks, monitoring, conditions, endpoint checks | Beat (`timedelta`, from Settings) |
| Daily housekeeping | purges, fleet snapshot, image-update check | Beat (`crontab`) |
| One-off | connection test, refresh, update run, preview, power, onboarding | `task.delay(...)` from a route or another task |

Two Compose services: **`worker`** (scale freely) and **`beat`** (exactly
**one** replica — more would duplicate every schedule). A fan-out enqueues
one task per machine and never awaits them inline.

**Async bodies, sync wrappers.** Every job is `async def _do_thing(...)`
plus a one-line `@celery_app.task(name="...") def do_thing(...): return
asyncio.run(_do_thing(...))`. Tests call the coroutine. The periodic
read-only SSH collectors use `run_in_worker_loop(...)` instead, keeping one
event loop per worker process so `app.ssh.pool` can reuse SSH connections.
Task names are explicit and form a contract (queued messages and Beat
entries refer to them).

> [!WARNING]
> `celery.exceptions.TimeoutError` is **not** the builtin `TimeoutError`.
> Routes that wait for a result use `await task_answer(result, timeout=...)`
> (`app.tasks.wait`) and catch the Celery one. It waits in a thread pool of
> its own and gives the request's database connection back first, so a
> handful of slow machines can't leave other pages without a connection.

#### Fork safety: the DB engine is rebuilt in every worker child

Celery forks its workers after importing the app, so a child would
otherwise share the parent's asyncpg pool (sporadic `InterfaceError`s,
wrong results). `worker_process_init` builds a fresh engine and session
factory in each child, with `poolclass=NullPool` (each task has its own
event loop; a pooled connection from an earlier loop would fail). The
inherited engine is abandoned, never `dispose()`d. Consequently, **task
code always opens sessions as `db_session.AsyncSessionLocal()` through the
module**, never via `from app.db.session import AsyncSessionLocal`. This
never shows up in tests (single-process SQLite).

#### Worker memory: few children, shared pages, recycling

Each worker child is a full copy of the app, so the worker's memory is
mostly *number of children × size of one*. Four things keep both small
(since 0.137.0; a 6-machine install went from ~2.3 GB to a few hundred MB):

- **Autoscale.** The worker runs `--autoscale=CELERY_WORKER_CONCURRENCY,CELERY_WORKER_MIN_CONCURRENCY`
  (10, 2): it forks up to 10 children while jobs wait and stops idle ones
  again, so a quiet worker holds 2.
- **Shared pages.** Just before forking a child the parent runs
  `gc.collect(); gc.freeze()` (`worker_before_create_process`), so the
  collector never writes into the imported app and those pages stay
  shared copy-on-write between all children.
- **Lazy AI SDKs.** See *Dependency version notes* above: a child that
  never calls an AI provider never loads one.
- **Recycling.** A child is replaced after `CELERY_WORKER_MAX_TASKS_PER_CHILD`
  (200) jobs, or after a job leaves it above
  `CELERY_WORKER_MAX_MEMORY_PER_CHILD_MB` (400) — checked after the job,
  so nothing is cut short. The image also sets `MALLOC_ARENA_MAX=2`, so
  glibc doesn't keep a malloc arena per short-lived helper thread.

Sizing: see [Host Requirements](Host-Requirements#worker-memory).

#### Docker jobs: detached on the machine

A [Docker](Docker) job (update, rollback, stack deployment, scan,
clean-up, restic backup/check/prune/restore — `DockerJob`,
[`app/tasks/docker_jobs.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/tasks/docker_jobs.py))
can outlive the worker that started it — on purpose, because the
container being replaced may be one debcontrol's own host needs.

- **Detached** ([`app/ssh/detached_jobs.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/detached_jobs.py),
  the mechanism [updates](Updates) use): the worker starts the job's
  script with `setsid nohup` and reads its log every 3 s. Log, exit
  status, pid and boot id live under `~/.local/state/debcontrol/docker/`
  of the connecting account (mode 600) and are removed once the result is
  recorded. The script arrives on standard input and is kept in the job's
  own file, never on a command line, since it may carry a restic password
  or a Git token.
- **Resumed**: the following task refreshes `heartbeat_at` every 20 s;
  `reconcile_docker_jobs` (Beat, every minute, and 150 s after a worker
  starts) claims running jobs quiet for 2 minutes and reads the same
  files again — finished, still running, or gone because the machine
  rebooted (boot id changed). A job is claimed with conditional
  `UPDATE`s and its log file is created exclusively, so it never runs
  twice.
- **One at a time per machine**: a job moves from pending to running only
  under a row lock on its machine while nothing else runs there; when it
  ends, the machine's oldest pending job is queued. A pending job nobody
  started is nudged by the same sweep and given up after 24 hours.
- **The security model.** debcontrol's containers never mount the Docker
  socket: Docker is reached over SSH through the machine's own `docker`
  CLI and the same grant as monitoring. The scanners (Trivy, Grype),
  restic, git and curl run as throwaway containers *on the managed
  machine*, labelled `io.debcontrol.helper=1`; only the scanners and the
  container-recreate helper get the machine's Docker socket (the scanners
  read-only). Git tokens, `.env` files and restic credentials are
  `encrypt_secret`ed, never shown back, and reach git/restic through a
  mode-600 env file; a stack's webhook token is stored only as its
  SHA-256 and `/hooks/docker/<token>` can do nothing but deploy that
  stack from its configured source. Registry passwords reach
  `docker login` on SSH standard input only; shared variables reach only
  the stacks that pick them, through the `.env` debcontrol writes. On debcontrol's own host, updates,
  rollbacks, stack deployments, Compose actions other than *start* and
  restores that touch debcontrol's own Compose project are refused.
- **Fleet Docker tabs read stored copies, never SSH inline** (0.136.0+).
  Docker in the header mirrors a machine's Docker tab for every machine;
  its images / volumes / networks / Compose projects come from
  `Machine.docker_inventory`, a trimmed copy saved whenever a machine's
  Docker is read anyway (its own pages, the image-update sweep) or by
  *Refresh* (one Celery task per machine, never awaited inline). A fleet
  action is split by machine and run through the very function the
  machine's own button calls (`app/web/routes/docker_ops.py`), so the
  permission, refusal and audit trail can't drift between the two; the
  REST API (`api_v1_docker_fleet_lists.py`) calls the same functions.

### TimescaleDB

The same schema runs on PostgreSQL and TimescaleDB (that is what lets
[switching](Installation#switching-between-postgresql-and-timescaledb)
copy the data table by table). When the database has the `timescaledb`
extension,
[`app/db/timescale.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/db/timescale.py)
adds, idempotently, as the last step of the `migrate` service
(`python -m app.db.timescale` after `alembic upgrade head`; nothing on
PostgreSQL):

- **Hypertables** with one-day chunks for `machine_monitoring_samples`,
  `machine_reachability_samples` and `endpoint_check_results` (existing
  rows are moved into chunks the first time). Their primary keys are
  `(id, <time column>)` on both databases, since a hypertable needs the
  time column in every unique index.
- **Compression** (TimescaleDB's columnstore, segmented by machine or
  check, newest first) of chunks older than 7 days. The monitoring
  samples are [downsampled](Host-Requirements#-disk-growth) first: with downsampling at N ≥ 7
  days they compress at N + 1 days, so the nightly downsampling has gone
  over a chunk before it is compressed, and on TimescaleDB downsampling
  only looks at the days since. Changing the downsampling age (Settings
  or the API) moves the compression age with it.
- **Daily continuous aggregates** `reachability_daily` and
  `endpoint_check_daily` (up and total probes per machine or check per
  UTC day), refreshed hourly for the last three days and computed live
  for anything newer. The [status page](Checks-and-Status-Page)'s uptime and day bars
  read them instead of counting every sample.
- **Retention stays the app's own** (Settings, per machine, audited): the
  nightly purge first drops whole chunks older than the longest
  retention any machine has (skipped while some machine keeps its
  history forever), the same for the daily aggregates, then deletes
  what a shorter per-machine retention still covers. On TimescaleDB
  that delete goes by time (and machine), one day of history per
  transaction, oldest first, with
  `timescaledb.max_tuples_decompressed_per_dml_transaction` lifted for
  that transaction only (0.158.1+): a delete by row id had to decompress
  whole compressed chunks and stopped at TimescaleDB's limit ("tuple
  decompression limit exceeded"). On PostgreSQL it deletes in batches by
  id. No TimescaleDB retention job is used.

A whole-application restore refreshes the aggregates afterwards;
`scripts/restore.sh` uses `timescaledb_pre_restore()` /
`timescaledb_post_restore()`; the move from PostgreSQL refreshes the
aggregates once the data is in. Settings → Checks & retention and `GET
/api/v1/settings` (`timescaledb`) show the version and compression ages.

## 📂 Project structure

```
app/
  audit.py      the audit-log write path (hash chain, verification)
  auth/         logins, sessions, sign-in policy, RBAC, 2FA, rate limit, API tokens
  core/         config, logging, encryption, CSRF, editable app settings
  db/           SQLAlchemy models + async session
  i18n/         locale files and lookup
  schemas/      Pydantic schemas
  scheduling/   cron actions registry and scheduler
  services/     logic shared by web, API and scheduler
  ssh/          AsyncSSH client, facts, updates, monitoring, Proxmox, logs, power
  tasks/        Celery app, Beat schedule and job bodies
  web/          routers, templates, static files
alembic/        migrations
tests/          pytest (no real Postgres/Redis/SSH)
scripts/        setup, secrets, admin bootstrap, recovery, backup, upgrade
ansible/        onboarding playbook
e2e/            browser smoke test (Playwright) and its demo data
fuzz/           Atheris fuzz targets for every parser of untrusted input
```

## 🔒 Security essentials

Feature-specific security lives on its page: logins and permissions in
[Authentication & RBAC](Authentication-RBAC), SSH, secrets and FIPS in
[Access and Trust](Access-and-Trust), Docker jobs and their secrets in
[Docker](Docker#security-notes), integrity in [Audit Log](Audit-Log).

> [!IMPORTANT]
> The **AI assistant** is the highest-risk surface: it can propose shell
> commands from a model's reading of natural language. No mutating action
> runs without a CSRF-protected human confirmation that shows the literal
> command and every target, and each tool needs the same permission as the
> manual button. Read [AI Assistant](AI-Assistant) before enabling it.

- **CSRF** — a double-submit `csrftoken` cookie (`SameSite=Strict`) on
  every mutating web route, including login, plus a refusal of any request
  the browser itself marks as coming from another site
  (`Sec-Fetch-Site`); a rejection is audited (`auth.csrf_rejected`). The REST API uses bearer tokens instead.
- **WebSockets** (terminal, log follow, live updates) authenticate by hand
  before `accept()` — session cookie, required second factor, permission,
  machine scope (`app.auth.websocket`) — check again every 20 seconds while
  open, and refuse an `Origin` that differs from `Host` (`app.auth.websocket_origin`).
  The reverse proxy must pass `Host` through (every recipe here does).
- **Headers**, always set by the app: strict CSP (`'self'` only, Trusted
  Types enforced on every page but `/api` — see [Front end](#front-end-server-rendered--htmx)),
  `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy: no-referrer`,
  `Permissions-Policy`, `Cross-Origin-Opener-Policy: same-origin`, and HSTS
  when `APP_ENV=production`.
- **CSP violations are reported** (0.154.0+): the policy names
  `report-uri /csp-report` and `report-to csp` (with a
  `Reporting-Endpoints` header), and
  [`app/web/routes/csp_report.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/csp_report.py)
  puts each report on [Health → Problems](Monitoring#problems-what-broke-why-since-when)
  as *Browser security policy (CSP)* with the directive, the blocked
  resource (no query string) and the page's path (a `/status/`, `/push/`
  or `/hooks/docker/` token cut off). The endpoint is public (the login
  page reports too, and the Reporting API sends no cookies), so it takes
  at most 16 KB of JSON, 20 reports per client IP a minute, and only
  reports about a page of its own host; it always answers 204. One row
  per directive, bumped by repeats, closed after 7 quiet days.
- **`Server-Timing`** (0.154.0+) on every response to a signed-in
  account: `app;dur=…` (the whole request) and `db;dur=…;desc="N queries"`
  ([`app/core/server_timing.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/core/server_timing.py),
  SQLAlchemy cursor events summed per request). Browser developer tools
  show it under Network → Timing: a slow page shows whether the database
  or the rendering is the slow part. Never sent without a session.
- **Redirect targets** (`?next=`, the theme toggle) go through
  `app.web.redirects.safe_local_path`, which accepts only a same-site path
  (no `//host`, backslash or control characters).
- **Startup validation** — the app refuses to start while `SECRET_KEY`,
  `ENCRYPTION_KEY` or `INFORM_TOKEN` look like placeholders. FastAPI's
  built-in docs routes are disabled; `/api` is gated (see Authentication).
- **Error pages** — a browser GET that hits 403/404 gets `error.html`;
  the API and htmx get JSON.
- **Version metadata** — `APP_VERSION` plus the git commit baked in at
  build time (`GIT_COMMIT` build arg; the image has no `.git`).

### Container hardening

Non-root runtime user, multi-stage build (no build tools in the image),
Postgres and Redis not published, and every app container (web, worker,
beat, migrate) runs with **all Linux capabilities dropped** and
`no-new-privileges`, and (0.154.0+) with a **read-only root
filesystem** (`read_only`) and a process limit (`pids_limit`, 1024): the
code, templates and virtualenv can't be changed from inside a running
container. What the app writes goes to the data volume (`/app/data`:
SSH keys, backups, the restic cache, beat's schedule state in
`celerybeat-schedule`, big temporary files through
`TMPDIR=/app/data/tmp`, created by `app.core.tempdir` at start) or to a
64 MB in-memory `/tmp`. `DEBCONTROL_READ_ONLY=false` /
`DEBCONTROL_PIDS_LIMIT` in `.env` change both. The app port is published on all interfaces by
default and speaks plain HTTP — put a TLS proxy in front and set
`APP_BIND_ADDRESS=127.0.0.1` or firewall it.

No app container gets the Docker socket, not even for updating itself:
Settings → Update only drops a request file into a directory a systemd
watcher on the host watches, and reads the outcome from another one
mounted read-only ([Installation](Installation#from-the-web-ui)). A
compromised app can at most ask for the checkout's own branch to be
installed.

### Deliberately out of scope

- No "power on" over SSH — a powered-off machine can't be reached. Waking
  one uses Wake-on-LAN from a machine on the same network, by hand or on a
  schedule ([Scheduling and Power](Scheduling-and-Power#waking-a-machine-wake-on-lan)).
- SSH identity rotation and LDAP/OIDC/syslog/SMTP configuration stay
  web-only (see [REST API](REST-API#what-is-not-in-the-api-on-purpose)).
- The AI assistant is web-only and conversations are private to their
  creator — see [AI Assistant](AI-Assistant#-deliberately-out-of-scope).
