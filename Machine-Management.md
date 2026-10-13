# 🖥️ Machine Management

*Everything about a managed machine once it's added: host keys, secrets,
updates, facts, monitoring, Proxmox, Docker, checks, logs, live updates,
tags, bulk actions, power, the terminal and scheduling. See
[Architecture](Architecture) for the rest (auth/RBAC, audit log,
notifications, HTTP hardening).*

## Access and trust

### 🔑 SSH host key pinning

See [SSH Host Key Verification](SSH-Host-Key-Verification). Nothing
connects to a machine whose host-key fingerprint a human hasn't
confirmed, and a later mismatch hard-fails instead of reconnecting.

### Secrets at rest

Machine passwords, the app's SSH private key, TOTP secrets and every
third-party credential (AI providers, LDAP/OIDC, SMTP, push tokens) are
encrypted in Postgres with **AES-256-GCM** (`app.core.security`), keyed by
`ENCRYPTION_KEY`, which lives only in the environment. This protects
against a database-only leak (a backup, a replica); it doesn't replace
authentication.

### FIPS alignment

debcontrol isn't FIPS-*certified* — that needs a NIST-validated crypto
module, a build/deployment choice (base image, OpenSSL build). It only
uses FIPS-approved algorithms, so certification is a module swap:

- secrets: AES-256-GCM (legacy Fernet values still decrypt;
  `scripts/reencrypt_secrets.py` upgrades them);
- signed tickets (pending TOTP, WebAuthn challenge): HMAC-SHA-256;
- session tokens and host-key fingerprints: SHA-256;
- SSH to machines: NIST-curve ECDH or ≥2048-bit DH with SHA-2,
  AES-GCM/CTR, HMAC-SHA-2 — not applied to host-key discovery or the
  accepted host-key algorithm (the key is pinned by fingerprint);
- TOTP and WebAuthn use approved algorithms already.

**One deliberate exception: Argon2id** for password hashing. SP 800-132
only approves PBKDF2, but Argon2id is memory-hard and far more
GPU-resistant — a real security gain kept over the checkbox.

### One shared SSH identity, not one key per machine

debcontrol generates one ed25519 keypair and uses it wherever "SSH key" is
the auth method; the private half is only decrypted in memory. The public
half is on **Settings**. Per-machine passwords remain a fallback.

**Rotation** is staged so the app is never locked out: *Generate
replacement key* creates a pending key; *Push pending key to all machines*
appends it to every pinned SSH-key machine's `authorized_keys` using the
current key; *Activate* swaps it in; *Discard pending key* throws it away.
Web-only on purpose.

### Self-registration is not the same as trust

`POST /api/inform` (bearer `INFORM_TOKEN`, for a first-boot/cloud-init
script — see [Machine Requirements](Machine-Requirements)) only
creates a `PendingMachine` for a human to review. Turning it into a
`Machine` still goes through the add form and host-key confirmation.
`ansible/debcontrol-onboard.yml` prepares the account, key and sudoers
first and makes the same call — see [Ansible Onboarding](Ansible-Onboarding).

### Post-onboarding readiness check

**Settings** shows a banner when `app.ssh.readiness` finds something
missing (ncurses-term, scoped `sudo -n` for apt/shutdown/dmidecode,
flatpak/snap). It runs after host-key confirmation, after onboarding, on
demand and on the facts cadence, so a grant removed later is caught too.
A `root` account never lacks sudo; only ncurses-term can be missing, and
*Install now* fixes it. For a non-root machine the banner shows the exact
sudoers line (the same `app.ssh.onboarding.SUDO_COMMANDS` list onboarding
writes), and *Fix it* can apply it with a one-time root login that is
never stored.

## Updates

### System updates

`apt-get update` → the chosen strategy → `autoremove` → `autoclean`, plus
flatpak/snap when installed (**Machines → a machine → Updates**, a group,
or *All machines*; `action.updates`).

- **Strategies**: `full_upgrade` (default, what Proxmox recommends),
  `upgrade` (never removes/installs — such updates are held back),
  `security` (only packages from a `*-security` suite). `dist_upgrade` is
  still accepted as an alias.
- **Timeout**: `AppSettings.update_timeout_seconds` (Settings → Checks &
  retention, default 30 min).
- Cleanup always runs (`;`-chained); the upgrade's exit status decides
  success. Everything runs through `sudo -n`, so a missing grant fails
  fast instead of hanging.
- Every run is a `MachineUpdateRun` row (status, output, timestamps);
  runs triggered together share a `batch_id`. Group/fleet triggers create
  every row and enqueue one task per machine, then return.
  **Update batches** (`/machine-groups/batches`, `app.services.update_batches`)
  lists the newest 50 batches of more than one machine with their counts
  (done / running / waiting / failed), found with two grouped queries
  whatever the number of batches. A batch's page shows the same counts
  and its machines in name order. A run's own page leads back to its
  batch and carries a strip of the batch's other machines, so a batch can
  be walked through run by run. API: `GET /api/v1/machine-groups/batches`
  and `/batches/{id}`. A scoped account sees and counts only its own
  machines. Once a batch is over, **Run again where it failed**
  (`update_batches.retry_failed`, `action.updates`) starts a new batch on
  the failed machines with the same strategy and reboot choice — rolling
  again if the first one was. Audited as `update_batch.retry`; API `POST
  /api/v1/machine-groups/batches/{id}/retry` (409 while it is still
  running or when nothing failed).
