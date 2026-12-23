# 🔐 Authentication & RBAC

*Logins, sessions, roles and permissions, machine-group scoping, 2FA, UI
language and the REST API's auth. See [Architecture](Architecture) for
the rest.*

Every page needs a session except `/login*`, `/auth/oidc/*`, `/healthz`,
`/static/`, `/branding/` and `/api/*` (bearer tokens) — enforced by one
middleware, `app.auth.middleware.require_auth`.

## Logging in

### No accounts are ever auto-created

Every `User` is created in debcontrol (**Users**); LDAP and OIDC only
decide *how* an existing account proves who it is (`auth_provider`):

- **`local`** — an argon2id password hash.
- **`ldap`** — search-then-bind: a service account finds the DN, a second
  connection binds with the entered password (empty passwords refused).
  TLS verification is on by default (`ldap_tls_verify`).
- **`oidc`** — authorization-code flow (Authlib); the account is matched
  on a configurable claim (`oidc_username_claim`, default `email`).
  Nothing is created or updated from claims.

**Two steps**: `/login` asks for the username (plus the OIDC button), then
`/login/password` offers a passkey or password. The passkey button always
shows, whether or not the account exists (no enumeration). Every failure
reads "Invalid username or password"; only a locked account gets its own
message. A name nobody has costs the same password-hash work as a real one,
so the response time says nothing either.

### Sessions are server-side rows

`UserSession` is a DB row per login; the cookie holds a random token whose
SHA-256 is stored. Sessions can be revoked instantly (disabling a user,
"log out everywhere"). Changing your own password signs out your other
sessions; a password set by an administrator, or switching a local account
to LDAP/OIDC, signs out all of that account's. An open terminal
or log stream ends within about 20 seconds of its session being
revoked or its permission taken away. "Last seen" (and an API token's
"last used") is written at most once a minute. Sessions slide by the idle timeout
(default 12 h) up to an absolute cap (default 30 days). Short-lived signed
tickets (pending 2FA, WebAuthn challenge, the OIDC flow cookie) never grant
a session on their own.

### Sign-in policy: session lifetime, lockout, allowed networks

**Settings → Security → Sign-in** (`settings.manage`, audited as
`settings.sign_in_policy.update`): idle timeout, maximum session length,
failed attempts before lockout (default 5), lockout duration (default
15 min) and an optional **network allowlist** (IPs/CIDRs; empty =
anywhere). The allowlist is checked before any session lookup, for the UI,
the API and the WebSockets; `/static/`, `/branding/`, `/healthz` and
`POST /api/inform` are exempt. Behind a proxy it needs trusted proxy
headers. The form refuses a list that would lock out the address saving
it. The numbers are also in `PATCH /api/v1/settings`; the allowlist is
not. The same tab lists local/LDAP accounts without any second factor.

Failed attempts are counted over **both** steps: a correct password alone
does not clear the count, only a finished sign-in does, so knowing the
password gives nobody fresh guesses at the code.

Per-IP rate limiting adds **30 attempts per 5 minutes** on `POST /login`
and `POST /login/totp` (Redis). The window always expires: every attempt
re-applies its expiry if it is missing, so a lost write can't lock an
address out for good.

### TOTP and passkeys

- **TOTP** (local/LDAP): self-service enrollment with a QR code (inline
  SVG), confirmed with a real code, plus eight one-time recovery codes
  (argon2-hashed; regenerating needs a TOTP code, not a recovery code).
  Every code works **once**: the last time step used is kept in
  `users.totp_last_used_step`, so a code read over your shoulder can't be
  replayed, neither to sign in nor to turn two-factor off.
- **Passkeys (WebAuthn)**: registered on **My account**; usable as the
  *primary* login (step two, no password) or as the *second factor*
  after a password. As the primary login the device must verify the user
  (PIN, fingerprint, face); as a second factor its presence is enough.
  The RP id/origin comes from the request, so behind a
  proxy `X-Forwarded-Proto` must be trusted (`TRUSTED_PROXY_IPS`).
  A signature counter that goes backwards is refused (clone detection).
  Each challenge is used up by its first answer, right or wrong (kept in
  Redis for its few minutes), so a copied response can't be sent again.
- **Role-enforced 2FA** (`Role.require_totp`): checked on every request;
  an affected account can only reach TOTP/passkey enrollment, its account
  page and logout until it has one. An API token of such an account gets
  a 403, and the terminal, log and live WebSockets refuse it. TOTP or a
  passkey satisfies all of them (one rule, `app.auth.second_factor`). OIDC
  accounts are exempt.

