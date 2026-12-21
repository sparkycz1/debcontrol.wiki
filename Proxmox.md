# 🟧 Proxmox

*What the Proxmox tab shows and does for a Proxmox VE host, a Proxmox Backup Server and a Proxmox Mail Gateway: guests and their actions, which guest is which managed machine, backups per guest, snapshots taken before updates, ZFS and storage.*

## In practice

- A machine that is a Proxmox VE host, a Backup Server or a Mail Gateway
  gets a **Proxmox tab**; its Overview shows a one-line summary that links
  there.
- **Guests**: state, CPU, memory, uptime, when each was last backed up,
  with start / shut down / reboot / stop. A guest that is itself a managed
  machine links to it, and that machine's Overview says where it runs.
- **Backups**: jobs, recent results, and guests no job covers. Mark the
  ones you leave out on purpose so the warning stays meaningful; a rule on
  *age of the stalest guest backup* catches backups that quietly stopped.
- **Snapshots** debcontrol took before updates are listed once they are
  more than a week old - it never deletes them itself.
- **Each guest has its own page** (click its name): rates, IP addresses,
  configuration, disks or mount points, network cards, editable **notes**
  and a **console** into it.
- **How full the node is**: memory and vCPUs given to running guests next
  to what the node has; a warning when guests are given more memory than
  it has. [Map → Capacity](Home#map) does the same for every node and
  says where a new guest fits.
- **Network**: the host's network cards, bonds and bridges with the guests
  on them, drawn as a picture.

## Proxmox VE, Backup Server, Mail Gateway and ZFS

A **Proxmox** tab appears on a Proxmox VE, Backup Server or Mail Gateway
host (a plain ZFS host gets it as **ZFS**); Overview starts with a
one-line summary linking to it, and the OS reads e.g. "Proxmox Backup
Server 3.2.7 (Debian …)". Everything rides on existing round trips
(`app.ssh.proxmox`).

- **VE — every monitoring sample**: ZFS pools (health, use, last scrub,
  errors), every VM/container (state, CPU, memory, uptime, node, tags,
  cores, disk and network counters) and cluster quorum with online nodes.
  The same `pvesh get /cluster/resources` call (0.145.0+, no type filter)
  also gives every node's CPU, memory and uptime and every storage's use
  (`Machine.pve_resources`, `proxmox.parse_resources`). Disk and network
  rates per guest are the difference between two samples
  (`proxmox.with_guest_rates`); a counter that went down (the guest
  restarted) gives no rate rather than a wrong one.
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
- <a id="guest-details"></a>**Guest details — every facts refresh**
  (0.145.0+, `Machine.pve_guest_details`, `proxmox.parse_guest_details`).
  One `sudo -n sh -c` loop over `/etc/pve/qemu-server/*.conf` and
  `/etc/pve/lxc/*.conf` (only the current configuration, not snapshot
  sections, at most 16 KB each and 300 guests) plus the addresses: `lxc-info
  -iH` for a running container (when that answers nothing, Proxmox's own
  `pvesh get /nodes/localhost/lxc/<vmid>/interfaces`, 5 s timeout, 0.162.1+;
  a container that still reports none — stopped, or no answer — shows the
  static `ip=` / `ip6=` of its network cards), and for a VM `qm guest cmd <vmid>
  network-get-interfaces` (5 s timeout) only when its guest agent socket
  exists. Stored per VMID: notes, cores (cores × sockets), memory, OS type,
  start at boot, agent / unprivileged, disks (VM) or root disk and mount
  points with path, size, read-only and backup (CT), network cards
  (bridge, VLAN, MAC, model, firewall, link down) and the usable IP
  addresses (no loopback or link-local).
- <a id="guest-page"></a>**The guest page** (`/machines/{id}/proxmox/guests/{vmid}`,
  `machine.view`): the live numbers from the sample and the details
  above. **Notes** are the guest's Proxmox description, the same text its
  web UI shows; saving (`machine.manage`, CSRF) runs `pvesh set
  /nodes/<node>/<type>/<vmid>/config --description <text>` (or `--delete
  description` when emptied) on the host as a Celery task, audited as
  `machine.guest.notes`. Control characters are dropped and the text is
  capped at 8,192 characters. API `GET`
  `/api/v1/machines/{id}/proxmox/guests/{vmid}` and `PUT
  .../notes` (`{"notes": "..."}`).
- <a id="guest-console"></a>**Guest console** (`action.terminal`): the
  [terminal](Terminal-Logs-and-Runbooks#-interactive-ssh-terminal) opened
  on the host with `pct enter <vmid>` for a container or `qm terminal
  <vmid>` (the VM's serial console; the VM needs a serial port, press
  Ctrl+O to leave) — only for a running guest on that node, never a
  template. Audited as `machine.guest.console.open`/`.close` with the
  VMID, and recorded like any terminal session when recording is on. No
  API, like the terminal itself.
- <a id="capacity"></a>**Capacity** (`app.services.proxmox_capacity`): the tab's cards show
  the memory given to running guests against the node's memory and the
  vCPUs of running guests per core. Running guests given more memory than
  the node has is a **memory over-commit**: a Health warning in the
  Memory category, since they cannot all use what they were given at
  once. Map → Capacity shows every node of every cluster (a cluster is
  counted once, from its newest sample) and, given cores, memory and
  disk, which nodes a new guest fits on (enough cores, memory left
  after the running guests, a storage that holds guest disks with enough
  room), the one with most memory left first. API `GET
  /api/v1/proxmox/capacity?cores=&memory_gb=&disk_gb=`.
- <a id="guests-that-are-managed-machines"></a>**Guests that are managed
  machines** (`app.services.proxmox_guest_links`). The pairing is by name
  first: the guest's name equals
  the machine's name, its discovered hostname, or the first label of
  either, ignoring case — and only when it is unambiguous (one machine
  for the guest, one guest for the machine; a template is never paired).
  A guest left unpaired is then paired by address (0.145.0+): one of its
  IP addresses from the guest details is the address exactly one other
  machine is managed at.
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
`failed_tasks`, `backup_server`, `mail_gateway`, and the VE data,
including `resources` and `guest_details` since 0.145.0).

The tab ends with the host's [network picture](Monitoring#network-picture).