- **A Proxmox snapshot first** (`app.services.update_snapshots`,
  `app.ssh.proxmox_snapshots`; `MachineUpdateRun.snapshot_before`). An
  option on every update — one machine, a group, *All machines*, the bulk
  bar, the scheduled *System update* (`snapshot: proxmox`) and
  `snapshot_before` in the API. For a machine that is a
  [recognised guest](#guests-that-are-managed-machines) the Proxmox host
  runs `pvesh create /nodes/<node>/<qemu|lxc>/<vmid>/snapshot --snapname
  debcontrol-<UTC date>-<time>` (disks only) and waits for the task; **if
  that fails the update does not run**. A machine that is not such a
  guest is updated without one (`snapshot_note = not_a_guest`).
  - **Going back is manual**: *Roll back to the snapshot* on the run's
    page, confirmed by typing the machine's name, needs `action.updates`
    and `action.power`, audited as `machine.update.snapshot_rollback`.
    Proxmox rolls the whole guest back (everything since is lost), the
    guest is started again and its facts, packages and pending updates
    are refreshed. API: `POST
    /api/v1/machines/{id}/updates/{run_id}/snapshot-rollback`.
  - **Nothing is deleted automatically.** Each snapshot is noted on the
    host (`Machine.pve_debcontrol_snapshots`) and checked against it at
    the host's facts refresh (`check_debcontrol_snapshots`): gone there,
    forgotten here; a guest whose list cannot be read keeps its entries.
    The Proxmox tab lists the ones older than 7 days.
- **The machine debcontrol runs on goes last** (`app.services.self_host`).
  Updating it can restart Docker and with it the worker running every
  other update of the batch; updating the hypervisor under it takes the
  whole VM down. Detection needs no configuration: a container shares its
  host's kernel, so `/proc/sys/kernel/random/boot_id` reads the same in
  debcontrol's containers as on the host, and every machine reports its
  own with its facts (`Machine.boot_id`). The match is the host; if it is
  a guest of a managed Proxmox host (see
  [guests and machines](#guests-that-are-managed-machines)), that one is
  its hypervisor. A rolling batch orders them last (host, then
  hypervisor). A parallel batch holds their runs back
  (`MachineUpdateRun.hold_order`) and `release_held_runs` starts them one
  after the other once nothing else in the batch is waiting or running —
  claimed with a conditional `UPDATE`, so two runs ending together cannot
  start the same one twice. The machine's Overview, its update preview,
  its power confirmation and every batch form say so beforehand; the API
  reports it as `debcontrol_role` (`host` / `hypervisor`) on
  `GET /api/v1/machines/{id}`. No match (Docker Desktop's hidden VM, an
  unmanaged host, facts not refreshed since the upgrade) means no warning
  and no reordering.
- Output is written every ~2 s and shown in a fixed-height box that
  follows the end while live and keeps your place when you scroll up
  (`static/js/run-output.js`). Scripts poll
  `GET /api/v1/machines/{id}/update-runs/{run_id}`.

**A changed SSH host key is reported** (0.94.0). A pinned machine that
answers with another key is refused, as always (`HostKeyMismatchError`);
the monitoring sample now records what it presented
(`Machine.host_key_changed_fingerprint` / `_at`). The Overview shows a
warning and, in the host key panel, the presented fingerprint with
"Accept the new key" (`machine.manage`, confirmed, audited with the
previous fingerprint); the list and status line get an "SSH key changed"
badge. Nothing is trusted automatically. The report clears when the
pinned key answers again, when a key is trusted, or when the address or
port changes.

**An abandoned run is closed** (0.98.2). A run whose worker stopped
mid-update — typically because debcontrol updated the machine or the
hypervisor it runs on — would stay `running` for ever. Every 10 minutes
`fail_stale_update_runs` marks a run still `running` 15 minutes past
`update_timeout_seconds` as failed, with a message that the machine may
be partly updated, and lets a rolling batch waiting on it stop the usual
way. Audited as `machine_update_runs.reap`.

**A failed update check is kept** (0.93.0): `Machine.updates_check_error`
holds why the last check failed — the last lines `apt-get update` printed,
or the SSH error — until a check succeeds. The machine list shows a red
"check failed" badge and the Updates tab the text itself.

**History tab** leaves out look-ups: viewing or following a log and a
manual "refresh now" are in the audit log but not on the timeline, and a
terminal's open/close pair is one `machine.terminal.session` entry with
its duration, placed where the session began.

**Preview.** *Run update* first shows a dry run (`apt-get -s`): what would
be installed, upgraded and **removed**. Only *Confirm* runs it. The REST
API keeps a direct trigger.

**Rollback.** Each run stores a `dpkg-query` snapshot before upgrading.
`POST /machines/{id}/updates/{run_id}/rollback` (`action.updates`)
creates a new run that re-installs only the packages that changed since
that snapshot, at their old versions (`--allow-downgrades`; the old
`.deb` must still be available). Rolling back a rollback is refused.

**Hold, changelog, reboot hints.**

- *hold* / *release* per package (`apt-mark`), audited as
  `machine.package.hold` / `.unhold`; REST `POST`/`DELETE
  /api/v1/machines/{id}/packages/{name}/hold`.
- *changelog* shows what changed since the installed version, fetched live
  (`GET /api/v1/machines/{id}/packages/{name}/changelog`).
- Kernel, microcode, firmware, `libc6`, `systemd`, `dbus` and Proxmox core
  packages carry a reboot/restart hint. "Reboot required" also counts
  Proxmox kernels and `/run/reboot-required`.

### Checking for updates

*Check for updates now* (and the periodic sweep, on the facts cadence)
runs `apt-get update` + `apt list --upgradable`, plus `flatpak remote-ls
--updates` and `snap refresh --list` when present. The result is stored
per machine as the package list with current and new versions; a failed
check shows "unknown", not a stale number. flatpak/snap counts are
separate fields (`flatpak_upgradable_count`, `snap_upgradable_count`).

### Security updates and the CVEs they fix

Packages from a `*-security` suite are flagged, and for each the **CVE
ids and urgency** are read from `apt-get changelog` *on the machine* — no
CVE database, nothing sent from the server (`app/ssh/security_advisories.py`;
at most 15 new lookups per check, 20 s each).

The Updates tab lists them first with CVE links. **Security → Security
updates** (`/security/updates`, `machine.view`) groups every pending
security update across the visible fleet, most urgent first — REST
`GET /api/v1/machines/security-updates`. Newly pending security updates
fire `machine.security_updates` and appear on the History tab.

## Inventory

### Facts gathered

One unprivileged SSH round trip (`app/ssh/facts.py`) on the facts cadence,
or on demand with Overview's **Refresh now** (`POST
/machines/{id}/refresh-facts`, `machine.manage`): OS and kernel, CPU
architecture and model, uptime, process count, filesystems (`df`), IPv4
addresses, listening TCP ports (`ss -Htln`), admin and login accounts
(from `/etc/group` and `/etc/passwd`, never `getent`), and physical vs.
virtual (`systemd-detect-virt` → `Machine.is_physical`, which gates the
hardware probes).

### Configuration drift

Each facts refresh diffs hostname, OS, kernel, CPU cores, RAM, disks,
mounts, IPs, listening ports and accounts (`app/services/config_drift.py`).
Each difference becomes a `MachineChange` on the **History** tab and one
`machine.config_changed` notification lists them. A previously unknown
value isn't a change, so upgrades don't flood anyone. Not audited (it's a
sweep). **Machines → Status → Configuration changed (7 days)** filters
for it.

### Hardware inventory and warranties

For a machine that is not known to be virtual
(`hardware_inventory.applies`: `is_physical` is not False), the Overview
has a **Hardware** panel and **Machines -> More actions -> Hardware and
warranties** lists them all, soonest warranty end first.

- **From the firmware, with the facts**: vendor and model
  (`/sys/class/dmi/id`), serial number (`dmidecode -s
  system-serial-number` through the existing sudoers rule, falling back
  to the sysfs file). Vendor placeholders are dropped
  (`app.ssh.hardware`); a value read once is kept when a later reading
  fails.
- **Recorded by a person** (`machine.manage`): purchase date, warranty
  end, a note, and a serial that overrides the firmware's. Audited as
  `machine.asset.update`.
- **Never for a virtual machine**: no panel, not listed, the route and
  the API refuse to record a warranty for one.
- Condition field `hardware.warranty_days_left` for notification rules.
- REST: `GET /api/v1/hardware-inventory`, `PUT
  /api/v1/machines/{id}/asset`, `hardware` on `GET /api/v1/machines/{id}`.

### Watched files

Beyond the facts, a machine can have up to 20 **watched files**
(`app.services.watched_files`, `MachineWatchedFile`, the *Watched files*
link on its Overview; `machine.manage` to edit the list).

- Read after every facts refresh (`check_watched_files`, only for
  machines that have any) in one SSH round trip: state plus base64
  content per path. No `sudo` - only files the machine's account can
  read, at most 64 KiB, text only.
- The first reading is the baseline. A later difference is stored (the
  current content and the one before, both encrypted with
  `encrypt_secret`), recorded as a `MachineChange` (`watched_file`, path,
  `+a / -r lines`) and sent through the existing
  `machine.config_changed` event. Neither the History nor a notification
  carries file content.
- The diff (`difflib.unified_diff` of the two stored versions) is shown
  only with `machine.manage`; the list of files and their states with
  `machine.view`.
- Paths are validated (`/` + `[A-Za-z0-9_./@+-]`, no `..`) and
  shell-quoted. Dropping a path deletes what was stored of it.
- REST: `GET`/`PUT /api/v1/machines/{id}/watched-files`,
  `GET .../watched-files/{file_id}/diff`.

### Installed packages and services

- **Packages**: one `MachinePackage` row per package (dpkg, flatpak,
  snap), replaced as a whole on each refresh and after every update run.
  **Security → Package search** (`/security/packages`) finds a package
  across the fleet (up to 500 rows).
- **systemd services**: one `MachineService` row per unit, on the same
  cadence, shown on the Monitoring tab (running and failed by default)
  and at `GET /api/v1/machines/{id}/services`. Running units also carry
  CPU (average since the previous snapshot, and peak) and memory (current
  and peak) from their cgroup accounting; `N/A` when unavailable.

### Export and import

- **Inventory CSV** — *More actions → Export inventory*
  (`GET /machines/inventory.csv`): every machine matching the list's
  filter with status, OS, hardware, updates and timestamps. Audited as
  `machine.inventory_export`. JSON: `GET /api/v1/machines`.
- **Machine/group config** (`app.services.machine_config`, web and API):
  structural only — never secrets or host keys. Password-auth machines
  come back as `ssh_key` and are listed so credentials can be revisited;
  every imported machine starts unpinned. Existing names are skipped,
  existing groups reused.
- **Roles** and **scheduled tasks** export/import the same way (skipping
  existing names; a scheduled task whose target or action doesn't resolve
  is skipped, and import obeys the importer's scope and permissions).

### Runbook, notes and History

- **Runbook** — a Markdown field (up to 20 000 chars) rendered on
  Overview with `mistune` and `escape=True` (raw HTML becomes text,
  `javascript:` links are dropped). Part of config export and the API.
- **History** (`/machines/{id}/history`, `machine.view`) merges notes,
  detected changes, update runs, reachability outages and — for
  `audit.view` accounts — audited actions, newest first (24 h to 1 year,
  up to 300 events). **Notes** need `machine.manage` and are audited
  (`machine.note.add` / `.delete`). *Summarize with AI* (`ai.access`)
  starts an assistant conversation from the visible time line. REST:
  `GET /api/v1/machines/{id}/timeline`, `POST/DELETE
  /api/v1/machines/{id}/notes`.

## Monitoring

### Samples, charts and history

A monitoring sample every `MONITORING_INTERVAL_SECONDS` stores CPU, load,
RAM, disk and network counters and filesystem usage
(`MachineMonitoringSample`, purged by the monitoring retention setting or
a per-machine override). The **Monitoring** tab shows two columns of
charts: CPU, memory, disk usage and I/O, network, load, availability and
connect latency, then Docker, hardware, S.M.A.R.T. and systemd services.

- Charts are server-rendered SVG (`app/web/charts.py`, CSP-safe);
  `static/js/monitoring-chart.js` adds tooltips, legend toggles and table
  filter/sort. A condition-based notification's threshold is drawn as a
  dashed line.
- Virtual network interfaces and secondary sensors start hidden (one click
  away in the legend).
- The period selector offers five presets ending now, plus **Custom
  range** (From/To in the app's time zone). Dragging across any chart
  zooms into that stretch — the page reloads with it as the custom range
  (`?start=&end=`, `monitoring_history.TimeWindow`, at least 5 minutes, at
  most 366 days, never ending in the future). A check's page has the same
  control.
- JSON: `GET /api/v1/machines/{id}/monitoring?range_key=1h|24h|7d|30d|90d`,
  or `?start=&end=` (ISO 8601) for a custom range;
  *Refresh now*: `POST /api/v1/machines/{id}/monitoring/refresh`.

**Availability** comes from the per-minute reachability sweep (a TCP
connect to the SSH port, not ICMP), historized as
`MachineReachabilitySample` — written on success *and* failure, so
outages are visible.

**Disk-full forecast.** Hourly, a least-squares line through each mount's
last 7 days (`app/services/disk_forecast.py`) gives "full in ~N days",
shown on the Disk usage card, in the API (`/hardware`) and usable as the
`monitoring.disk_full_days` notification condition.

### Hardware (bare metal only)

When `is_physical`, each sample also reads: temperatures and fans
(`sensors -j`), S.M.A.R.T. health (`smartctl -H`, needs a sudoers grant),
CPU power (Intel/AMD RAPL counters) and GPUs (NVIDIA via `nvidia-smi`,
AMD/Intel via sysfs — utilization, VRAM, power). Devices appearing or
disappearing are simply reflected in the next sample. Full S.M.A.R.T.
detail (`smartctl -a -j` per disk) is refreshed with facts
(`Machine.smart_devices`). REST: `GET /api/v1/machines/{id}/hardware`.

**Memory on a ZFS host**: the ARC is excluded from *Used* (it's reclaimable)
and stacked separately on the chart; alert thresholds apply to *Used*.

### Keeping the journal quiet

- **Connection reuse** (`app.ssh.pool`): periodic collectors run over one
  cached SSH connection per machine per worker process instead of a new
  login each time. A cached connection is used only if address, account,
  host key and credential still match. Idle ones close after **Settings →
  Checks & retention → Keep SSH connections open** (default 15 min; 0 =
  always log in). Updates, power, the terminal and logs use their own
  connection.
- **No `sudo` for root** (`app.ssh.shell.with_root_shim`): as root,
  `sudo -n …` runs directly, so no sudo/PAM lines per sample.

### Machine cards on the Dashboard

The Dashboard's bottom section (`/fleet` redirects to `/dashboard#fleet`)
shows every visible, active machine as a card: CPU, RAM, fullest
filesystem, hottest sensor, load, uptime, containers, pending (security)
updates, reboot and disk-full flags. The border takes the worst reading's
color (warn 75 %, danger 90 %; temperature 70/85 °C). The tiles above link
to the Machines list filtered by the same status. Refreshed every 60 s,
up to 500 machines. REST: `GET /api/v1/fleet`.

## Proxmox VE, Backup Server, Mail Gateway and ZFS

A **Proxmox** tab appears on a Proxmox VE, Backup Server or Mail Gateway
host (a plain ZFS host gets it as **ZFS**); Overview starts with a
one-line summary linking to it, and the OS reads e.g. "Proxmox Backup
Server 3.2.7 (Debian …)". Everything rides on existing round trips
(`app.ssh.proxmox`).

- **VE — every monitoring sample**: ZFS pools (health, use, last scrub,
  errors), every VM/container (state, CPU, memory, uptime, node, tags) and
  cluster quorum with online nodes.
- **VE — every facts refresh**: version, storages, backup jobs, recent
  vzdump results, guests no backup job covers, recently failed tasks
  (the page shows the last 14 days, `proxmox.recent_failed_tasks`; the
  API returns all Proxmox reported). A template is never listed as not
  backed up: it holds no data of its own.
  A guest left out of backups on purpose (a template, a test VM) can be
  marked "don't warn" on the Proxmox tab: its VMID goes into
  `Machine.pve_backup_exempt`, it moves to a "Deliberately not backed up"
  line and stops counting in the warning and the Overview badge
  (`proxmox.split_not_backed_up`). Only guests Proxmox reports as uncovered
  can be marked; the mark is per machine, so in a cluster it is set on each
  node's page. `machine.manage`; API `PUT`/`DELETE
  /api/v1/machines/{id}/proxmox/backup-exempt/{vmid}`.
- **When each guest was last backed up** (`Machine.pve_guest_backups`,
  `proxmox.parse_guest_backups`). Every facts refresh lists the content of
  each storage of the node that holds backups (PBS storages included) and
  reduces it on the host to one line per guest - VMID, time of the newest
  backup, how many are kept - so thousands of backups cost a few bytes.
  The guest table shows it as *Last backup*; a guest with none that
  should have one is marked. Templates and guests marked as deliberately
  not backed up are not expected to have one. Two condition fields make
  it usable in a rule: `proxmox.oldest_guest_backup_days` and
  `proxmox.guests_without_backup_count`. API: `guest_backups` on
  `GET /api/v1/machines/{id}/proxmox`.
- <a id="guests-that-are-managed-machines"></a>**Guests that are managed
  machines** (`app.services.proxmox_guest_links`). Proxmox does not report
  a guest's address, so the pairing is by name: the guest's name equals
  the machine's name, its discovered hostname, or the first label of
  either, ignoring case — and only when it is unambiguous (one machine
  for the guest, one guest for the machine; a template is never paired).
  In a cluster every node reports the same guests; the node the guest runs
  on is the one named. The guest's row links to its machine, and the
  machine's Overview says "Runs as VM 111 on pve1". API: `runs_on` on
  `GET /api/v1/machines/{id}`, `guest_machines` (VMID → machine id) on
  `GET /api/v1/machines/{id}/proxmox`. Both respect the account's scope.
- **Guest actions** (`action.power`): *start*, or *shut down* / *reboot* /
  *stop* (confirmed) via `pvesh create
  /nodes/<node>/<qemu|lxc>/<vmid>/status/<action>`, with node, type and
  VMID from the latest sample, strictly validated. Audited as
  `machine.guest.<action>`; REST `POST
  /api/v1/machines/{id}/proxmox/guests/{vmid}/{action}`.
- **Backup Server** (facts, `proxmox-backup-debug api get`): datastores
  with usage and estimated full date; GC/verify/sync/prune jobs (failures
  flagged); backup groups with last backup (older than 2 days highlighted);
  recent tasks.
- **Mail Gateway** (facts, `pmgsh`): mail in the last 24 h (in, out, spam,
  viruses, rejects, bounces), the Postfix queue (warning at 50
  deferred/held) and ClamAV signatures.

The tools run through `sudo -n` (a no-op for root); onboarding grants
them. REST: `GET /api/v1/machines/{id}/proxmox` (`product`, `cluster`,
`failed_tasks`, `backup_server`, `mail_gateway`, and the VE data).

## Docker containers

Any machine with a `docker` CLI gets a Docker section in each sample —
plain `docker` (account in the `docker` group) or `sudo -n docker`
(onboarding grants it when Docker is installed; that is root-equivalent,
like the `apt-get` grant). Without access, the tab explains how to grant
it. Stats come from `docker ps -a` / `docker stats`, network bytes from
each container's own `/proc/<pid>/net/dev`. The **All containers** table
shows name, CPU, memory, network rate (needs two samples, so "—" right
after a container starts), ports, image and status — colored by the
healthcheck (hover for it) — plus the actions.

- **Actions** (`action.power`): *Start*, *Stop*, *Restart* per container,
  confirmed; name and action validated before anything runs; audited as
  `machine.container.<action>`. REST
  `POST /api/v1/machines/{id}/containers/{name}/{action}`.
- **Image updates**: daily at 04:30 and on demand (*Check image updates*,
  `machine.manage`), each running image's digest is compared with the
  registry's (`docker buildx imagetools inspect`, nothing pulled). Detection
  only; `docker.image_updates_count` can drive a notification.
  The check also says **which newer version exists**
  (`app.services.image_versions`, `Machine.docker_image_versions`): for a
  version tag, the newest tag of the same series and the newest of all,
  among tags of the same shape (same flavour suffix, same leading "v",
  same number of parts); for an update under the same tag, the version
  the new image declares (`org.opencontainers.image.version`) next to the
  running one. Declared versions are read on the machine. Tags are listed
  by the debcontrol server, anonymously, from the registry's read-only
  API and **only from a fixed list of public registries** (Docker Hub,
  ghcr.io incl. lscr.io, quay.io, gcr.io, registry.k8s.io,
  mcr.microsoft.com) - an image on any other host is never looked up from
  the server, so a machine cannot make it call an address of its choosing.
  No internet on the server only means no version hint. API:
  `docker_image_versions` on `GET /api/v1/machines/{id}/hardware`.

## Comparing two machines

Tick exactly two machines in the list and press **Compare**
(`/machines/compare?a=&b=`, `app.services.machine_compare`). The page
shows what differs: the tracked facts (the same ones configuration drift
watches — hostname, OS, kernel, CPU, RAM, disks, filesystems, addresses,
listening ports, admin and login accounts), installed packages (only on
one, or a different version) and systemd units (only on one, or a
different state).

It reads what each machine reported at its last facts, packages and
services refresh; nothing is run on either. A fact one side has not
reported is not a difference, and when one machine has no package or
service list yet the page says so instead of listing everything as
missing. Each list shows 500 rows; `GET /api/v1/machines/compare` returns
all of them. Both machines must be visible to the account.

## Endpoint checks

**Checks** (`/checks`; `machine.view` to see, `machine.manage` to change or
*Run now*) run from the debcontrol server, independent of machines:

- **HTTP** — GET with redirects; up when the status matches (or < 400) and
  the optional *must contain* / *must not contain* / JSON path assertions
  hold (first 1 MB of the body). https also reports certificate expiry.
- **TLS** — handshake and certificate expiry (verification optional).
- **Ping** (unprivileged ICMP socket), **TCP** (`host:port`), **DNS**
  (`name` or `name@resolver`, optionally an expected address).
- Optional **maximum response time**.

Beat enqueues due checks every minute (interval 30 s–1 day). Each probe is
stored; a check's page shows uptime, average/p95 latency and charts
(`GET /api/v1/checks/{id}/history`). Notifications: `endpoint.down` after 2
consecutive failures, `endpoint.recovered`, `endpoint.cert_expiring`.

**SLA report** (`/checks/sla`, CSV, `GET /api/v1/checks/sla?month=YYYY-MM`):
per check and per visible machine — availability %, estimated downtime,
outages and whether the optional SLA target was met.

REST: `GET/POST /api/v1/checks`, `PUT/DELETE /api/v1/checks/{id}`,
`POST /api/v1/checks/{id}/run`.

### Status page

**Checks -> Status page** (`app.services.status_page`; `machine.manage`)
publishes whether chosen checks and machines are up, for people without
an account. Off by default.

- **Address**: `/status/<token>` (HTML, refreshes every minute) and
  `/status/<token>.json`. The token is 32 random bytes, kept in
  `AppSettings.status_page_token`, compared in constant time and
  replaceable at any time; a wrong link and a page that is off give the
  same 404.
- **Content**: a title and, per chosen item, its name, its state now
  (`EndpointCheck.last_ok` / `Machine.is_reachable`) and the share of the
  last 30 days it was up (one grouped query each over the check results
  and the reachability samples). Nothing else - no address, target, error
  text or version.
- **The one public page.** `/status/` is in the auth middleware's public
  prefixes *and* exempt from the network allowlist, deliberately: a
  status page that the allowlist hides is not one. In exchange it is
  read-only, takes no input but the token, is `noindex` and `no-store`,
  and is rebuilt at most every 30 s (`status_page.cached`).
- Audited as `status_page.update`. REST: `GET`/`PUT /api/v1/status-page`.

### Running a check from a managed machine

A check normally runs from the debcontrol server. With **Run from** set
to a machine (`EndpointCheck.source_machine_id`, 0.96.0) it runs on that
machine instead — for what only it can reach: a service on an internal
network, a port behind a firewall, an internal resolver's answer.

- One shell command over the machine's ordinary SSH connection
  (`app.services.remote_probes`): `curl` for HTTP, `openssl s_client` for
  TLS, `ping`, bash's `/dev/tcp` for TCP, `getent ahosts` or `dig @server`
  for DNS. Nothing is installed, no root is needed. The command prints
  its own exit status and elapsed time, so latency is what the machine
  measured, without the SSH round trip.
- The output is parsed back into the same `ProbeResult` the server-side
  probes return, so assertions, the latency limit, notifications,
  history and the SLA report are shared.
- An unreachable source machine, or a missing tool, is a failed probe
  with a message saying so.
- An HTTP check run from a machine reports no certificate expiry (a TLS
  check does).
- The target is validated when the check is saved and quoted in the
  command. A check can only be pointed at a machine the account can
  see; deleting the machine deletes the checks that ran from it.

## Logs

**Logs** (`action.terminal`, not `machine.view` — reading logs is a higher
trust level) is a live SSH read on every view; nothing is stored, only
that a view happened is audited. Sources: the **journal**, **one file**
under the `LOG_FILE_ALLOWED_PATHS` allowlist (typed or browsed), or **one
Docker container**.

- Journal filters: **priority** (`-p`), **unit** (`-u`), **boot** (`-b 0`
  … `-20`), search, since/until. Lines are colored by their real priority
  (`journalctl -o json`).
- **Hide debcontrol's own sessions** drops the sshd/logind/sudo lines
  debcontrol's own logins cause, matched on journald fields.
- **Saved log views** (per account, offered on every machine); REST
  `GET/POST /api/v1/account/saved-log-views`.
- **Follow live** streams over a WebSocket (`journalctl -f`, `tail -F`,
  `docker logs -f`), authenticated like the terminal, capped at one hour,
  audited as `machine.logs.follow` / `.follow_end`. Web-only.
- REST snapshot: `GET /api/v1/machines/{id}/logs`.

## Live updates: a WebSocket doorbell

Background jobs publish `{"kind": "facts" | "packages" | "services" |
"updates" | "status"}` to a per-machine Redis channel after committing
(`app/services/live_updates.py`); `/machines/{id}/live/ws` relays it
(`machine.view`, same hand-rolled auth as the terminal); `live-updates.js`
turns it into a `live-<kind>` event the htmx panels listen for, and they
re-fetch through their normal permission-checked endpoint. No machine
data is pushed. Panels still poll every 60 s as a fallback. Opt-in
**browser notifications** fire for these events while the tab is in the
background (client-side only, no push service).

The **machine list** listens on one fleet-wide channel
(`/machines/live/ws`, `machine.view`), rung when a machine's update
availability changes and when a machine's reachability actually flips
(not on every reachability tick). The message says only the kind, never
which machine, so it needs no per-machine scope check; `live-fleet.js`
then re-fetches the page and swaps its `#machine-results` block, keeping
ticked checkboxes and the bulk bar — a bulk "Check for updates" fills in
as each machine finishes (bursts coalesced, at most every 5 s).

## Machine list

### Tags, filters and saved views

- **Tags**: any number per machine, independent of the single group;
  normalized (lowercase, trimmed, ≤ 64 chars), created on first use and
  deleted when unused (`app.services.machine_tags`). The search box also
  matches tags; `?tag=a&tag=b&tag_mode=and|or` filters by several.
- **Filters**: status (offline, updates, security, reboot, configuration
  changed, host key unconfirmed) and group — the same on
  `GET /api/v1/machines?status=&group=` (ordered by name; `limit`/`offset`
  page through a large fleet) and the CSV inventory.
- **Saved views**: per account, only known parameters are stored
  (`build_query_string`). REST `GET/POST /api/v1/account/saved-views`.
- **Display modes**: Table / List / Cards (a per-browser cookie). Cards
  show each machine's latest CPU/RAM from one batched query. On a phone
  the Table draws each row as a card by itself (`.machine-table` in
  `style.css`, CSS only — the same markup, no second view).

### Bulk actions

Selected machines can be updated, checked for updates (a notice says on how
many it started), rebooted or shut down through the same `machine_actions` functions as groups (power needs
the typed phrase `SELECTED MACHINES`). **Move to group** (`machine.manage`)
respects the account's scope and is audited as `machines.bulk.group.assign`.
Bulk tag add/remove is API-only (`POST /api/v1/machines/bulk/tags/{add,remove}`).
Client-submitted ids outside the account's scope are silently dropped.

## Power actions

Reboot and shutdown (`action.power`) are fire-and-forget (the connection
may drop mid-command — expected), have no run history (reachability shows
the machine going down and back), need a dedicated confirmation page with
the machine's typed name (`ALL MACHINES` for the fleet), and skip machines
without a pinned host key.

### Waking a machine (Wake-on-LAN)

A machine that is not answering can be woken (`app.services.wake_on_lan`;
`action.power`; audited as `machine.power.wake`).

- **Through a relay.** A magic packet stays inside its network segment and
  debcontrol's container cannot broadcast there, so another managed
  machine sends it: one that is reachable, has a confirmed host key and
  an address in the same subnet as the target. Chosen automatically; no
  relay means the button is not offered.
- **What is sent.** The target's network card addresses come from its
  facts (`Machine.mac_addresses`, real cards only), so it must have been
  seen running once. The relay sends UDP broadcasts to ports 9 and 7 with
  python3, or falls back to `wakeonlan` / `etherwake`. Every argument is
  a validated MAC or IPv4 address.
- **Scheduled.** The `wake` scheduled action does the same for every
  targeted machine that is down; with `shutdown` it makes a planned
  off-and-on.
- REST: `POST /api/v1/machines/{id}/wake`.

## Supported distributions

Debian and its derivatives, plus Proxmox VE/Backup Server/Mail Gateway,
for as long as each is supported upstream. Commands use stock or standard
optional tooling; missing tools degrade to "unknown", never an error.

## 🖥️ Interactive SSH terminal

**Terminal** opens a real shell in the browser — the most powerful
capability in the app:

- its own permission, `action.terminal`, and a pinned host key;
- start and end are audited (`machine.terminal.open` / `.close` with
  duration); keystrokes never are, output only when recording is on (see
  [Recording terminal sessions](#recording-terminal-sessions));
- a WebSocket authenticated by hand (session cookie, permission, scope,
  same-origin check) before `accept()`; hard 2-hour cap;
- AsyncSSH PTY with raw bytes; binary frames for terminal data, JSON text
  frames for `resize` / `error`;
- **xterm.js 6, vendored** (`@xterm/xterm` 6.0.0, `addon-fit` 0.11.0,
  `addon-webgl` 0.19.0). The WebGL renderer keeps ANSI colors working
  under `style-src 'self'` (xterm's DOM renderer injects `<style>`, which
  CSP blocks); if WebGL is unavailable, `xterm-csp.css` supplies those
  rules (only 24-bit color is lost). To upgrade, replace the vendored files
  from the npm tarballs and check the terminal in a real browser for CSP
  errors.
- Not in the REST API.

### Recording terminal sessions

Off by default; turned on in **Settings → Security → Terminal session
recording**. When on, `terminal_ws.py` hands everything the session prints
to a `Recorder` (`app/services/terminal_recording.py`) and saves one
`TerminalRecording` row when the session ends.

- **Output only.** What is typed is never recorded, so a password entered
  at a prompt that does not echo is not there. Anything the session
  prints is — including a secret someone displays. The terminal page says
  the session is recorded before it starts.
- **Format.** asciicast v2 lines (`[seconds, "o", text]`, `"r"` for a
  resize), compressed with zlib and encrypted with `encrypt_secret` into
  `data_encrypted` — so the full backup re-encrypts it like every other
  secret. At most 4 MB of output per session; past that the session
  continues and the recording is marked cut short.
- **Watching.** **Audit → Terminal recordings** lists the sessions and
  replays one in the same vendored xterm.js (`terminal-player.js`: play,
  pause, speed, long pauses shortened to two seconds). It needs
  `audit.view`, not `action.terminal`, and each viewing is audited
  (`terminal.recording.view`). The `.close` audit entry carries the
  `recording_id`.
- **Retention.** Its own setting, 30 days by default, empty for forever;
  `purge_old_terminal_recordings` runs daily and keeps running after
  recording is turned off.
- **REST API.** `GET /api/v1/terminal-recordings` and
  `/api/v1/terminal-recordings/{id}` (with the events), same permission
  and the same audit entry. The switch and the retention are read-only in
  `GET /api/v1/settings`.
- xterm opens with its DOM renderer for a moment before the WebGL addon
  takes over, so a terminal page logs a few blocked `<style>` injections
  in the browser console. That is the CSP working; the browser smoke test
  expects it on the player page only.

## Runbooks

A **runbook** (`app.services.runbooks`, `/runbooks`) is a saved sequence
of one-line shell commands, run in order on a machine as the machine's own
account; a step that exits non-zero stops the rest.

- **Two trust levels on purpose.** Writing or changing a runbook takes
  `action.terminal` - it is writing shell commands. Running one takes
  `runbook.run` only, on machines the account may see. No existing role
  gets `runbook.run` at upgrade.
- **Parameters cannot become commands.** A step may use `{{key}}`; the
  value is checked against `[A-Za-z0-9_.:/@=+,-]{0,200}` *and* put into
  the command with `shlex.quote`. Either alone would do; both are there
  because the person supplying the value is deliberately less trusted
  than the one who wrote the step.
- **Preview, then run.** The preview renders the exact commands and lists
  the machines (ones without a confirmed host key are skipped); nothing
  starts before the confirmation. One `RunbookRun` per machine under a
  shared `batch_id`, one Celery task each (`run_runbook`), output stored
  step by step. The run keeps its rendered commands, so its record
  survives edits and deletion of the runbook.
- Audited as `runbook.create` / `.update` / `.delete` / `.run`.
- REST: `/api/v1/runbooks` (CRUD), `POST /api/v1/runbooks/{id}/run`,
  `GET /api/v1/runbooks/runs/{batch_id}`. Not a scheduled action and not
  an AI tool (yet).

## 🕒 Scheduling

**Scheduling** runs an existing action — system update, update check,
facts refresh, monitoring sample, reboot, shutdown, run command — against
a machine, a group or all machines on a cron expression.

- Actions come from a registry (`register_action()`) wrapping the same
  `machine_actions` functions the buttons use, so a scheduled run and a
  click behave identically.
- A Beat tick every minute runs due tasks with one indexed query on
  `next_run_at`, advanced before the action runs.
- **Calendar** (`/scheduling/calendar?month=YYYY-MM`,
  `app.services.month_calendar`): one month, day by day in the instance's
  `TZ` - each task on the days its cron (read in the task's own zone) is
  due, each maintenance window on the days it covers, each update batch
  on the day it started with its failures. Nothing is stored: runs are
  computed from the expression, a task due more than three times a day is
  one line with the count. Scoped like the lists it draws from (tasks and
  batches by the account's machines, windows by `notification.view`). API:
  `GET /api/v1/scheduling/calendar`.
- **Time zone per task** (IANA name, default the instance `TZ`); tasks
  from before 0.78.0 stay on UTC. The form previews the next 5 runs
  (`GET /api/v1/scheduling/cron-preview?expression=…&timezone=…`).
- **Unattended updates**: *reboot afterwards only if needed* (waits up to
  15 min for SSH to return) and *one machine at a time* (stops at the
  first failure).
- **Maintenance windows**: a task can be limited to machines inside an
  active window, and a window can pause scheduled tasks.
- Reboot/shutdown are schedulable and not re-confirmed when they fire
  (marked ⚠ on the form). No per-run history beyond `last_run_summary` —
  each action keeps its own record.
- A restricted account can't target "All machines" and can only schedule
  within its scope.
