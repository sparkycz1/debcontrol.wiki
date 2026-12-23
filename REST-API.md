# 🔌 REST API

*Everything the web UI does, for scripts: `/api/v1/...`, authenticated with
a personal token. This page is the overview and the list of endpoints; the
always-current reference with every field is the Swagger UI built into the
app at `/api`.*

## 🚀 Getting started

1. An administrator turns **API access** on for your account
   (Administration -> Users).
2. On **My account** create a token. It is shown once; it can be made
   read-only and limited to machine groups.
3. Send it as a bearer token:

```bash
curl -s https://debcontrol.example.com/api/v1/machines \
  -H "Authorization: Bearer dcpat_..."
```

> [!TIP]
> A **read-only** token limited to the groups a script needs is the safe
> default. How tokens work, what narrows them and when they stop working
> is on [Authentication & RBAC](Authentication-RBAC#per-user-api-tokens-gated-by-a-separate-account-level-flag-inheriting-the-role-live).

## ⚙️ How it behaves

- **The same rules as the web UI.** Every endpoint needs the same
  permission as the page it mirrors, sees only the machines and groups the
  account may see, runs the same code, and writes the same audit entry -
  attributed to the token's owner.
- **A password set by an administrator blocks the API** (0.165.0+): until
  the account changes it in the web UI, its tokens get a 403
  ([why](Authentication-RBAC#a-password-somebody-else-chose)).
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

## 🧪 Examples

```bash
API=https://debcontrol.example.com/api/v1
AUTH="Authorization: Bearer dcpat_..."

# Machines that have security updates waiting
curl -s "$API/machines?status=security" -H "$AUTH"

# Update one machine, with a Proxmox snapshot first where possible
curl -s -X POST "$API/machines/<id>/updates" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"strategy": "full_upgrade", "snapshot_before": true}'

# Update a group: one canary machine first, the rest once it is as healthy as before
curl -s -X POST "$API/machine-groups/<group id>/updates" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"strategy": "full_upgrade", "rollout": "canary", "health_gate": true}'

# Run a runbook on a group and read the result
curl -s -X POST "$API/runbooks/<id>/run" -H "$AUTH" \
  -H "Content-Type: application/json" \
  -d '{"group_id": "<group id>", "values": {"unit": "nginx.service"}}'
curl -s "$API/runbooks/runs/<batch id>" -H "$AUTH"

# Numbers for Prometheus (any token of an account that may view machines)
curl -s https://debcontrol.example.com/api/v1/metrics -H "$AUTH"
```

## What is not in the API, on purpose

> [!NOTE]
> The API covers everything the web UI does except the few things below.
> Each one is either interactive by nature or too risky to automate.

- **SSH key rotation**: human-paced, so a script can't lock debcontrol out
  of every machine at once.
- **Credentials** of LDAP/OIDC, SMTP, syslog, GeoIP and the AI providers,
  with their *Test* buttons, and the fleet-summary schedule.
- **The sign-in network allowlist**: a wrong value would lock out the
  caller.
- **Interactive things**: the terminal (including the shell inside a
  Docker container), live log follow and the AI chat.
- **Impersonation** and the one-time root login of *Fix it*.
- **CSV bulk import** of machines.
- **Restoring a whole-application backup**: it replaces every account and
  token, including the caller's. `POST /api/v1/backup` makes the backup
  itself.

## Interactive docs: Swagger UI at `/api`

`GET /api` serves Swagger UI generated from the live routes (only
`/api/` paths). It needs a logged-in account **with**
`api_access_enabled` — the schema (`/openapi.json`) maps every endpoint,
so it isn't public. Click **Authorize** and paste one of your tokens.

![Swagger UI at /api](images/swagger.png)

Swagger UI is vendored (`swagger-ui-bundle.js` **and**
`swagger-ui-standalone-preset.js`, both required) and booted from
`static/js/swagger-init.js`, because FastAPI's default page uses a CDN
and inline script, which CSP forbids.

## Metrics for Prometheus

`GET /api/v1/metrics` is the fleet's stored state in Prometheus
text format (`app.services.prometheus_metrics`): per machine
reachability, pending and security updates, reboot needed, failed units,
[health](Monitoring#machine-health) (`debcontrol_machine_health`: 0 OK, 1
info, 2 warning, 3 critical) and the newest CPU / memory / fullest-disk / load / temperature reading;
per endpoint check its last result, latency, certificate expiry and domain
expiry (`debcontrol_check_domain_expiry_timestamp_seconds`).
Authenticated like every other API route — a bearer token whose account
has `machine.view`; a read-only token is what a scraper should carry.

```yaml
scrape_configs:
  - job_name: debcontrol
    metrics_path: /api/v1/metrics
    scheme: https
    authorization:
      credentials: <API token>
    static_configs:
      - targets: ["debcontrol.example.com"]
```

Nothing is measured at scrape time: no SSH connection is opened, the
values are the last ones stored (`debcontrol_machine_sample_timestamp_seconds`
says how old). An unknown value is left out rather than reported as 0. A
token scoped to some machine groups gets those machines only, and no
endpoint checks, which belong to the whole instance.

## Endpoints

Generated from the application itself (version 0.122). Open `/api` on your
own instance for parameters, bodies and responses.

### Machines

| Methods | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/hardware-inventory` | Hardware inventory |
| `GET` `POST` | `/api/v1/machines` | List machines · Create machine |
| `POST` | `/api/v1/machines/bulk/check-updates` | Bulk check updates |
| `POST` | `/api/v1/machines/bulk/group` | Bulk assign group |
| `POST` | `/api/v1/machines/bulk/power` | Bulk power action |
| `POST` | `/api/v1/machines/bulk/tags/add` | Bulk add tags |
| `POST` | `/api/v1/machines/bulk/tags/remove` | Bulk remove tags |
| `POST` | `/api/v1/machines/bulk/updates` | Bulk trigger updates |
| `GET` | `/api/v1/machines/compare` | Compare machines |
| `GET` | `/api/v1/machines/config/export` | Export machine config |
| `POST` | `/api/v1/machines/config/import` | Import machine config |
| `GET` | `/api/v1/machines/package-search` | Package search (machine packages, and `images`: packages inside scanned Docker images) |
| `GET` | `/api/v1/machines/pending` | List pending machines |
| `POST` | `/api/v1/machines/pending/{pending_id}/dismiss` | Dismiss pending machine |
| `GET` | `/api/v1/machines/security-updates` | Security updates |
| `GET` `PUT` `DELETE` | `/api/v1/machines/{machine_id}` | Get machine · Update machine · Delete machine |
| `POST` `DELETE` | `/api/v1/machines/{machine_id}/acknowledge` | Acknowledge machine · Clear machine acknowledgement |
| `GET` | `/api/v1/health` | Fleet health: score, counts, unhealthy machines, snoozed problems |
| `GET` | `/api/v1/machines/{machine_id}/health` | Machine health: status, categories, problems, snoozed problems |
| `GET` | `/api/v1/attention` | Everything that needs attention, worst first |
| `GET` | `/api/v1/tasks` | What is running and waiting, what failed, or everything of the last 7 days (`view=active\|failed\|all`, `kind`, `limit`) |
| `POST` | `/api/v1/health/snoozes` | Snooze one problem on every machine that has it |
| `POST` | `/api/v1/machines/{machine_id}/health/snoozes` | Snooze a health problem |
| `DELETE` | `/api/v1/machines/{machine_id}/health/snoozes/{key}` | Clear a snooze |
| `GET` | `/api/v1/machines/{machine_id}/health/usual` | Usual behavior now (`?week=true`: all 168 hours) |
| `GET` `POST` | `/api/v1/tune-ups` | Recent tune-ups · Start a tune-up (`{"target": "machine"\|"group"\|"all", "machine_id", "group_id", "options"}`) |
| `GET` | `/api/v1/tune-ups/{batch_id}` | One tune-up, step by step |
| `POST` | `/api/v1/tune-ups/{batch_id}/cancel` | Stop a tune-up |
| `PUT` | `/api/v1/machines/{machine_id}/asset` | Set machine asset |
| `POST` | `/api/v1/machines/{machine_id}/check-updates` | Check machine updates |
| `POST` | `/api/v1/machines/{machine_id}/containers/{container}/{action}` | Container action |
| `POST` | `/api/v1/machines/{machine_id}/discover-host-key` | Discover host key |
| `POST` | `/api/v1/machines/{machine_id}/fix-readiness-directly` | Fix readiness directly |
| `GET` | `/api/v1/machines/{machine_id}/firewall` | The machine's firewall and Fail2Ban: summary plus everything collected |
| `GET` | `/api/v1/machines/{machine_id}/hardware` | Get machine hardware (also PCIe, USB, IPMI and UPS) |
| `GET` | `/api/v1/machines/{machine_id}/live` | Live cards: CPU, memory, storage, network, temperature |
| `GET` | `/api/v1/machines/{machine_id}/network` | Network interfaces, rates and the newest connectivity reading |
| `GET` | `/api/v1/machines/{machine_id}/network/topology` | The network picture: cards, bonds, bridges, VLANs, guests and Docker with the traffic over each line (`null` without a bridge or bond) |
| `GET` | `/api/v1/machines/{machine_id}/processes` | Top processes now (`sort=cpu|memory`, `limit`; command lines only with `action.terminal`) |
| `GET` | `/api/v1/machines/{machine_id}/processes/{pid}` | One process's detail |
| `POST` | `/api/v1/machines/{machine_id}/processes/{pid}/signal` | Send TERM or KILL (`action.power`, audited) |
| `POST` | `/api/v1/machines/{machine_id}/connectivity-test` | Test connectivity from the machine now |
| `GET` `PUT` | `/api/v1/config-backups/settings` | [Configuration backup](Configuration-Backups) repository and retention (never the password or environment) · change them (`settings.manage`) |
| `POST` | `/api/v1/config-backups/maintenance` | Run the retention (`forget --prune`) and check now (`settings.manage`) |
| `GET` | `/api/v1/config-backups` | Every machine with its newest configuration backup |
| `POST` | `/api/v1/config-backups/run` | Back up `{"machine_ids": [...]}` or `{"all": true}` (`machine.manage`) |
| `GET` `POST` | `/api/v1/machines/{machine_id}/config-backups` | The machine's configuration backups · back it up now (`machine.manage`) |
| `GET` | `/api/v1/machines/{machine_id}/config-backups/snapshots` | Its snapshots in the repository |
| `GET` | `/api/v1/machines/{machine_id}/config-backups/snapshots/{snapshot_id}` | A snapshot's files and the changes since the previous one |
| `GET` | `/api/v1/machines/{machine_id}/config-backups/snapshots/{snapshot_id}/file?path=` | One file (`action.terminal`) |
| `GET` | `/api/v1/machines/{machine_id}/config-backups/snapshots/{snapshot_id}/archive` | The whole snapshot as a tar (`action.terminal`) |
| `POST` | `/api/v1/machines/{machine_id}/config-backups/snapshots/{snapshot_id}/restore` | `{"path"}`: put the file into `~/debcontrol-restore/<snapshot>/` on the machine (`action.terminal`) |
| `GET` | `/api/v1/machines/{machine_id}/logs` | Machine logs |
| `GET` | `/api/v1/machines/{machine_id}/logs/browse` | Machine logs browse |
| `GET` | `/api/v1/machines/{machine_id}/monitoring` | Get machine monitoring |
| `POST` | `/api/v1/machines/{machine_id}/monitoring/refresh` | Refresh monitoring |
| `POST` | `/api/v1/machines/{machine_id}/notes` | Add machine note |
| `DELETE` | `/api/v1/machines/{machine_id}/notes/{note_id}` | Delete machine note |
| `GET` | `/api/v1/machines/{machine_id}/packages` | List machine packages |
| `GET` | `/api/v1/machines/{machine_id}/packages/held` | List machine held packages |
| `GET` | `/api/v1/machines/{machine_id}/packages/{package}/changelog` | Package changelog |
| `POST` `DELETE` | `/api/v1/machines/{machine_id}/packages/{package}/hold` | Hold package · Release package |
| `POST` | `/api/v1/machines/{machine_id}/power` | Machine power |
| `GET` | `/api/v1/machines/{machine_id}/proxmox` | Machine Proxmox (with node `resources` and `guest_details`) |
| `PUT` `DELETE` | `/api/v1/machines/{machine_id}/proxmox/backup-exempt/{vmid}` | Mark backup exempt · Unmark backup exempt |
| `GET` | `/api/v1/machines/{machine_id}/proxmox/guests/{vmid}` | One guest: its live row and its configuration, disks, network cards, IP addresses and notes |
| `PUT` | `/api/v1/machines/{machine_id}/proxmox/guests/{vmid}/notes` | Write the guest's notes (`{"notes": "..."}`, empty deletes them; `machine.manage`) |
| `POST` | `/api/v1/machines/{machine_id}/proxmox/guests/{vmid}/{action}` | Proxmox guest action |
| `POST` | `/api/v1/machines/{machine_id}/recheck-readiness` | Recheck readiness |
| `POST` | `/api/v1/machines/{machine_id}/refresh-facts` | Refresh facts |
| `POST` | `/api/v1/machines/{machine_id}/refresh-packages` | Refresh packages |
| `POST` | `/api/v1/machines/{machine_id}/refresh-services` | Refresh services |
| `POST` | `/api/v1/machines/{machine_id}/run-onboarding` | Run onboarding |
| `POST` `DELETE` | `/api/v1/machines/{machine_id}/ssh-certificate` | Switch to SSH certificates (`{"setup": false}` when set up by hand) · Back to the plain key |
| `POST` `DELETE` | `/api/v1/machines/{machine_id}/host-certificate` | Install or renew a host certificate (502 with the reason on failure) · Remove it |
| `GET` `POST` | `/api/v1/machines/{machine_id}/security-audits` | Machine security audits · Run machine security audit |
| `GET` `POST` `DELETE` | `/api/v1/machines/{machine_id}/security-audits/ok` | Machine security findings ok · Mark security finding ok · Unmark security finding ok |
| `GET` | `/api/v1/machines/{machine_id}/security-audits/{audit_id}/log` | Machine security audit log |
| `GET` | `/api/v1/machines/{machine_id}/services` | List machine services |
| `POST` | `/api/v1/machines/{machine_id}/test-connection` | Test connection |
| `GET` | `/api/v1/machines/{machine_id}/timeline` | Machine timeline |
| `POST` | `/api/v1/machines/{machine_id}/trust-host-key` | Trust host key |
| `GET` | `/api/v1/machines/{machine_id}/update-runs` | List machine update runs |
| `GET` | `/api/v1/machines/{machine_id}/update-runs/{run_id}` | Get machine update run |
| `POST` | `/api/v1/machines/{machine_id}/updates` | Trigger machine update |
| `GET` | `/api/v1/machines/{machine_id}/updates/preview` | Preview machine update |
| `POST` | `/api/v1/machines/{machine_id}/updates/{run_id}/rollback` | Rollback machine update |
| `POST` | `/api/v1/machines/{machine_id}/updates/{run_id}/snapshot-rollback` | Rollback to snapshot |
| `POST` | `/api/v1/machines/{machine_id}/wake` | Wake machine |
| `GET` `PUT` | `/api/v1/machines/{machine_id}/watched-files` | Watched files · Set watched files |
| `GET` | `/api/v1/machines/{machine_id}/watched-files/{file_id}/diff` | Watched file diff |

### Disks

| Methods | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/disks` | List disks (`?risk=low/elevated/high/failing/attention`) |
| `GET` | `/api/v1/disks/{disk_id}` | Get a disk, with its S.M.A.R.T. attributes |
| `GET` | `/api/v1/disks/{disk_id}/events` | A disk's events |
| `GET` | `/api/v1/disks/{disk_id}/samples` | A disk's readings (`?days=`, 1–3650) |
| `POST` | `/api/v1/disks/{disk_id}/self-test` | Start a S.M.A.R.T. self-test (`{"kind": "short"\|"long"}`); the result comes as `tests` of the disk and as an event |

### Docker

| Methods | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/machines/{machine_id}/docker` | Docker overview |
| `GET` `POST` | `/api/v1/machines/{machine_id}/docker/backups` | Docker backups · Docker backup create |
| `GET` | `/api/v1/machines/{machine_id}/docker/backups/export` | Docker backups export |
| `GET` `PUT` `DELETE` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}` | Docker backup · Docker backup save · Docker backup delete |
| `GET` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/export` | Docker backup export |
| `POST` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/restore` | Docker backup restore |
| `POST` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/restore-to` | Docker backup restore to |
| `GET` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/snapshots` | Docker backup snapshots |
| `POST` | `/api/v1/machines/{machine_id}/docker/backups/{backup_id}/{what}` | Docker backup job |
| `POST` | `/api/v1/machines/{machine_id}/docker/check-images` | Check image updates |
| `GET` | `/api/v1/docker/containers` | Every container of the visible fleet (filters `q`, `state`, `group`, `update`, `vulns`, `stack`, `sort`, `desc`, `page`) |
| `POST` | `/api/v1/docker/containers/bulk` | Start / stop / restart / pause / unpause / update / scan / remove / autoheal_on / autoheal_off containers on several machines (`{action, containers: ["<machine id>/<name>"]}`) |
| `POST` | `/api/v1/docker/containers/update-all` | Update every visible container with a newer image (`{ok, queued, errors}`) |
| `GET` | `/api/v1/docker/{stacks,images,volumes,networks,backups,hosts,jobs}` | The other fleet Docker tabs (filters `q`, `group`, `show`, `page`; rows with `key` = `<machine id>/<item_id>`) |
| `POST` | `/api/v1/docker/{stacks,images,backups,hosts}/bulk` | One action on rows of several machines (`{action, items: [key]}`; same permissions as each machine's button) |
| `POST` | `/api/v1/docker/prune` | Clean up on every visible machine (or one `group`), never unused named volumes (`action.updates`) |
| `POST` | `/api/v1/docker/refresh` | Read images, volumes, networks and Compose projects again on every visible machine, in the background (`{queued, machines}`) |
| `GET` `PUT` | `/api/v1/docker/settings` | Docker → Settings: managed `daemon.json` keys, machine groups, defaults for new containers · Replace them |
| `GET` | `/api/v1/docker/settings/machines` | Each machine in scope: differences, restart waiting |
| `POST` | `/api/v1/docker/settings/apply` | Write the `daemon.json` keys on every machine in scope (jobs; no restart) |
| `POST` | `/api/v1/docker/settings/restart` | Restart Docker where a written `daemon.json` waits (not on debcontrol's own machine) |
| `GET` | `/api/v1/docker/vulnerabilities` | Fleet vulnerabilities (critical and high, across the visible machines; `?q=`) |
| `GET` | `/api/v1/docker/vulnerabilities/{vuln_id}` | Fleet vulnerability (where it is, its acceptances) |
| `GET` `POST` | `/api/v1/docker/vulnerability-acceptances` | Acceptances · Accept (`{vuln_id, image, reason, days}`) |
| `DELETE` | `/api/v1/docker/vulnerability-acceptances/{acceptance_id}` | Revoke |
| `GET` `POST` | `/api/v1/docker/registries` | Registry logins · Add one (`{server, username, password, description, scope}`) |
| `GET` `PUT` `DELETE` | `/api/v1/docker/registries/{registry_id}` | Registry login · Change (password omitted keeps it) · Remove |
| `POST` | `/api/v1/docker/registries/{registry_id}/login` | Log every machine in scope in again |
| `GET` `POST` | `/api/v1/docker/variables` | Shared variables · Add one (`{name, value, secret, description, scope}`) |
| `GET` `PUT` `DELETE` | `/api/v1/docker/variables/{variable_id}` | Shared variable · Change (value omitted keeps it) · Remove |
| `POST` | `/api/v1/machines/{machine_id}/docker/containers/bulk` | Docker containers bulk (start / stop / restart / pause / unpause / remove / update / scan / autoheal on or off the selected) |
| `GET` | `/api/v1/machines/{machine_id}/docker/containers/{name}` | Docker container |
| `GET` | `/api/v1/machines/{machine_id}/docker/containers/{name}/compose` | A `docker run` container as a compose file and `.env` (to create a stack that takes it over) |
| `PUT` | `/api/v1/machines/{machine_id}/docker/containers/{name}/autoheal` | Docker container autoheal (`{enabled, max_per_hour}`, `action.power`) |
| `POST` | `/api/v1/machines/{machine_id}/docker/containers/{name}/resources` | Docker container resources (memory, CPUs, restart policy via `docker update`) |
| `POST` | `/api/v1/machines/{machine_id}/docker/containers/{name}/rollback` | Docker container rollback |
| `PUT` | `/api/v1/machines/{machine_id}/docker/containers/{name}/settings` | Docker container settings |
| `POST` | `/api/v1/machines/{machine_id}/docker/containers/{name}/update` | Docker container update |
| `GET` | `/api/v1/machines/{machine_id}/docker/host` | Docker host check (engine setup and findings) and where it stands against Docker → Settings |
| `POST` | `/api/v1/machines/{machine_id}/docker/daemon/apply` | Write Docker → Settings into this machine's `daemon.json` (a job) |
| `POST` | `/api/v1/machines/{machine_id}/docker/daemon/restart` | Restart Docker so it reads `daemon.json` (a job; 409 on debcontrol's own machine) |
| `GET` | `/api/v1/machines/{machine_id}/docker/images` | Docker images |
| `POST` | `/api/v1/machines/{machine_id}/docker/images/pull` | Docker image pull (a job) |
| `POST` | `/api/v1/machines/{machine_id}/docker/images/remove` | Docker image remove (never forced) |
| `POST` | `/api/v1/machines/{machine_id}/docker/images/scan` | Docker images scan |
| `POST` | `/api/v1/machines/{machine_id}/docker/images/tag` | Docker image tag |
| `GET` | `/api/v1/machines/{machine_id}/docker/images/{image_id}` | Docker image (details and layers) |
| `GET` | `/api/v1/machines/{machine_id}/docker/images/{image_id}/sbom` | The image's packages as CycloneDX 1.6 JSON |
| `GET` | `/api/v1/machines/{machine_id}/docker/images/{image_id}/vulnerabilities` | Docker image vulnerabilities |
| `GET` | `/api/v1/machines/{machine_id}/docker/jobs` | Docker jobs |
| `GET` | `/api/v1/machines/{machine_id}/docker/jobs/{job_id}` | Docker job |
| `POST` | `/api/v1/machines/{machine_id}/docker/jobs/{job_id}/cancel` | Docker job cancel |
| `GET` | `/api/v1/machines/{machine_id}/docker/networks` | Docker networks |
| `GET` | `/api/v1/machines/{machine_id}/docker/networks/{name}` | Docker network |
| `GET` | `/api/v1/machines/{machine_id}/docker/projects` | Docker projects |
| `GET` `PUT` | `/api/v1/machines/{machine_id}/docker/projects/{project}/compose` | Docker project compose · Docker project compose save |
| `POST` | `/api/v1/machines/{machine_id}/docker/projects/{project}/adopt` | Adopt a Compose project as a stack |
| `POST` | `/api/v1/machines/{machine_id}/docker/projects/{project}/{action}` | Docker project action |
| `POST` | `/api/v1/machines/{machine_id}/docker/prune` | Docker prune |
| `GET` `POST` | `/api/v1/machines/{machine_id}/docker/stacks` | Docker stacks · Docker stack create |
| `GET` `PUT` `DELETE` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}` | Docker stack · Docker stack save · Docker stack delete |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/deploy` | Docker stack deploy |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/check` | Docker stack check |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/drift` | Docker stack drift check |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/transfer` | Move or clone the stack to another machine, with its data (a job on the target) |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/import` | Take a stack's files over from the machine |
| `GET` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/versions` | Docker stack versions |
| `GET` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/versions/{version_id}` | Docker stack version |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/versions/{version_id}/rollback` | Docker stack rollback |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/sync` | Docker stack sync |
| `POST` | `/api/v1/machines/{machine_id}/docker/stacks/{stack_id}/webhook` | Docker stack webhook |
| `POST` | `/api/v1/machines/{machine_id}/docker/update` | Docker update many |
| `GET` | `/api/v1/machines/{machine_id}/docker/volumes` | Docker volumes |
| `GET` `DELETE` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files` | Docker files list · Docker file delete |
| `GET` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files/archive` | Docker folder archive |
| `GET` `PUT` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files/content` | Docker file read · Docker file write |
| `POST` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files/mkdir` | Docker file mkdir |
| `POST` | `/api/v1/machines/{machine_id}/docker/{kind}/{name}/files/upload` | Docker files upload |

### Machine groups and update batches

| Methods | Path | What it does |
|---|---|---|
| `GET` `POST` | `/api/v1/machine-groups` | List machine groups · Create machine group |
| `POST` | `/api/v1/machine-groups/all/check-updates` | Trigger all check updates |
| `POST` | `/api/v1/machine-groups/all/power` | All power action |
| `POST` | `/api/v1/machine-groups/all/updates` | Trigger all machines update |
| `GET` | `/api/v1/machine-groups/batches` | Update batch list |
| `GET` | `/api/v1/machine-groups/batches/{batch_id}` | Update batch detail |
| `POST` | `/api/v1/machine-groups/batches/{batch_id}/retry` | Retry update batch |
| `GET` `PUT` `DELETE` | `/api/v1/machine-groups/{group_id}` | Get machine group · Update machine group · Delete machine group |
| `POST` | `/api/v1/machine-groups/{group_id}/check-updates` | Trigger group check updates |
| `POST` | `/api/v1/machine-groups/{group_id}/machines` | Add machine to group |
| `DELETE` | `/api/v1/machine-groups/{group_id}/machines/{machine_id}` | Remove machine from group |
| `GET` | `/api/v1/machine-groups/{group_id}/members` | List group members |
| `POST` | `/api/v1/machine-groups/{group_id}/power` | Group power action |
| `POST` | `/api/v1/machine-groups/{group_id}/updates` | Trigger group update |

### Checks and the status page

| Methods | Path | What it does |
|---|---|---|
| `GET` `POST` | `/api/v1/checks` | List checks · Create check |
| `GET` | `/api/v1/checks/sla` | Sla report |
| `GET` | `/api/v1/checks/uptime` | Every check's uptime on each of the last 30 days |
| `PUT` `DELETE` | `/api/v1/checks/{check_id}` | Update check · Delete check |
| `POST` `DELETE` | `/api/v1/checks/{check_id}/acknowledge` | Acknowledge check · Clear check acknowledgement |
| `GET` | `/api/v1/checks/{check_id}/history` | Check history |
| `POST` | `/api/v1/checks/{check_id}/push-token` | Rotate push token |
| `POST` | `/api/v1/checks/{check_id}/run` | Run check |
| `GET` `PUT` | `/api/v1/status-page` | Get status page · Set status page |

### Scheduling

| Methods | Path | What it does |
|---|---|---|
| `GET` `POST` | `/api/v1/scheduling` | List scheduled tasks · Create scheduled task |
| `GET` | `/api/v1/scheduling/calendar` | Scheduling calendar |
| `GET` | `/api/v1/scheduling/config/export` | Export scheduling config |
| `POST` | `/api/v1/scheduling/config/import` | Import scheduling config |
| `GET` | `/api/v1/scheduling/cron-preview` | Cron preview |
| `GET` `PUT` `DELETE` | `/api/v1/scheduling/{task_id}` | Get scheduled task · Update scheduled task · Delete scheduled task |
| `POST` | `/api/v1/scheduling/{task_id}/disable` | Disable scheduled task |
| `POST` | `/api/v1/scheduling/{task_id}/enable` | Enable scheduled task |
| `POST` | `/api/v1/scheduling/{task_id}/run-now` | Run scheduled task now |
| `GET` | `/api/v1/scheduling/{task_id}/runs` | List scheduled task runs |

### Runbooks

| Methods | Path | What it does |
|---|---|---|
| `GET` `POST` | `/api/v1/runbooks` | List runbooks · Create runbook |
| `GET` | `/api/v1/runbooks/runs/{batch_id}` | Runbook batch |
| `GET` `PUT` `DELETE` | `/api/v1/runbooks/{runbook_id}` | Get runbook · Update runbook · Delete runbook |
| `POST` | `/api/v1/runbooks/{runbook_id}/run` | Run runbook |

### Notifications and maintenance windows

| Methods | Path | What it does |
|---|---|---|
| `GET` `POST` | `/api/v1/notifications/custom-templates` | List custom templates · Create custom template |
| `PUT` `DELETE` | `/api/v1/notifications/custom-templates/{template_id}` | Update custom template · Delete custom template |
| `GET` | `/api/v1/notifications/history` | Notification history |
| `GET` `POST` | `/api/v1/notifications/maintenance-windows` | List maintenance windows · Create maintenance window |
| `PUT` `DELETE` | `/api/v1/notifications/maintenance-windows/{window_id}` | Update maintenance window · Delete maintenance window |
| `POST` | `/api/v1/notifications/maintenance-windows/{window_id}/end` | End maintenance window |
| `GET` `POST` | `/api/v1/notifications/rules` | List rules · Create rule |
| `POST` | `/api/v1/notifications/rules/import` | Import rules |
| `GET` `PUT` `DELETE` | `/api/v1/notifications/rules/{rule_id}` | Get rule · Update rule · Delete rule |
| `POST` | `/api/v1/notifications/rules/{rule_id}/test` | Test rule |
| `GET` | `/api/v1/notifications/templates` | List templates |
| `PUT` `DELETE` | `/api/v1/notifications/templates/{event_type}` | Update template · Reset template |

### Audit log and terminal recordings

| Methods | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/audit` | List audit log |
| `GET` | `/api/v1/audit/export` | Export audit log |
| `POST` | `/api/v1/audit/verify` | Verify audit chain |
| `GET` | `/api/v1/terminal-recordings` | List terminal recordings |
| `GET` | `/api/v1/terminal-recordings/{recording_id}` | Get terminal recording |

### Users and roles

| Methods | Path | What it does |
|---|---|---|
| `GET` `POST` | `/api/v1/roles` | List roles · Create role |
| `GET` | `/api/v1/roles/config/export` | Export role config |
| `POST` | `/api/v1/roles/config/import` | Import role config |
| `GET` `PUT` `DELETE` | `/api/v1/roles/{role_id}` | Get role · Update role · Delete role |
| `GET` `POST` | `/api/v1/users` | List users · Create user |
| `POST` | `/api/v1/users/bulk/activate` | Bulk activate users |
| `POST` | `/api/v1/users/bulk/deactivate` | Bulk deactivate users |
| `POST` | `/api/v1/users/bulk/role` | Bulk set role |
| `POST` | `/api/v1/users/bulk/sessions/revoke-all` | Bulk revoke user sessions |
| `GET` `PUT` `DELETE` | `/api/v1/users/{user_id}` | Get user · Update user · Delete user |
| `POST` | `/api/v1/users/{user_id}/deactivate` | Deactivate user |
| `POST` | `/api/v1/users/{user_id}/reset-password` | Reset password |
| `POST` | `/api/v1/users/{user_id}/sessions/revoke-all` | Revoke user sessions |
| `GET` `POST` | `/api/v1/users/{user_id}/temporary-permissions` | List temporary permissions · Grant temporary permission |
| `DELETE` | `/api/v1/users/{user_id}/temporary-permissions/{grant_id}` | Revoke temporary permission |

### Your own account

| Methods | Path | What it does |
|---|---|---|
| `GET` | `/api/v1/account` | Get account |
| `GET` `PUT` | `/api/v1/account/dashboard-layout` | Get dashboard layout · Set dashboard layout |
| `POST` | `/api/v1/account/locale` | Update own locale |
| `POST` | `/api/v1/account/network-units` | Network rates in `bytes` or `bits` per second |
| `GET` `POST` | `/api/v1/account/saved-audit-views` | List saved audit views · Create saved audit view |
| `DELETE` | `/api/v1/account/saved-audit-views/{view_id}` | Delete saved audit view |
| `GET` `POST` | `/api/v1/account/saved-log-views` | List saved log views · Create saved log view |
| `DELETE` | `/api/v1/account/saved-log-views/{view_id}` | Delete saved log view |
| `GET` `POST` | `/api/v1/account/saved-views` | List saved views · Create saved view |
| `DELETE` | `/api/v1/account/saved-views/{view_id}` | Delete saved view |

### Settings, backup, search and the rest

| Methods | Path | What it does |
|---|---|---|
| `POST` | `/api/inform` | Inform |
| `POST` | `/api/mcp` | Read-only access for AI clients over MCP; 404 until turned on ([External AI](AI-Assistant#-external-ai-mcp)) |
| `POST` | `/api/v1/backup` | Full backup |
| `GET` `PUT` | `/api/v1/backup/auto` | Get auto backup · Update auto backup |
| `GET` `DELETE` | `/api/v1/backup/auto/files/{name}` | Download stored backup · Delete stored backup |
| `POST` | `/api/v1/backup/auto/run` | Run auto backup |
| `GET` | `/api/v1/dashboard/fleet-summary` | Latest fleet summary |
| `GET` | `/api/v1/dashboard/trends` | Dashboard trends |
| `GET` | `/api/v1/dashboard/widgets` | Dashboard widgets: unusual behavior, busiest machines, latency, web interfaces |
| `GET` | `/api/v1/fleet` | Fleet overview |
| `GET` | `/api/v1/locales` | List locales |
| `GET` | `/api/v1/logs/search` | Search the journals of many machines (`?q=`, `?unit=`, `?priority=`, `?range=` or `?since=&until=`, `?group_id=`, `?machine_id=`, `?machines=`); `action.terminal` |
| `GET` | `/api/v1/map/networks` | Map: machines by IPv4 network with each network's gateway |
| `GET` | `/api/v1/map/where` | Map: what runs where (`?q=`): Proxmox hosts, guests, the machines they are, Docker stacks and web links |
| `GET` | `/api/v1/metrics` | Metrics |
| `POST` | `/api/v1/network-scan` | Find SSH servers in a private network (`{"network": "192.168.1.0/24", "port": 22}`) and whether each is managed; `machine.manage` |
| `GET` | `/api/v1/power` | What each physical machine draws, its kWh and cost per month, and the sums |
| `GET` | `/api/v1/proxmox/capacity` | Every Proxmox VE node's capacity; with `?cores=&memory_gb=&disk_gb=`, where a new guest fits |
| `GET` | `/api/v1/search` | Search |
| `GET` | `/api/v1/scheduled-jobs` | systemd timers and cron jobs (`?state=problem/failed/missed/running/ok/unknown/off`, `?machine_id=`, `?q=`); a cron job's `command` only with `action.terminal` |
| `GET` | `/api/v1/security/accounts` | Accounts of each machine: sudo, password state, SSH keys (`?machine_id=`) |
| `GET` | `/api/v1/security/failed-logins` | Failed SSH logins per machine (`?days=`, `?machine_id=`) |
| `GET` | `/api/v1/security/logins` | SSH logins, newest first (`?days=`, `?machine_id=`, `?q=`, `?new=`, `?limit=`) |
| `GET` | `/api/v1/security/ssh-keys` | Every SSH key and the accounts it opens (`?machine_id=`) |
| `GET` | `/api/v1/security/ssh-keys/removals` | How key removals went (`?fingerprint=`) |
| `POST` | `/api/v1/security/ssh-keys/remove` | Take a key off machines (`{"fingerprint", "machine_ids"}`; without `machine_ids` everywhere); `action.terminal` |
| `GET` | `/api/v1/security-audits` | Security audits |
| `GET` | `/api/v1/security/firewall` | Every machine's firewall and Fail2Ban summary and the newest bans |
| `GET` `PATCH` | `/api/v1/settings` | Get settings · Update settings |
| `POST` `DELETE` | `/api/v1/settings/ssh-ca` | Create the SSH certificate authority · Remove it (409 while a machine uses it or has a host certificate from it) |
| `GET` | `/api/v1/settings/update` | Get app update |
| `POST` | `/api/v1/settings/update/check` | Check app update |
| `POST` | `/api/v1/settings/update/upgrade` | Upgrade app |