### A password somebody else chose

When an account manager creates a local account or resets its password, the
account must replace that password before anything else (0.165.0+). Until
then every page leads to the form on **My account** (only that and **Log
out** work), the WebSockets refuse it, and **its API tokens get a 403**. The
new password must differ from the old one. With role-enforced 2FA the
password comes first. LDAP and OIDC accounts never owe this, and neither
does whoever is signed in *as* the account.

### OIDC

Authlib keeps `state`/`nonce` in its own short cookie (`oidc_flow`,
`SameSite=Lax`, 10 min); a completed login creates a normal session. The
client is built from current settings on each login, so config edits
apply immediately.

The provider's discovery document names its `issuer`. From 1.0.0 a login
is refused when that is not the **Issuer URL** in the settings (a slash at
the end makes no difference), for example `http` instead of `https`.
**Settings → Integrations → OIDC → Test** says which issuer the provider
reports. When it is right that the two differ (Azure AD B2C, a provider
reached at an internal address), fill it in under **Issuer the provider
reports**. The audit log says when a login failed for this reason.

### Bootstrapping and recovery

`scripts/create_admin.py` creates the first administrator (a CLI script,
not a first-run web page). `scripts/reset_account.py` unlocks an account (a new password also signs it out everywhere)
or resets its password/2FA from the console.

## Roles and permissions

### RBAC: custom roles, a fixed permission set

