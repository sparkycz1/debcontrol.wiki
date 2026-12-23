# 🛠️ Development

*Ruff, mypy, ty, pytest, one Alembic head — the gate CI runs too — plus
recipes for the most common changes.*

## 📦 Setup

```bash
uv sync
```

Installs dependencies into `.venv` for tests, linting and type checking.
The app itself only runs in Docker ([Installation](Installation));
iterate with `docker compose up -d --build`.

## ✅ The gate

```bash
uv run ruff check .
uv run mypy app alembic tests     # strict for app/ and alembic/
uv run ty check                   # Astral's ty over app/ and alembic/, in seconds
uv run pytest                     # add -n auto to run on every CPU core (pytest-xdist)
uv run alembic heads              # exactly one head
```

> [!IMPORTANT]
> Run all five before every commit. CI runs exactly the same, and `main`
> only accepts a PR whose checks pass on an up-to-date branch.

### What CI checks

- **`ci.yml`** runs the gate on every push and PR. pytest runs with
  `-n auto`, so a test must not depend on another one running first in
  the same process, and parametrize ids must be the same on every
  collection (no `uuid4()` in a `parametrize` list).
- **`pip-audit`** checks every dependency group in `uv.lock` (dev, fuzz
  and e2e too, because Scorecard's "Vulnerabilities" check reads the whole
  lock file). On a PR, GitHub's dependency review also blocks a newly
  added vulnerable dependency or license.
- **CodeQL** (`codeql.yml`) scans Python, the app's own JavaScript and the
  workflow files with the `security-extended` and `security-and-quality`
  suites on every push, PR and weekly. `.github/codeql/codeql-config.yml`
  excludes the vendored bundles, the generated migrations, the Jinja
  templates (misread as JS) and `py/unused-import` (ruff enforces it). A
  reviewed false positive is dismissed on the alert with a "Reviewed: ..."
  comment rather than silenced in code.
- **Models never import each other at the top of a module.** Cross-model
  imports for type checking sit in an `if TYPE_CHECKING:` block at the
  *bottom*, and an enum a model needs at class-definition time lives in
  its own model-free module (`app/db/models/permission.py`), so CodeQL's
  "Module-level cyclic import" stays clean.
- A new push to a PR cancels the CI, CodeQL and fuzz runs of the commit it
  replaces; uv's download cache is kept between runs.

### Fuzzing

`fuzz/targets.py` holds one target per parser of input we don't control:
machine output (`app.ssh.*`), DNS replies, the YAML rule import, the
redirect and email guards. Each checks a contract: parsers never raise,
guards reject only with their documented error, and what a guard lets
through has the property it promises.

- `.github/workflows/fuzz.yml` runs every target with
  [Atheris](https://github.com/google/atheris) (coverage-guided, Linux
  only, on Python 3.14 because Atheris has no 3.15 wheel yet). On a PR,
  four `quick` jobs split the targets and fuzz each for 30 seconds;
  weekly and by hand, one job per target runs for 20 minutes.
- `tests/test_fuzz_targets.py` runs the same targets over a seed corpus in
  the normal test suite, on every OS.
- Locally on Linux: `UV_PYTHON=3.14 uv sync --group fuzz`, then
  `UV_PYTHON=3.14 uv run python -m fuzz.run <target> -max_total_time=60`.
- A new parser of untrusted input gets a target and an entry in the weekly
  matrix (the test checks the two match; the PR shards read `TARGETS`
  themselves). An input a crash was fixed for goes into the test's
  `_SEEDS`.

### Dependencies and supply chain

- **Dependabot** watches Python (uv), the Dockerfile, the
  `docker-compose*.yml` images and the Actions: one PR per ecosystem and
  week (a major version gets its own), only for releases at least 3 days
  old; security updates come at once. A Dependabot branch is deleted when
  its PR is closed, merged or not (`cleanup-branches.yml`).
- **Stable releases only.** No alpha, beta, rc or dev versions of anything.
  A Dependabot PR that proposes one is closed with a short comment. The
  Python base image only gets patch updates from Dependabot (it reads a
  tag like `3.16.0a1-slim` as a normal newer version): moving to a new
  Python minor version is a deliberate, manual upgrade.
- **OpenSSF Scorecard** rates the repository setup, which is why the
  Dockerfile's base images are pinned by digest as well as tag (Dependabot
  bumps both).
