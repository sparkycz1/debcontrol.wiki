# 📦 Inventory

*What debcontrol knows about each machine and how it notices change: the facts it gathers, configuration drift, watched files, hardware and warranties, installed packages and services, export and import, and the notes and History kept per machine.*

## In practice

- **What is this machine?** Its Overview: operating system, kernel,
  hardware, disks, addresses, accounts - refreshed in the background and
  on *Refresh now*.
- **What changed?** The History tab is one time line of configuration
  changes, updates, outages, notes and audited actions. A rule on
  *Machine configuration changed* tells you as it happens.
- **Did someone edit that file?** Overview -> *Watched files*: list the
  paths, and every change shows up with a diff.
- **When does the warranty end?** Machines -> More actions -> *Hardware
  and warranties* (physical machines only).
- **Moving or documenting a fleet**: Machines -> More actions exports the
  inventory as CSV and the configuration as JSON; Backup holds all
  exports and the full backup.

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
mounts, IPs, listening ports and accounts (`app/services/config_drift.py`)
— and, since 0.151.0, the hardware: the CPU model, RAM speed, drives by
model and serial number (a disk swapped for one of the same size counts)
and graphics cards by PCI address (any display-class PCI device). Drives
and cards that could not be read this time (no smartctl, no lspci) are not
reported as removed.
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
  across the fleet (up to 500 rows), and inside the machines' scanned
  Docker images ([Docker](Docker#packages-inside-an-image-sbom)).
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
- **History tab** leaves out look-ups: viewing or following a log and a
  manual "refresh now" are in the audit log but not on the timeline, and a
  terminal's open/close pair is one `machine.terminal.session` entry with
  its duration, placed where the session began.