Admins create **roles** from a fixed set of permissions —
`machine.view`/`.manage`, `group.view`/`.manage`, `action.updates`,
`action.power`, `action.terminal`, `runbook.run`, `ai.access`, `scheduling.view`/`.manage`,
`notification.view`/`.manage`, `audit.view`, `settings.view`/`.manage`,
`user.manage`, `user.impersonate` — and give each user **one role**.
Every `.manage` implies its `.view`; `action.*` are independent;
`user.manage` covers users and roles. Permissions are resource-wide, not
per object; *which* machines they apply to is the scoping below.
New features reuse these rather than adding permissions: on the
[Docker](Docker#permissions) tab, for instance, `machine.view` sees
everything, `action.power` starts and stops containers and Compose
projects, `action.updates` updates, scans, cleans up, deploys and runs
backups, and `action.terminal` covers the container shell, the file
browser, compose files, Git sources, backup settings and restores.

**Guardrails**: you can't deactivate, delete or change the role of your
own account, and no change may leave nobody with `user.manage`.

**An account manager hands out only what they have** (0.165.0+,
`app.services.role_grants`). With `user.manage`, but without some other
permission, you can't create, assign, edit, import or delete a role that has
it, grant it temporarily, nor edit, reset, sign out, deactivate, delete or
sign in as an account that holds it. Such roles and accounts stay visible,
without the buttons; the API answers 403 and the attempt is audited as
`user.permission_limit`.

- Your **role** counts, not your temporary permissions.
- A permission no active account has yet (one an upgrade brought) can be
  handed out by a manager whose role covers everything anyone holds.
- Which machine groups an account sees is not part of this check.
- Nobody left who may do it? `scripts/create_admin.py` tops the
  Administrator role up to every permission.

### Temporary permissions

**Users → edit → Temporary permissions** grants one permission to one
account for up to 30 days, on top of its role; it can be revoked early.
Audited as `user.temporary_permission.grant` / `.revoke`. REST:
`GET/POST /api/v1/users/{id}/temporary-permissions`,
`DELETE …/{grant_id}`.

### Impersonate

**Users → Sign in as** (`user.impersonate`) creates a new session for the
target account and keeps the admin's own session in a signed cookie;
**Log out** returns to it. You can't impersonate yourself, stack
impersonations, impersonate a disabled account or one that itself holds
`user.impersonate`. Start and stop are audited
(`user.impersonate.start` / `.stop`); everything in between is audited
as the impersonated account. The header always shows both names.
Web-only.

### Machine-group scoping

Permissions say *what* an account may do; scoping says *on which
machines*. **Users** (`user.manage`) can limit an account to chosen
groups (`UserMachineGroupAccess`); **no rows = unrestricted**, and a
restricted account never sees ungrouped machines. Admins can't change
their own scope.

`app/services/access_scope.py` enforces it everywhere: machine and group
pages, search, bulk actions, config export, scheduling, the Dashboard,
the REST API, the terminal/logs/live WebSockets and the AI assistant's
tools. Out-of-scope reads as **404**, and bulk requests silently drop
out-of-scope ids. A restricted account can't schedule against "All
machines". The **audit log is not scoped** — `audit.view` sees
everything.

## Per-account Dashboard layout

"Arrange this page" on the Dashboard lets each account order its
sections and hide the ones it does not want. The choice is
`User.dashboard_layout` — `{"order": [...], "hidden": [...]}` of section
keys — always read through `app.services.dashboard_layout.resolve`, which
drops keys this version does not know and appends sections the stored
layout does not mention, so an old layout survives upgrades. NULL is the
default. Hiding is a preference, not a permission: a section the account
may not see is neither shown nor offered. The
[widgets](Monitoring#dashboard-widgets) (`unusual`, `top_machines`,
`latency`, `links`, listed as `optional` by the API) are off until picked:
hidden in the default layout and in a stored layout that does not name
them yet. `GET`/`PUT
/api/v1/account/dashboard-layout` does the same from the API (a widget
shows when it is in `order` and not in `hidden`). Like the
theme and the list's view mode, it is not audited.

**Theme** (0.156.0+): `dark`, `light` or `system` (follow the operating
system), kept on the account (`User.theme`) so it follows you to another
browser — set by the top bar's toggle (dark → light → system), *My
account → Theme*, or `POST /api/v1/account/theme` (`{"theme": "system"}`);
`GET /api/v1/account` returns it (`null` = never chosen: the browser's
`theme` cookie, else dark). Not audited.

## Per-user API tokens: gated by a separate account-level flag, inheriting the role live

API tokens (`dcpat_…`, only the SHA-256 stored) authenticate the REST API
and optionally `POST /api/inform`. A token acts with its owner's
permissions **as of each request**, so role changes and deactivation
apply immediately. An account can have tokens only while an admin has
set `User.api_access_enabled` — checked at creation and on every use.
Created and revoked on **My account**; the value is shown once.

A token can be narrowed when it is created (never widened, and not changed
later — revoke and create a new one):

- **Read-only** (`ApiToken.read_only`): only `GET`/`HEAD` are accepted;
  anything else is a 403. Enforced in `get_api_token_user`, so it covers
  every API route. The one `POST` it may use is `/api/mcp`, which only
  reads ([External AI](AI-Assistant#-external-ai-mcp)).
- **Only these machine groups** (`ApiToken.machine_group_ids`): machines
  and groups are limited to those groups, on top of the account's own
  group scope (`access_scope.allowed_group_ids` intersects the two). It
  does not narrow checks, scheduling, notifications, settings or users —
  those follow the account's permissions — so pair it with read-only for a
  token that only reads part of the fleet. A token whose groups have all
  been deleted sees no machines.
- Neither kind can register a machine through `POST /api/inform`.

## Per-user UI language (i18n)

Czech addresses the reader formally (vykání) and calls a machine
"zařízení" everywhere; `tests/test_ui_improvements.py` fails on a string
that does not.

Each account picks its language on **My account → Language**
(`User.locale`; empty = `DEFAULT_LANGUAGE` from `.env`, English unless
set). Strings live in flat JSON files, `app/i18n/locales/<code>.json`;
**adding a language needs no code change**:

```json
{
  "meta": { "code": "xx", "label": "Native name" },
  "strings": { "nav.dashboard": "...", "...": "..." }
}
```

`meta.code` must match the file name. Missing keys fall back to English.
Templates call `t(request, "key", **values)`.

- **Plurals**: with an integer `count`, `<key>.<category>` is tried first
  (English `one`/`other`, Czech `one`/`few`/`other`), then `<key>`.
  Never write "user(s)".
- **Audit entries** are stored in English; other languages show the
  translated `audit.action_label.<code>` with the English text on hover.
  A new action code needs that key in every locale.
- Every page is translated; both shipped locales (`en`, `cs`) have every
  key. A new string needs a key in every locale file.

> [!WARNING]
> If a translated string puts quotes or other HTML-special characters
> around a `{placeholder}`, use `t(request, "…", query=q | e) | safe` —
> pre-escape the value and mark the whole string safe; otherwise
> autoescape mangles the literal quotes.

## The REST API

API tokens (above) are the only way into `/api/v1/...`. Everything else
about the API (conventions, what stays web-only and why, Swagger UI,
Prometheus metrics and the list of endpoints) is on [🔌 REST API](REST-API).