- The `postgres` service image in `ci.yml` is not something Dependabot
  reads; `tests/test_ci_service_images.py` fails until it matches
  `docker-compose.yml`.

### Route security contract

`tests/test_route_security_contract.py` walks
the whole route table: every web route that changes something depends on
`verify_csrf`, every `/api/...` route authenticates with an API token, and
every other non-public web route depends on a permission. A route that
deliberately doesn't (a token-in-the-URL webhook, a redirect) goes into the
test's exception list with its reason.

### Pull requests and `main`

- **Every PR is based on `main`**, never stacked on another open PR's
  branch. Merging the upper PR of a stack lands it in the lower PR's
  branch instead of `main`, so no release is tagged and the change goes
  missing.
- **Nothing is merged before the maintainer has reviewed it.**
- `main` is protected: every change goes through a PR, `gate` and
  `security` must pass on an up-to-date branch, conversations must be
  resolved, and a ruleset blocks the merge while CodeQL reports a
  high/critical security alert or an error.
- Secret scanning with push protection, Dependabot security updates and
  private vulnerability reporting are on.

### Tests

Tests never touch Postgres, Redis or a Celery broker: `tests/conftest.py`
sets dummy config, gives each test an in-memory SQLite session and stubs
`Task.apply_async`.

- **`client`** — logged in with every permission; **`anonymous_client`** —
  no session; **`login_as(client, permissions={...})`** — exactly those
  permissions (RBAC tests); `create_local_user(...)` for real password
  logins.
- **`celery_calls`** (autouse) records every enqueued
  `(task_name, args, kwargs)`; `celery_calls.result_for["<task>"] = {...}`
  sets what a route waiting on `AsyncResult.get()` receives.
- `app.state.redis` is a `FakeRedis` for the login rate limiter (it records
  `expire_calls`).
- No test opens a real SSH connection: an autouse fixture makes
  `asyncssh.connect` fail at once for anything but loopback (0.135.0+),
  so a test that forgets to stub SSH fails fast instead of waiting out a
  connect timeout. `tests/test_ssh_client.py` runs its own loopback
  server.
- Test a task through its `async def _name(...)` coroutine, not the Celery
  wrapper (`asyncio.run` can't run inside pytest-asyncio's loop); point
  `app.db.session.AsyncSessionLocal` at the test factory with
  `monkeypatch`.

### Browser smoke test

`e2e/` opens the app in Chromium (Playwright) and fails on anything the
browser console calls an error — a CSP violation, an uncaught script
error, a static file that does not load — which the Python suite cannot
see. Each page gets a moment after loading (network idle) so panels that
load themselves count too. It also tries a few interactions that need the
page's scripts (the `/` search shortcut, a chart tooltip, drag-to-zoom)
and checks htmx 4's rules here: the app's confirm dialog for
`hx-confirm`, no swap of a 4xx answer, out-of-band swaps, no `hx-on`
evaluation and no `<script>` from a fragment (Trusted Types).

- Runs in CI as the `browser` job; it is not part of a plain `pytest`.
- Locally: `uv sync --group e2e`, `uv run playwright install chromium`,
  `uv run pytest e2e`.
- `e2e/serve.py` is the app on in-memory SQLite with a small fixed data
  set (no Postgres/Redis/Celery). `python -m e2e.serve` also works on its
  own for looking at a change by hand; it prints a `SESSION_TOKEN` for the
  `session` cookie.
- A new page: add its path to `PAGES` in `e2e/test_pages.py`, and seed
  whatever it needs in `e2e/serve.py`. Pages that open an SSH session
  (Logs, Terminal) are left out.
