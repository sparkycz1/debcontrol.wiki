# 🔌 REST API

*Everything the web UI does, for scripts: `/api/v1/...`, authenticated with
a personal token. This page is the overview and the list of endpoints; the
always-current reference with every field is the Swagger UI built into the
app at `/api`.*

## Getting started

1. An administrator turns **API access** on for your account
   (Administration -> Users).
2. On **My account** create a token. It is shown once; it can be made
   read-only and limited to machine groups.
3. Send it as a bearer token:

```bash
curl -s https://debcontrol.example.com/api/v1/machines \
  -H "Authorization: Bearer dcpat_..."
```

How tokens work, what narrows them and when they stop working is on
[Authentication & RBAC](Authentication-RBAC#per-user-api-tokens-gated-by-a-separate-account-level-flag-inheriting-the-role-live).

## How it behaves

- **The same rules as the web UI.** Every endpoint needs the same
  permission as the page it mirrors, sees only the machines and groups the
  account may see, runs the same code, and writes the same audit entry -
  attributed to the token's owner.
- **JSON in, JSON out.** Errors are `{"detail": "..."}` with the usual
  status codes: 401 without a valid token, 403 without the permission, 404
  for something that does not exist *or* is outside your scope, 409 when
  the state does not allow it (a batch still running), 422 for a body that
  does not validate.
- **Confirmations become fields.** Where the web UI makes you type a name
  (shutdown, rolling back to a snapshot, restoring a Docker backup), the API takes it as
  `confirm_name` or `confirm`.
- **Long work is started, not awaited.** An update or a runbook returns an
  id to poll (`.../update-runs/{id}`, `/runbooks/runs/{batch_id}`); a
  Docker job answers `202` with the job (`.../docker/jobs/{id}`). A few
  short actions - a guest action, waking a machine, reading watched files -
  wait for the answer.
- **Lists page** with `limit` and `offset` where they can be long.
- **No CSRF token**: bearer tokens only, never the browser session.

## Examples

```bash
API=https://debcontrol.example.com/api/v1
AUTH="Authorization: Bearer dcpat_..."

# Machines that have security updates waiting
curl -s "$API/machines?status=security" -H "$AUTH"

# Update one machine, with a Proxmox snapshot first where possible
curl -s -X POST "$API/machines/<id>/updates" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"strategy": "full_upgrade", "snapshot_before": true}'

# Run a runbook on a group and read the result
curl -s -X POST "$API/runbooks/<id>/run" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"group_id": "<group id>", "values": {"unit": "nginx.service"}}'
curl -s "$API/runbooks/runs/<batch id>" -H "$AUTH"

# Numbers for Prometheus (any token of an account that may view machines)
curl -s https://debcontrol.example.com/api/v1/metrics -H "$AUTH"
```

## What is not in the API, on purpose

SSH key rotation, the credentials of LDAP/OIDC, SMTP, syslog, GeoIP and the
AI providers, the sign-in network allowlist, the interactive terminal (and
the shell inside a Docker container, which runs over it), live log follow,
the AI chat, impersonation and restoring a whole-application backup stay
in the web UI - each for a reason given on
[Authentication & RBAC](Authentication-RBAC#the-rest-api-read-and-write-mirroring-the-web-ui).

## Endpoints

Generated from the application itself (version 0.111). Open `/api` on your
own instance for parameters, bodies and responses.

### Machines

| Methods | Path |
|---|---|
| `GET` | `/api/v1/hardware-inventory` |
| `GET` `POST` | `/api/v1/machines` |
| `POST` | `/api/v1/machines/bulk/check-updates` |
| `POST` | `/api/v1/machines/bulk/group` |
| `POST` | `/api/v1/machines/bulk/power` |
| `POST` | `/api/v1/machines/bulk/tags/add` |
| `POST` | `/api/v1/machines/bulk/tags/remove` |
| `POST` | `/api/v1/machines/bulk/updates` |
| `GET` | `/api/v1/machines/compare` |
| `GET` | `/api/v1/machines/config/export` |
| `POST` | `/api/v1/machines/config/import` |
| `GET` | `/api/v1/machines/package-search` |
| `GET` | `/api/v1/machines/pending` |
| `POST` | `/api/v1/machines/pending/{pending_id}/dismiss` |
| `GET` | `/api/v1/machines/security-updates` |
| `GET` `PUT` `DELETE` | `/api/v1/machines/{machine_id}` |
| `POST` `DELETE` | `/api/v1/machines/{machine_id}/acknowledge` |
| `PUT` | `/api/v1/machines/{machine_id}/asset` |
| `POST` | `/api/v1/machines/{machine_id}/check-updates` |
| `POST` | `/api/v1/machines/{machine_id}/containers/{container}/{action}` |
| `POST` | `/api/v1/machines/{machine_id}/discover-host-key` |
| `POST` | `/api/v1/machines/{machine_id}/docker/check-images` |
| `POST` | `/api/v1/machines/{machine_id}/fix-readiness-directly` |
| `GET` | `/api/v1/machines/{machine_id}/hardware` |
| `GET` | `/api/v1/machines/{machine_id}/logs` |
| `GET` | `/api/v1/machines/{machine_id}/logs/browse` |
| `GET` | `/api/v1/machines/{machine_id}/monitoring` |
| `POST` | `/api/v1/machines/{machine_id}/monitoring/refresh` |
| `POST` | `/api/v1/machines/{machine_id}/notes` |
| `DELETE` | `/api/v1/machines/{machine_id}/notes/{note_id}` |
| `GET` | `/api/v1/machines/{machine_id}/packages` |
| `GET` | `/api/v1/machines/{machine_id}/packages/held` |
| `GET` | `/api/v1/machines/{machine_id}/packages/{package}/changelog` |
| `POST` `DELETE` | `/api/v1/machines/{machine_id}/packages/{package}/hold` |
| `POST` | `/api/v1/machines/{machine_id}/power` |
| `GET` | `/api/v1/machines/{machine_id}/proxmox` |
| `PUT` `DELETE` | `/api/v1/machines/{machine_id}/proxmox/backup-exempt/{vmid}` |
| `POST` | `/api/v1/machines/{machine_id}/proxmox/guests/{vmid}/{action}` |
| `POST` | `/api/v1/machines/{machine_id}/recheck-readiness` |
| `POST` | `/api/v1/machines/{machine_id}/refresh-facts` |
| `POST` | `/api/v1/machines/{machine_id}/refresh-packages` |
| `POST` | `/api/v1/machines/{machine_id}/refresh-services` |
| `POST` | `/api/v1/machines/{machine_id}/run-onboarding` |
| `GET` `POST` | `/api/v1/machines/{machine_id}/security-audits` |
| `GET` `POST` `DELETE` | `/api/v1/machines/{machine_id}/security-audits/ok` |
| `GET` | `/api/v1/machines/{machine_id}/services` |
| `POST` | `/api/v1/machines/{machine_id}/test-connection` |
| `GET` | `/api/v1/machines/{machine_id}/timeline` |
| `POST` | `/api/v1/machines/{machine_id}/trust-host-key` |
| `GET` | `/api/v1/machines/{machine_id}/update-runs` |
| `GET` | `/api/v1/machines/{machine_id}/update-runs/{run_id}` |
| `POST` | `/api/v1/machines/{machine_id}/updates` |
| `GET` | `/api/v1/machines/{machine_id}/updates/preview` |
| `POST` | `/api/v1/machines/{machine_id}/updates/{run_id}/rollback` |
| `POST` | `/api/v1/machines/{machine_id}/updates/{run_id}/snapshot-rollback` |
| `POST` | `/api/v1/machines/{machine_id}/wake` |
| `GET` `PUT` | `/api/v1/machines/{machine_id}/watched-files` |
| `GET` | `/api/v1/machines/{machine_id}/watched-files/{file_id}/diff` |
| `GET` | `/api/v1/security-audits` |

### Docker

A machine's [Docker](Docker#rest-api) tab (0.119.0+). Starting and
stopping a single container and *Check image updates* are under Machines
above. Long operations answer `202` with the queued `job`; poll
`.../docker/jobs/{job_id}`. `{what}` is `run`, `check` or `forget`;
`{kind}` is `containers` or `volumes`; a project `{action}` is `start`,
`stop`, `restart`, `down`, `up` or `update`.

| Methods | Path |
|---|---|
| `GET` | `/api/v1/machines/{machine_id}/docker` |
| `GET` `POST` | `/api/v1/machines/{machine_id}/docker/backups` |
| `GET` | `/api/v1/machines/{machine_id}/docker/backups/export` |
| `GET` `PUT` `DELETE` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}` |
| `GET` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/export` |
| `POST` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/restore` |
| `POST` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/restore-to` |
| `GET` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/snapshots` |
| `POST` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/{what}` |
| `GET` | `/api/v1/machines/{machine_id}/docker/containers/{name}` |
| `POST` | `/api/v1/machines/{machine_id}/docker/containers/{name}/rollback` |
| `PUT` | `/api/v1/machines/{machine_id}/docker/containers/{name}/settings` |
| `POST` | `/api/v1/machines/{machine_id}/docker/containers/{name}/update` |
| `GET` | `/api/v1/machines/{machine_id}/docker/images` |
| `POST` | `/api/v1/machines/{machine_id}/docker/images/scan` |
| `GET` | `/api/v1/machines/{machine_id}/docker/images/{image_id}/vulnerabilities` |
| `GET` | `/api/v1/machines/{machine_id}/docker/jobs` |
| `GET` | `/api/v1/machines/{machine_id}/docker/jobs/{job_id}` |
| `GET` | `/api/v1/machines/{machine_id}/docker/networks` |
| `GET` | `/api/v1/machines/{machine_id}/docker/networks/{name}` |
| `GET` | `/api/v1/machines/{machine_id}/docker/projects` |
| `GET` `PUT` | `/api/v1/machines/{machine_id}/docker/projects/{project}/compose` |
| `POST` | `/api/v1/machines/{machine_id}/docker/projects/{project}/{action}` |
| `POST` | `/api/v1/machines/{machine_id}/docker/prune` |
| `GET` `POST` | `/api/v1/machines/{machine_id}/docker/stacks` |
| `GET` `PUT` `DELETE` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}` |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/deploy` |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/sync` |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/webhook` |
| `POST` | `/api/v1/machines/{machine_id}/docker/update` |
| `GET` | `/api/v1/machines/{machine_id}/docker/volumes` |
| `GET` `DELETE` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files` |
| `GET` `PUT` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files/content` |
| `POST` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files/mkdir` |

### Machine groups and update batches

| Methods | Path |
|---|---|
| `GET` `POST` | `/api/v1/machine-groups` |
| `POST` | `/api/v1/machine-groups/all/check-updates` |
| `POST` | `/api/v1/machine-groups/all/power` |
| `POST` | `/api/v1/machine-groups/all/updates` |
| `GET` | `/api/v1/machine-groups/batches` |
| `GET` | `/api/v1/machine-groups/batches/{batch_id}` |
| `POST` | `/api/v1/machine-groups/batches/{batch_id}/retry` |
| `GET` `PUT` `DELETE` | `/api/v1/machine-groups/{group_id}` |
| `POST` | `/api/v1/machine-groups/{group_id}/check-updates` |
| `POST` | `/api/v1/machine-groups/{group_id}/machines` |
| `DELETE` | `/api/v1/machine-groups/{group_id}/machines/{machine_id}` |
| `GET` | `/api/v1/machine-groups/{group_id}/members` |
| `POST` | `/api/v1/machine-groups/{group_id}/power` |
| `POST` | `/api/v1/machine-groups/{group_id}/updates` |

### Checks and the status page

| Methods | Path |
|---|---|
| `GET` `POST` | `/api/v1/checks` |
| `GET` | `/api/v1/checks/sla` |
| `PUT` `DELETE` | `/api/v1/checks/{check_id}` |
| `POST` `DELETE` | `/api/v1/checks/{check_id}/acknowledge` |
| `GET` | `/api/v1/checks/{check_id}/history` |
| `POST` | `/api/v1/checks/{check_id}/push-token` |
| `POST` | `/api/v1/checks/{check_id}/run` |
| `GET` `PUT` | `/api/v1/status-page` |

### Scheduling

| Methods | Path |
|---|---|
| `GET` `POST` | `/api/v1/scheduling` |
| `GET` | `/api/v1/scheduling/calendar` |
| `GET` | `/api/v1/scheduling/config/export` |
| `POST` | `/api/v1/scheduling/config/import` |
| `GET` | `/api/v1/scheduling/cron-preview` |
| `GET` `PUT` `DELETE` | `/api/v1/scheduling/{task_id}` |
| `POST` | `/api/v1/scheduling/{task_id}/disable` |
| `POST` | `/api/v1/scheduling/{task_id}/enable` |
| `POST` | `/api/v1/scheduling/{task_id}/run-now` |
| `GET` | `/api/v1/scheduling/{task_id}/runs` |

### Runbooks

| Methods | Path |
|---|---|
| `GET` `POST` | `/api/v1/runbooks` |
| `GET` | `/api/v1/runbooks/runs/{batch_id}` |
| `GET` `PUT` `DELETE` | `/api/v1/runbooks/{runbook_id}` |
| `POST` | `/api/v1/runbooks/{runbook_id}/run` |

### Notifications and maintenance windows

| Methods | Path |
|---|---|
| `GET` `POST` | `/api/v1/notifications/custom-templates` |
| `PUT` `DELETE` | `/api/v1/notifications/custom-templates/{template_id}` |
| `GET` | `/api/v1/notifications/history` |
| `GET` `POST` | `/api/v1/notifications/maintenance-windows` |
| `PUT` `DELETE` | `/api/v1/notifications/maintenance-windows/{window_id}` |
| `POST` | `/api/v1/notifications/maintenance-windows/{window_id}/end` |
| `GET` `POST` | `/api/v1/notifications/rules` |
| `POST` | `/api/v1/notifications/rules/import` |
| `GET` `PUT` `DELETE` | `/api/v1/notifications/rules/{rule_id}` |
| `POST` | `/api/v1/notifications/rules/{rule_id}/test` |
| `GET` | `/api/v1/notifications/templates` |
| `PUT` `DELETE` | `/api/v1/notifications/templates/{event_type}` |

### Audit log and terminal recordings

| Methods | Path |
|---|---|
| `GET` | `/api/v1/audit` |
| `GET` | `/api/v1/audit/export` |
| `POST` | `/api/v1/audit/verify` |
| `GET` | `/api/v1/terminal-recordings` |
| `GET` | `/api/v1/terminal-recordings/{recording_id}` |

### Users and roles

| Methods | Path |
|---|---|
| `GET` `POST` | `/api/v1/roles` |
| `GET` | `/api/v1/roles/config/export` |
| `POST` | `/api/v1/roles/config/import` |
| `GET` `PUT` `DELETE` | `/api/v1/roles/{role_id}` |
| `GET` `POST` | `/api/v1/users` |
| `POST` | `/api/v1/users/bulk/activate` |
| `POST` | `/api/v1/users/bulk/deactivate` |
| `POST` | `/api/v1/users/bulk/role` |
| `POST` | `/api/v1/users/bulk/sessions/revoke-all` |
| `GET` `PUT` `DELETE` | `/api/v1/users/{user_id}` |
| `POST` | `/api/v1/users/{user_id}/deactivate` |
| `POST` | `/api/v1/users/{user_id}/reset-password` |
| `POST` | `/api/v1/users/{user_id}/sessions/revoke-all` |
| `GET` `POST` | `/api/v1/users/{user_id}/temporary-permissions` |
| `DELETE` | `/api/v1/users/{user_id}/temporary-permissions/{grant_id}` |

### Your own account

| Methods | Path |
|---|---|
| `GET` | `/api/v1/account` |
| `GET` `PUT` | `/api/v1/account/dashboard-layout` |
| `POST` | `/api/v1/account/locale` |
| `GET` `POST` | `/api/v1/account/saved-audit-views` |
| `DELETE` | `/api/v1/account/saved-audit-views/{view_id}` |
| `GET` `POST` | `/api/v1/account/saved-log-views` |
| `DELETE` | `/api/v1/account/saved-log-views/{view_id}` |
| `GET` `POST` | `/api/v1/account/saved-views` |
| `DELETE` | `/api/v1/account/saved-views/{view_id}` |

### Settings, backup, search and the rest

| Methods | Path |
|---|---|
| `POST` | `/api/inform` |
| `POST` | `/api/v1/backup` |
| `GET` `PUT` | `/api/v1/backup/auto` |
| `GET` `DELETE` | `/api/v1/backup/auto/files/{name}` |
| `POST` | `/api/v1/backup/auto/run` |
| `GET` | `/api/v1/dashboard/fleet-summary` |
| `GET` | `/api/v1/dashboard/trends` |
| `GET` | `/api/v1/fleet` |
| `GET` | `/api/v1/locales` |
| `GET` | `/api/v1/metrics` |
| `GET` | `/api/v1/search` |
| `GET` `PATCH` | `/api/v1/settings` |
| `GET` | `/api/v1/settings/update` |
| `POST` | `/api/v1/settings/update/check` |
| `POST` | `/api/v1/settings/update/upgrade` |
