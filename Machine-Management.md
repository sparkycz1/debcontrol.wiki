# 🖥️ Machine Management

*Everything about a machine once it is added. This page is the map: each topic has its own page, and what concerns the list of machines itself is below. See [Architecture](Architecture) for how the pieces fit together.*

## In practice

- **Machines** lists the fleet as a table, a list or cards. Filter by
  status, group or tag, save the filter as a view, tick machines to act
  on several at once.
- **A machine's page** has one tab per job: Overview, Monitoring, Docker,
  Updates, Security, Terminal, Logs, History and Settings. A tab you have
  no permission for isn't shown.
- **Add a machine** with *Add machine*, then confirm its SSH host key on
  the Overview. Nothing connects before that.
- **Quick actions** (0.164.0+) sit in the header of every tab: Terminal,
  Tune-up, Update, and a Power menu with reboot and shutdown (which still
  ask for the machine's name). Each needs its own permission and a
  confirmed host key.

![The machine list](images/machines.png)

| Cards view | One machine's Overview |
|---|---|
| ![Machine cards](images/machines-cards.png) | ![Machine overview](images/machine-overview.png) |

## Where to find what

| Page | Covers |
|---|---|
| [🔑 Access and Trust](Access-and-Trust) | Pinned SSH host keys, the shared SSH identity, secrets at rest, self-registration, the readiness check |
| [⬆️ Updates](Updates) | Update strategies, preview, batches and retry, rollback, a Proxmox snapshot first, held packages, security updates and CVEs |
| [📦 Inventory](Inventory) | Facts, configuration drift, watched files, hardware and warranties, packages and services, export and import, notes and History |
| [📈 Monitoring](Monitoring) | Charts and history, sensors and S.M.A.R.T., how Docker containers and image versions are read, Dashboard cards, live updates |
| [🐳 Docker](Docker) | The Docker tab: containers and their charts, updates and rollback, vulnerability scans, Compose stacks and GitOps, container shell and files, clean-up, restic backups |
| [🟧 Proxmox](Proxmox) | Guests and guest actions, guests that are managed machines, backups per guest, snapshots, ZFS, Backup Server, Mail Gateway |
| [🛡️ Security Audit](Security-Audit) | Lynis and the vps-audit checks, the hardening index, how to fix each finding, findings marked OK |
| [🔐 Checks and Status Page](Checks-and-Status-Page) | HTTP, TLS, ping, TCP, DNS, SMTP, SSH and push checks, SLA report, checks run from a machine, the public status page |
| [🖥️ Terminal, Logs and Runbooks](Terminal-Logs-and-Runbooks) | The browser terminal and its recording, journal and log files, runbooks |
| [⏱️ Scheduling and Power](Scheduling-and-Power) | Scheduled tasks, the calendar, maintenance windows, reboot and shutdown, Wake-on-LAN |

## Machine list

### Tags, filters and saved views

- **Tags**: any number per machine, independent of the single group;
  normalized (lowercase, trimmed, ≤ 64 chars), created on first use and
  deleted when unused (`app.services.machine_tags`). The search box also
  matches tags; `?tag=a&tag=b&tag_mode=and|or` filters by several.
- **Filters**: status (offline, updates, security, reboot, configuration
  changed, host key unconfirmed, health warning or critical - see
  [Machine health](Monitoring#machine-health)) and group — the same on
  `GET /api/v1/machines?status=&group=` (ordered by name; `limit`/`offset`
  page through a large fleet) and the CSV inventory.
- **Saved views**: per account, only known parameters are stored
  (`build_query_string`). REST `GET/POST /api/v1/account/saved-views`.
- **Display modes**: Table / List / Cards (a per-browser cookie). Table
  (0.166.0+) and Cards show how busy each machine is: CPU, memory and its
  fullest filesystem from the newest sample (one query for the page,
  `app.services.fleet_overview.latest_loads`), yellow from 75 %, red from
  90 %; an offline machine shows none. A host key is mentioned only when it
  needs you: not confirmed yet, or changed. On a phone
  the Table draws each row as a card by itself (`.machine-table` in
  `style.css`, CSS only — the same markup, no second view).

### Bulk actions

Selected machines can be updated, checked for updates (a notice says on how
many it started), rebooted or shut down through the same `machine_actions` functions as groups (power needs
the typed phrase `SELECTED MACHINES`). **Move to group** (`machine.manage`)
respects the account's scope and is audited as `machines.bulk.group.assign`.
Bulk tag add/remove is API-only (`POST /api/v1/machines/bulk/tags/{add,remove}`).
Client-submitted ids outside the account's scope are silently dropped.

## Finding machines in the network

**Machines → More → Find in the network** (`/machines/discover`, 0.168.0+,
`machine.manage`) tries the SSH port on every address of one network and
lists where a server answers. Those debcontrol doesn't manage yet have an
**Add** button that opens the new machine form filled in.

- Only private IPv4 networks (and 100.64.0.0/10, used by overlay networks),
  at most a /22 (1,024 addresses) at a time. The networks your machines are
  in are offered.
- It reads the server's greeting and the DNS name. It signs in nowhere and
  stores nothing. The debcontrol server itself must reach the network.
- A machine with several addresses is recognized by the addresses in its
  facts. One that you manage but the account may not see is marked as
  managed, without its name.
- Audited as `network.scan`. REST: `POST /api/v1/network-scan`.

> [!NOTE]
> An intrusion detection system may report the scan, since that is what it is.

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

## Supported distributions

Debian and its derivatives, plus Proxmox VE/Backup Server/Mail Gateway,
for as long as each is supported upstream. Commands use stock or standard
optional tooling; missing tools degrade to "unknown", never an error.