- `UVICORN_HTTP=zttp UVICORN_HTTP2=true uv run pytest e2e` runs the same
  test on uvicorn's experimental HTTP/2 protocol
  ([Installation → HTTP/2](Installation#http2-experimental)).
- Injecting markup in a test: build it with `DOMParser` (as
  `_inject()` does), never `innerHTML` — Trusted Types refuse it here too.

### Files shared with honeypot-shelf

The two apps are meant to look and work the same. The files listed in
`shared-ui.json` (chart code, script and template, the range picker, the
acknowledgement panel, tab navigation, search route and API, the
time-window helper, a few small scripts) are word-for-word identical in
both, each with a SHA-256.

- `tests/test_shared_ui.py` fails when a listed file changes here only.
- After changing one on purpose: `python scripts/sync_shared_ui.py
  --update`, then `python scripts/sync_shared_ui.py --to <honeypot-shelf
  checkout>`, and open a PR in both repositories.
- `python scripts/sync_shared_ui.py --check-against <other checkout>`
  compares two checkouts.
- Nothing app-specific goes into a shared file: wording stays neutral, and
  what differs is passed in (a URL, a translation key).

## 🗄️ Database migrations

After changing a model in `app/db/models/`:

```bash
uv run alembic revision --autogenerate -m "describe the change"
```

**Read the generated file** — autogenerate misses or mangles some changes.
A new model module must be imported in `app/db/models/__init__.py` (and
therefore `alembic/env.py`) or autogenerate won't see it. New columns must
be nullable or have a server default, since real instances upgrade in
place. `uv run alembic upgrade head` / `downgrade -1` to apply or undo.

Migrations run unchanged on the bundled PostgreSQL, the bundled
TimescaleDB and an operator's own PostgreSQL (16 or newer), so stick to
plain PostgreSQL in them. Moving data between the two bundled databases
(`scripts/db_import.sh`) copies every table column by column by name, so
a new table or column needs nothing extra there. A new history table that
should become a hypertable needs its time column in the primary key and
an entry in `HYPERTABLES` in
[`app/db/timescale.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/db/timescale.py);
check TimescaleDB-specific code against the real image
(`timescale/timescaledb:2.32.3-pg18` with
`-c shared_preload_libraries=timescaledb`, then `alembic upgrade head`
and `python -m app.db.timescale`), since the test suite runs on SQLite.

**Append-only time-series tables** (samples, results, logs) take
`default=uuid.uuid7` for their `id` (time-ordered keys keep the primary-key
index compact; every other table keeps `uuid.uuid4`, and a secret is never
an id — tokens are separate hashed columns). Give the time column a BRIN
index (`Index(..., postgresql_using="brin")`) next to the usual
`(owner_id, time)` B-tree, and purge old rows with
`app.tasks.retention_jobs._delete_in_batches` rather than one `DELETE`.

## 🧩 Adding a page / router

1. A module under `app/web/routes/`, gated with
   `APIRouter(dependencies=[Depends(require_permission(Permission.X))])`
   and stricter per-route permissions for changes (see the
   `need_manage`/`need_updates`/`need_power` pattern in `machines_common.py`).
2. Register it in `app/main.py`.
   A router that outgrows one file is split by area, like `/machines`:
   `machines.py` only includes `machines_list`, `machines_detail`,
   `machines_updates`, `machines_monitoring`, `machines_security`,
   `machines_logs` and the `machines_docker*` modules (each with its own
   router from `machines_common.machines_router()`), in an order that puts
   fixed paths (`/new`, `/bulk/...`) before `/{id}/...`.
   The REST API is split the same way since 0.168.1: `api_v1.py` includes
   `api_v1_machines`, `api_v1_updates`, `api_v1_groups` and so on, and what
   they share is in `api_v1_common.py`.
3. Templates extend `base.html`; strings go through `t()` (below). A nav
   link is gated with `current_user.has_permission(...)`.
4. Every mutating route has `Depends(verify_csrf)`; forms use
   `request.state.csrf_token`.
5. Log the change (or the safeguard that refused it) with
   `app.audit.log_event` after the commit.
6. Add the REST equivalent under `api_v1_*.py` with the same permission and
   service calls — or document why it stays web-only.
7. Update the wiki page that describes the feature, the REST API page's
   endpoint list, and every locale file.
8. A page with something to look at gets a seed in `e2e/serve.py` and its
   path in `e2e/test_pages.py`.

## 🔐 Adding a permission

1. Add it to `Permission` in `app/db/models/permission.py`
   (`lowercase.dot.separated`).
2. A `.manage` with a matching `.view` goes into `_MANAGE_IMPLIES_VIEW`
   (`app/db/models/user.py`).
3. Migration: `ALTER TYPE permission ADD VALUE ...` in its own
   `op.execute(...)`. Existing roles don't get it automatically.
4. Add `permission.<code>` and `permission.<code>.hint` to every locale.

## 🖧 Adding a machine/group action

Put the "do this to a list of machines" logic in
`app/services/machine_actions.py` (no `Request`, just `task.delay(...)`),
so a button, the REST API and a schedule all use the same code. Wire it
into the machine, group and "All machines" routes and the API. To make it
schedulable, register a `ScheduledActionSpec` in
`app/scheduling/builtin_actions.py` (`destructive=True` for anything
without an undo).

## ⏱️ Adding a background task

1. `async def _my_task(...)` in the module of its area under `app/tasks/`
   (`update_run_jobs.py`, `monitoring_jobs.py`, `inventory_jobs.py`, …;
   what they share is in `common.py`), opening sessions as
   `db_session.AsyncSessionLocal()` **through the module** — see
   [fork safety](Architecture#fork-safety-the-db-engine-is-rebuilt-in-every-worker-child).
2. A one-line wrapper with an explicit name:

   ```python
   @celery_app.task(name="app.tasks.inventory_jobs.my_task")
   def my_task(arg: str) -> dict[str, Any]:
       return asyncio.run(_my_task(arg))
   ```

   Add `time_limit=` if it may exceed 60 s. A periodic read-only SSH
   collector returns `run_in_worker_loop(_my_task(arg))` instead, opens SSH
   with `app.ssh.pool.machine_connection(...)` and wraps commands that may
   use `sudo` in `app.ssh.shell.with_root_shim(...)`.
3. Enqueue with `my_task.delay(...)` — one task per machine for a fan-out.
   A route that must wait uses `await task_answer(result, timeout=...)`
   (`app.tasks.wait`) and catches `celery.exceptions.TimeoutError`. Before
   any other long wait inside a request (an SSH handshake, a provider's
   API) call `await release_request_connection()` (`app.db.session`).
4. Periodic? Add a `beat_schedule` entry in `app/tasks/celery_app.py`;
   tasks never re-enqueue themselves.
5. A new task module must be added to `celery_app`'s `include=[...]`; a
   test fails without it. Never rename an existing task: until 0.168.1 most
   of them were in one file, `app/tasks/jobs.py`, and they are still called
   `app.tasks.jobs.<name>`, so that messages waiting in the queue during an
   upgrade are not lost.
6. Loading many machines (a list page, a sweep)? Add
   `.options(*without_details(...))` from `app.db.machine_columns`: a
   machine's JSON inventories are tens of kilobytes each. Name the few
   columns you do read (`without_details(Machine.pve_guests)`); reading any
   other one raises at once.

## ⏱️ Page budgets

`tests/test_page_budgets.py` (0.166.0+) opens every list page with 300
machines and counts its queries, the stored JSON it parses and the size of
the page; over the budget the test fails. It counts instead of timing, so it
gives the same answer on every runner. A page that fails most likely asks the
database once per machine or loads whole machines (`without_details`). Add a
new page over many machines to `BUDGETS`; raise a budget only when the page
has to read more.

## 🔎 Adding a setting

Besides the field itself, add it to `SECTIONS` in
`app/services/settings_index.py`: its `id` on the page, the key of its label
and, if people may call it something else, more words. That is what the
search on the Settings page, the command palette and `GET /api/v1/search`
look in; `tests/test_settings_search.py` fails for a labelled field or
section missing there.

## 📝 Recording an action in the audit log

`app.audit.log_event(db, request=request, action="...", summary="...", ...)`
is the only way audit rows are written.

- Call it **after** `db.commit()`.
- Log refusals too (`AuditOutcome.DENIED` / `FAILURE`) — see
  `power_action` in `machines_detail.py`.
- Codes are `lowercase.dot.separated` (`machine.power.reboot`).
- `summary` is English; add `audit.action_label.<code>` to **every** locale
  (`tests/test_audit_labels.py` fails otherwise — for an f-string code like
  `machine.power.{action}`, one label per concrete action).
- Scheduled runs pass `actor=` (see `_SCHEDULER_ACTOR`); unattended
  periodic sweeps are **not** logged.

## 🌐 UI strings and languages

See [Per-user UI language](Authentication-RBAC#per-user-ui-language-i18n).

- **In a template**: `{{ t(request, "area.key", name=value) }}` with
  `"Hello, {name}!"` in the locale.
- **Every new key goes into every locale file** (`en.json` and `cs.json`
  today), with Czech plural variants (`.one`/`.few`/`.other`) where a
  count is involved. Keep the `area.` prefixes consistent.
- **In JavaScript**: emit the keys with
  `{% from "partials/_js_i18n.html" import js_i18n with context %}{{ js_i18n([...]) }}`
  and read them from the `#js-i18n` JSON block.
- **From a route**: `t(request, ...)` for page-only messages;
  `LocalizedText(request, ...)` (`app.web.messages`) when the same message
  also goes to the audit log; `sign_flash(...)` / `flash(request, ...)`
  for messages carried through a redirect — never render a raw query
  parameter.
- **Guarded by a test**: `tests/test_i18n_template_keys.py` fails when a
  `t(request, "...")` key used in a template or in Python code is missing
  from `en.json`; a key built at render time (`"prefix." ~ value`) only
  needs some key with that prefix.
- **A new language**: copy `en.json` to `<code>.json`, set `meta.code` and
  the native `meta.label`, translate, restart.

## 📐 Conventions

- Code, comments, commits and docs are in English.
- Follow existing patterns (`machine_groups.py` for CRUD routes,
  `machine_group.py` for models).
- New CSS uses the `--color-*` variables (each a `light-dark()` pair) —
  never a hard-coded colour, or it won't follow the theme.
- New CSS goes inside `@layer components { … }` in `style.css` (never after
  it: an unlayered rule beats every layered one), nested under its
  component's class with `&` (`.my-panel { & h2 { … } &:hover { … } }`).
  A layout that depends on the room a component has uses
  `@container main (width < …)`, not `@media`: the content column is the
  `main` container, so the breakpoint also holds when the sidebar is open.
  Keep `@media` for the page shell (sidebar, top bar), the device
  (`prefers-reduced-motion`, `print`) and the window's height.
- A page has to work from a 320 px phone over half of a 16:9 screen (8:9)
  to a 4K monitor, in both languages and both themes. A table goes into
  `<div class="table-scroll">`; with four or more columns make it
  `<div class="table-scroll table-cards-wrap"><table class="data-table table-cards">`,
  and it turns into cards when there is no room (up to five columns: only
  on a phone). A column of buttons has a heading for screen readers,
  `<th><span class="visually-hidden">…</span></th>`, which a card leaves
  out; more than two actions in a row belong in its "⋯" menu
  (`.row-menu`).
- White text goes on `--color-accent-fill` / `--color-danger-fill`, never on
  `--color-accent` / `--color-danger`: those are for text and lines, and
  too light for it in the dark theme.
- A value in a translation printed with `| safe` is escaped on its own:
  `t(request, "…", name=(machine.name | e)) | safe`
  (`tests/test_template_escaping.py`).
- Ask before a destructive action with `data-confirm="Question?"` on the
  form (or on one submit button); `data-confirm-button="Delete"` names the
  confirm button when the button's own words don't fit. Never
  `window.confirm` (`tests/test_ui_shell.py`).
- **OS logos** come from one cached sprite,
  `app/web/static/img/os-badges.svg`, built from
  `app/web/static/img/os/*.svg` by
  [`app/web/os_logos.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/os_logos.py);
  after adding or changing a logo run `uv run python -m app.web.os_logos`
  (a test fails while the sprite is stale).
- A page that lists every machine should send each one in as few bytes
  as it can: shared artwork goes in a static file (`<use href>`), not
  inline per row.
- When something happened is shown with `{{ when | ago }}` ("5 min ago",
  the exact time in the tooltip; `t_ago(request, key, when)` inside a
  sentence); an exact time matters in logs, exports and schedules, which
  keep `local_time`. "Put this off" is `snooze_button(...)` from
  `partials/_snooze.html`, never a form of its own.
- Every page of a machine starts with
  `{% include "partials/machine_header.html" %}` (name, live-update
  attributes, quick actions). A new health finding needs its
  `attention.problem.<message>` title in every locale.
- User-supplied redirect targets go through
  `app.web.redirects.safe_local_path`.
- **Every round of changes** bumps `APP_VERSION` (`app/core/version.py`)
  and `version` (`pyproject.toml`) together — patch for fixes, minor for
  features — then `uv lock`. When that reaches `main`,
  `.github/workflows/release.yml` tags `vX.Y.Z` and publishes a release
  whose notes are each commit's subject and full body since the last tag
  (commits touching only CI, tests, docs or version numbers are left out),
  so the version commit's body must list **every** user-facing change,
  moved URL, migration and upgrade note. A missed version can be released
  from Actions → Release → Run workflow.
- Merged PR branches are deleted automatically.

> [!TIP]
> **Verify anything CSP-related in a real browser.** A CSP violation is
> silent in Python (200, tests pass) and only shows as a broken widget and
> a console error — e.g. an inline `style=` collapsing the terminal, or
> Swagger UI missing its second bundle.
