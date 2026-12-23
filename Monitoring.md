# 📈 Monitoring

*Machine health in twelve categories with snoozing, the live cards on a machine's Overview, the top processes, connectivity measured from the machine, the numbers and their charts: CPU, memory, disks and network over time, bare-metal sensors, S.M.A.R.T. and GPUs, PCIe and USB devices, IPMI and the UPS, every disk's own history and failure risk, Docker containers and their images, the machine cards on the Dashboard, and how a page refreshes itself when something changes.*

## In practice

- **Health**: every machine gets one verdict (OK, warning, critical) from
  what debcontrol already reads, split into twelve categories. The machine's
  Overview shows it with each problem, **Health** in the menu shows the
  whole fleet; a problem you know about can be snoozed. See
  [Machine health](#machine-health).
- **Live cards** on a machine's Overview: CPU, memory, storage, network
  and temperature right now, with the last hour as a sparkline. Click CPU
  or memory for the top processes (and stop one), the network card to
  test connectivity from the machine. See [Live overview](#live-overview).
- **A machine's Monitoring tab** has the charts. Pick a time range at the
  top or drag across a chart to zoom into that stretch; hover for values.
- **Thresholds** come from notification rules: a rule such as "disk above
  90 %" draws its line into the chart and sends the alert.
- **Docker**: each sample also reads the containers; their table and
  charts are on the machine's own [Docker](Docker) tab, which also says
  when a newer image (and which version) exists.
- **The Dashboard** shows every machine as a card coloured by its worst
  reading, so the one that needs attention stands out.
- **For Prometheus and Grafana**, scrape `GET /api/v1/metrics` - see
  [REST API](REST-API#metrics-for-prometheus).

![A machine's Monitoring tab](images/monitoring.png)

## Monitoring

### Samples, charts and history

A monitoring sample every `MONITORING_INTERVAL_SECONDS` stores CPU, load,
RAM, disk and network counters and filesystem usage
(`MachineMonitoringSample`, purged by the monitoring retention setting or
a per-machine override; on TimescaleDB stored in daily chunks and
compressed after 7 days, see [Architecture](Architecture#timescaledb)). The **Monitoring** tab shows two columns of
charts: CPU, memory, disk usage and I/O, network, load, availability and
connect latency, then hardware, S.M.A.R.T. and systemd services. The
per-container Docker charts are on the [Docker](Docker#containers) tab.

- Charts are server-rendered SVG (`app/web/charts.py`, CSP-safe);
  `static/js/monitoring-chart.js` adds tooltips, legend toggles and table
  filter/sort. A condition-based notification's threshold is drawn as a
  dashed line.
- Reachability (yes or no) is drawn as steps: the line jumps at the check
  that found the change instead of sloping towards it.
- Virtual network interfaces and secondary sensors start hidden (one click
  away in the legend).
- The period selector offers five presets ending now, plus **Custom
  range** (From/To in the app's time zone). Dragging across any chart
  zooms into that stretch — the page reloads with it as the custom range
  (`?start=&end=`, `monitoring_history.TimeWindow`, at least 5 minutes, at
  most 366 days, never ending in the future). A check's page has the same
  control.
- Long ranges: a chart reads at most 2,000 samples per series (20,000
  before 0.152.0, which made a 7-day view take seconds for the same
  150-point chart). A window
  holding more (7/30/90 days, a short sampling interval) keeps every n-th
  sample plus the newest, evenly across the whole window
  (`monitoring_history.load_spread_rows`), so the chart always reaches
  today. Rates are computed between the kept samples, so they stay right.
  `sample_count` in the API is the number of samples in the window;
  `truncated` is always `false` since 0.126.2 (kept for compatibility).
- Gone items (0.152.0+): a sensor, disk, network interface, mount, GPU or
  container that no sample of the last 15 minutes reported is not drawn
  any more (`monitoring_history.CURRENT_WINDOW`), so a swapped graphics
  card or a deleted container disappears at once. A day after it was last
  seen its entries are deleted from every stored sample too (Beat task
  `purge_vanished_monitoring_series`, 03:25, one task per machine;
  `Machine.monitoring_series_seen` remembers when each item was last seen,
  built from history by the first run). A stopped container that Docker
  still lists keeps its history. "A day" counts from the machine's newest
  sample, not from now (0.153.1+): a machine that is off, or whose
  sampling keeps failing, loses nothing of its history meanwhile. Systemd services need nothing of this:
  their list is a snapshot replaced on every refresh.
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

### Connectivity from the machine

Each sample also measures the network from the machine itself
(`app/ssh/connectivity.py`, 0.142.0+): ping to its default gateway and to
an internet target (average round trip and loss), how long one DNS lookup
through its own resolver takes, and whether its clock is synchronised
(systemd) and how far off it is (chrony or systemd-timesyncd). It runs in
the background while the CPU probe sleeps, so a sample takes no longer.
It tells apart a problem on the host, on its local network and upstream:
a gateway that answers while the internet target doesn't is an outage
beyond the machine.

- No root needed: `ping` works for an ordinary account on current
  Debian/Ubuntu. A reading the machine can't take (no `ping`, no
  `timedatectl`) is left empty, never an error.
- Never holds up the sample (0.153.1+): the whole probe is capped at
  14 s (`timeout`), each step that may wait on something else (DNS,
  `timedatectl` over D-Bus, `chronyc`) at 4 s, and only the probe's own
  job is waited for. A capped probe gives a shorter reading, not a failed
  sample.
- **Settings → Checks & retention → Connectivity from the machine**: on/off
  (`connectivity_checks_enabled`, on by default), the internet target to
  ping (`connectivity_internet_target`, `1.1.1.1`) and the name to look up
  (`connectivity_dns_name`, `debian.org`). Both must be an IP address or a
  plain host name and reach the shell quoted.
- The Monitoring tab draws gateway, internet and DNS as the
  **Connectivity from the machine** chart, with the clock offset and loss
  under it; iowait is a series on the CPU chart.
- **Network interfaces** (table under the charts): every interface the
  sample saw, grouped by kind (physical, wireless, bond, bridge, VLAN,
  virtual), with state, speed, addresses, its bridge/bond and ports, the
  current rates, and errors and drops since boot. Taps, veths and
  firewall bridges of guests are under Virtual.
- <a id="network-picture"></a>**Network picture** (0.145.0+, under the
  interface table and on the Proxmox tab): network cards on the left,
  then bonds, then bridges and VLANs, then what is plugged in — Proxmox
  guests (each linked to its page) and Docker (one box per Docker bridge
  with its number of containers, linked to the Docker tab) — each line as
  thick as the traffic over it right now. A guest behind a Proxmox
  firewall bridge is drawn on the real bridge. Laid out in Python
  (`app.services.network_topology`) and drawn as plain SVG: no script,
  colors from the theme. Shown only when the machine has a bridge or a
  bond. API `GET /api/v1/machines/{id}/network/topology` (nodes and edges
  with rates in bytes per second, `null` without a bridge or bond).
- Each account picks whether network rates show in bytes or bits per
  second (Account → Network rates; `POST /api/v1/account/network-units`).
  Stored values are always bytes.
- Notification conditions: `monitoring.gateway_latency_ms`,
  `.internet_latency_ms`, `.internet_loss_percent`, `.dns_ms`,
  `.ntp_offset_ms` (either way) and `.cpu_iowait_percent`.

### Live overview

The machine Overview's **Live** panel (`app/services/live_overview.py`,
`partials/machine_live.html`) draws cards from the newest samples of the
last hour, no SSH: CPU (user, system, iowait, load, cores), memory (used,
cache, ZFS ARC), storage (fullest file system, read/write rate), network
(down/up, interfaces up per kind, gateway, internet, DNS, NTP) and
temperature (hottest main sensor). Each ring and value is coloured by the
health thresholds. It redraws when a new sample lands (the silent
`monitoring` live-update kind) or every two minutes.

- **Top processes**: CPU or memory card → a popover with the processes
  using most now, read from `/proc` over SSH on a worker (two snapshots a
  second apart for CPU), refreshed every 5 s while open. A process opens
  its detail: owner (systemd service, Docker container or LXC guest),
  user, threads, memory and swap, CPU time, start, context switches.
- **Command lines** only for accounts with `action.terminal`: they can
  hold passwords.
- **TERM / KILL** from the detail needs `action.power`, asks first and is
  audited (`machine.process.signal`). It is sent only if the PID still
  belongs to the same process (its start time is checked on the machine),
  and through `sudo -n kill` when the account may not signal it itself.
- **Test connectivity** (network card) runs the connectivity probe now,
  with five pings instead of three.
- API: `GET /api/v1/machines/{id}/live`, `/network`, `/processes`,
  `/processes/{pid}`, `POST .../processes/{pid}/signal`,
  `POST .../connectivity-test`.

### Hardware (bare metal only)

![Estimated total power and an Intel Arc card on the Monitoring tab](https://raw.githubusercontent.com/wiki/sparkycz1/debcontrol/images/total-power-and-gpu.png)

When `is_physical`, each sample also reads:

- **Temperatures and fans** — `sensors -j` when lm-sensors is installed,
  otherwise straight from `/sys/class/hwmon` (0.151.0+), so nothing needs
  installing: CPU (Intel `coretemp`, AMD `k10temp` / `zenpower` — every
  Intel and AMD CPU since 2017), drives (NVMe), GPUs (`amdgpu`, `i915`,
  `xe`) and board chips, under the same names either way. An NVIDIA card's
  temperature comes from `nvidia-smi` and is listed as `GPU <name>`.
- **S.M.A.R.T. health** — `smartctl -H`, needs a sudoers grant.
- **CPU power** — the RAPL package counters (Intel, and AMD Zen through
  the same `intel-rapl` powercap zones). Since Linux 5.10 they are
  readable by root only, so an unprivileged account needs the exact-path
  `cat` grants ([Machine Requirements](Machine-Requirements#-root-access-the-sudoers-line));
  without them the CPU power chart stays empty.
- **GPUs**, each keyed by vendor/device id *and* PCI address
  (`8086:56a5@0000:03:00.0`):

  | | Usage | VRAM | Power | Temperature |
  |---|---|---|---|---|
  | NVIDIA (`nvidia-smi`) | ✓ | ✓ | ✓ | ✓ |
  | AMD (`amdgpu`) | `gpu_busy_percent` | `mem_info_vram_*` | hwmon `power1_average` / `power1_input` | hwmon (edge, junction, mem) |
  | Intel Arc / discrete (`i915`, `xe`) | time outside RC6 / idle | debugfs buddy summary, **root only** (`xe` also reports the size without root) | hwmon `energy1_input` counter | `xe` hwmon; `i915` (Arc A-series) exposes none |
  | Intel iGPU (`i915` / `xe`, PCI 00:02.0) | time outside RC6 | — (shared RAM) | RAPL `uncore` | — |

  Intel reports power and load only as counters, so they are read once
  before the sample's other work and once after it (about two seconds
  apart) and turned into watts and percent within that one sample. A
  card's own fan reading (e.g. `i915 fan1`) is the kernel's average since
  the previous read — a card with a zero-RPM mode shows low, uneven values
  while it mostly stands still.

**Swapping a card**: a card that left the machine is not in the newest
sample, so its charts end where it was taken out and say *No longer in
this machine*; the new card starts its own charts (it never continues the
old card's series, even in the same slot or under the same `cardN`). The
swap itself is also a [hardware change](Inventory#configuration-drift).
Older history (before 0.151.0) was keyed by `cardN`, so right after the
upgrade a card shows once more under its new id.

**Estimated total power** (0.151.0+, `app/services/power_estimate.py`) —
what the machine draws from the wall: CPU (RAPL) and GPUs as measured,
plus typical figures for the rest — RAM 0.375 W per GiB, an NVMe drive
3 W, a SATA SSD 1.5 W, a spinning disk 6 W, each spinning fan 1.5 W (a
card's own fans are part of its reading), each network port with a link
1 W, the board 15 W, a discrete card that reports no power 15 W — divided
by 88 % power-supply efficiency. Without RAPL the CPU is guessed from its
load (5 W + 4 W per core at 100 %) and the card says so. An Intel iGPU is
not added twice (RAPL's package already includes it). When the BMC
reports the real input power (IPMI, "Pwr Consumption" / "Power Meter" /
the PSUs' inputs), it is shown next to the estimate. A stacked chart
(CPU, GPU, the rest, power-supply loss) with the newest values split per
component. REST: `power_estimate` in `GET /api/v1/machines/{id}/monitoring`.

#### What the electricity costs

**Health → Power** (`/health/power`, 0.168.0+) shows for every physical
machine its average draw, the kWh of a month and what they cost, with the
sums. The month is worked out from at most the last 30 days, so the numbers
settle after a few days. The same month is under the machine's total power
chart.

- Set the **price per kWh** and the **currency** in **Settings → Checks &
  retention → Electricity**: everything you pay for a kWh, distribution and
  tax included. Without a price only the energy is shown.
- Virtual machines and containers have no row of their own; their host
  draws that power.
- Counted is the time between two monitoring samples, times the estimate
  above. Where a BMC measures the input power and was read in the last 2
  hours, its value is used instead (*measured*). A gap (the machine was off,
  or could not be reached) is not counted.
- One row per machine and day (`machine_power_days`), kept for 400 days.
- REST: `GET /api/v1/power`.

Full S.M.A.R.T. detail (`smartctl -a -j` per disk) is refreshed with facts
(`Machine.smart_devices`). REST: `GET /api/v1/machines/{id}/hardware`.

**Memory on a ZFS host**: the ARC is excluded from *Used* (it's reclaimable)
and stacked separately on the chart; alert thresholds apply to *Used*.
In a container (an LXC on a ZFS Proxmox host) the ARC statistics are the
host's, so they are not read there (0.153.1+); an ARC larger than all the
memory in use is ignored as not this system's either.

### Devices: PCIe, USB, IPMI and UPS

![The UPS and PCIe cards on the Monitoring tab](https://raw.githubusercontent.com/wiki/sparkycz1/debcontrol/images/devices.png)

The Monitoring tab ends with cards for what is plugged into the machine
(each only when there is something to show):

- **UPS** — every UPS the machine's NUT (`upsd`) serves, read with
  `upsc` in **every monitoring sample**: status (on mains, on battery, low
  battery, overloaded), battery charge, runtime, load and power, input
  voltage, battery date and the last self-test. Going on battery sends
  `machine.ups_on_battery` (urgent, it goes out even in quiet hours) and
  coming back `machine.ups_power_restored` ([Notifications](Notifications));
  only on the change, never for the first sample after an upgrade. A
  machine that is only a NUT *client* of another machine's UPS shows
  nothing; the machine the UPS is plugged into does. No root needed.
- **IPMI** (bare metal with a BMC and `ipmitool`) — every sensor with its
  reading and the BMC's own status, and the 20 newest system event log
  entries. Needs the `ipmitool` sudoers lines ([Machine
  Requirements](Machine-Requirements)); each read is capped at 20 s / 10 s.
- **PCIe devices** — slot, type, vendor and device with ids, the driver in
  use and the **IOMMU group** (what passing a device through to a VM
  depends on), with a note when there are no IOMMU groups at all (VT-d /
  AMD-Vi off). `lspci` when pciutils is installed, else sysfs (ids and
  driver, no names).
- **USB devices** — from sysfs: ids, the device's own manufacturer and
  product strings, speed and drivers; the Linux root hubs are left out.

PCIe, USB and IPMI come with the facts refresh (hourly by default), the UPS
with every sample. They feed the **Hardware** health category. REST:
`GET /api/v1/machines/{id}/hardware` (`pci_devices`, `usb_devices`, `ipmi`,
`ups_devices`).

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

![Machines at a glance](images/dashboard-fleet.png)

The Dashboard's bottom section (`/fleet` redirects to `/dashboard#fleet`)
shows every visible, active machine as a card: CPU, RAM, fullest
filesystem, hottest sensor, load, uptime, containers, pending (security)
updates, reboot and disk-full flags. The border takes the worst reading's
color (warn 75 %, danger 90 %; temperature 70/85 °C). The tiles above link
to the Machines list filtered by the same status. Refreshed every 60 s,
up to 500 machines. REST: `GET /api/v1/fleet`.

### Dashboard widgets

Each account picks its own extra sections under *Arrange this page*
([layout](Authentication-RBAC#per-account-dashboard-layout)), marked
*widget* there and off until picked (0.150.0+). All read only what is
stored (no SSH) and are scoped to the account's machines:

| Widget | Shows |
|---|---|
| **Unusual behavior** | machines doing what they don't usually do at this hour ([usual behavior](#usual-behavior-anomalies)), not snoozed |
| **Busiest machines** | the five highest CPU (with load) and memory, from the samples of the last 15 minutes |
| **Internet latency** | the fleet average and the five worst round trips (packet loss first), with the gateway's |
| **Web interfaces** | the web link of every running container (labels, Traefik/Caddy hosts or published ports, as on the [Docker](Docker) tab), by stack, up to 60 |

REST: `GET /api/v1/dashboard/widgets` returns all four.

![Dashboard widgets](images/dashboard-widgets.png)

## Machine health

`app.services.machine_health` (0.141.0+) turns the readings debcontrol
already keeps into one status per machine: **OK**, **info** (worth
knowing, not a problem: pending ordinary updates, an update check that
failed, Docker it cannot read), **warning** or **critical**. Nothing new
is run on the machine.

| Category | Problems (severity) |
|---|---|
| Connection | not reachable (critical), SSH fails (information the first time, critical when the next sample fails too; with the error), host key changed (critical) |
| Network | default gateway does not answer (critical), internet unreachable while the gateway answers (warning), packet loss of 20 % or more (warning), internet latency over the last three samples (thresholds, 150/500 ms), DNS failing (warning), clock not synchronised or more than 1 s off (warning), a bond port down (warning); unusual traffic, traffic that collapsed, or unusual internet latency for this hour |
| CPU | use averaged over the last three samples, temperature of the CPU's own sensors (coretemp, k10temp Tdie/Tctl, zenpower, an ARM SoC's thermal zone; averaged over the last three samples, thresholds) — not an NVMe's or a GPU's; unusual CPU use or load for this hour ([usual behavior](#usual-behavior-anomalies)) |
| Memory | use (thresholds); Proxmox running guests given more memory than the node has (warning, [over-commit](Proxmox#capacity)); unusual memory use for this hour |
| Storage | a filesystem's use, a disk forecast to fill (days, thresholds); Proxmox storage inactive (warning) or full (thresholds) |
| Disks | S.M.A.R.T. failing (critical), ZFS pool DEGRADED (warning) or worse (critical), a disk's own temperature and SSD wear (thresholds), a disk's [failure risk](#disks) elevated (warning) or high (critical) |
| Hardware | a GPU's temperature (amdgpu, i915/xe, nouveau, NVIDIA: warning at 95 °C, critical at 105 °C), a UPS on battery (warning; critical when its battery is low), a UPS asking for a new battery (warning), an IPMI sensor the BMC flags past a threshold (warning, or critical for its critical/non-recoverable levels) |
| Services | failed systemd unit (warning; in a container the units that fail in every container, such as `sys-kernel-config.mount`, `sys-kernel-debug.mount` or `systemd-modules-load.service`, are left out — `app.services.platform_expectations`; a removed unit still listed as failed is left out too: one whose unit file or init script is gone, whether systemd already reports it LOAD `not-found` or still remembers it as loaded until a daemon-reload, 0.158.1+; the machine's service list leaves such units out as well), Proxmox cluster without quorum (critical), Mail Gateway queue backlog (warning) |
| Updates | security updates (warning), reboot required (warning), other updates (info), update check failed (info) |
| Security | the newest security audit has failed checks (warning) or only Lynis warnings (information), minus the ones marked OK and the ones [normal on that machine](Security-Audit#normal-on-this-machine) |
| Docker | container unhealthy or restarting (warning), critical image vulnerabilities (warning; only high: info), no access (info) |
| Backups | Proxmox guests in no backup job, last backup failed (within 2 days), a guest's newest backup older than 7 days, Backup Server problems, the last [configuration backup](Configuration-Backups) failed or the last good one is more than 8 days old (warning) |

**When it is evaluated**: after every monitoring sample (taken or
failed), facts refresh, update check and security audit
(`machine_health.refresh`, stored in `Machine.health` with
`Machine.health_status`, indexed). Reachability is applied when the
status is worked out, so a machine that goes down turns critical with the
next reachability check. Never raises: a failing evaluation never breaks
the job that called it.

**Thresholds**: Settings → Checks & retention → Machine health (and
`PATCH /api/v1/settings`, the `health_*` fields): CPU, memory and
filesystem/storage use warn at 85 % and are critical at 95 %, CPU
temperature at 90/97 °C (80/90 °C before 0.152.0; an instance still at
those old defaults moves to the new ones, a value someone chose stays), a disk forecast to fill warns within 7 days and is critical
within 2. A disk's own temperature warns/is critical at 50/60 °C for an HDD,
60/70 °C for a SATA SSD and 70/80 °C for NVMe; SSD wear at 80/95 % used.
Each warning level must come before its critical one. The
fixed "disk will be full" notification keeps its own 7 days. High CPU or
memory that is [usual for the machine at this hour](#usual-behavior-anomalies)
is information instead of a warning.

**Snoozing** a problem (`machine.manage`; audited as
`machine.health.snooze` / `.snooze.clear`): one **Snooze** button wherever
the problem is shown (Dashboard, Health, the machine's Overview) asks for
how long (1 hour, 8 hours, 24 hours, 3 or 7 days, or until it is gone; the
API takes any number of hours, up to a year) and an optional note. A
snoozed problem stays listed apart, no longer counts towards the status,
and its own notification is withheld (recorded as **suppressed**, "snoozed
by <user>"; a second failed service next to a snoozed one is still sent).
It ends when its time passes, when someone clears it, when the problem
goes away (the next evaluation no longer finds it), and it stops hiding
the problem if it gets worse than it was when it was snoozed (a warning
that turns critical shows again). Snoozing "the machine is not reachable"
(0.164.0+) snoozes [the whole machine](Notifications#snoozing-a-machine-or-a-check).

**Notifications**: `machine.health_degraded` when the status gets worse
(OK → warning, warning → critical, ...) and `machine.health_recovered` when
it is back to OK ([Notifications](Notifications#events)). Never from
"not evaluated yet", so upgrading doesn't page anyone; reachability is
left out (it has its own events), and snoozing never sends one.

**The fleet**: **Health** in the menu (`/health`, `machine.view`, scoped to
the account's groups) shows the health score, the count per status,
what [needs attention](#needs-attention), 50 rows a page, and every snoozed
problem. The score is 0-100: an OK
machine counts fully, a warning half, a critical one not at all. The
Dashboard has a **Fleet health** section (score, counts linking to the
filtered machine list, and the score's daily
trend once there are two days of it, stored in `FleetSnapshot.health_score`).
The machine list shows a warning/critical badge and filters with
`?status=unhealthy|warning|critical`.

#### Needs attention

One list of everything open (0.164.0+), on top of the Dashboard (the eight
worst rows; an account can move or hide the section) and on the Health
page: the machines' warnings and critical problems, checks that are down,
certificates and domains about to expire, and, for an account with `settings.view`,
what failed in debcontrol itself (its backup, its background jobs). The
same problem on several machines is one row that unfolds to the machines.
Each row has at most one action, offered only with its permission: install
the security updates, reboot (the usual confirmation page), back up the
configuration, show the failed service's log, check again; otherwise a
link to where the problem is explained. **Snooze** on a row of several
machines snoozes it on all of them that have it now.

The menu shows three numbers: machines with a problem (Health), checks
that are down (Checks) and machines waiting for security updates
(Security). They follow the account's groups and are at most ten seconds
old.

**API**: `GET /api/v1/attention` (the list) and `POST
/api/v1/health/snoozes` `{"group", "hours", "note"}` (snooze one row
everywhere; `group` comes from the list). `GET /api/v1/health` (the fleet), `GET
/api/v1/machines/{id}/health` (one machine: status, categories, problems
with their text in the token owner's language, snoozed ones), `POST
/api/v1/machines/{id}/health/snoozes` `{"key", "hours", "note"}` and
`DELETE /api/v1/machines/{id}/health/snoozes/{key}`; each machine in
`GET /api/v1/machines` has `health_status`. Prometheus:
`debcontrol_machine_health` (0 OK, 1 info, 2 warning, 3 critical).

### Usual behavior (anomalies)

> [!TIP]
> A fixed threshold treats every machine alike: a backup server at 95 % CPU every night at two is as alarming as a web server stuck at 95 % at noon. Since **0.150.0** each machine is also compared **with itself**, at the same hour of the same weekday.

```mermaid
flowchart LR
  S["Monitoring samples<br/>last 4 weeks"] -- "every night 03:15 UTC" --> B[("Usual behavior<br/>168 hours × 5 readings")]
  B --> H{"Each new sample"}
  H -- "far above usual" --> U["Unusual: info,<br/>warning when twice as far"]
  H -- "over the threshold,<br/>but usual at this hour" --> M["Warning shown<br/>as info"]
```

- **Learned**: every night (`app.tasks.baselines`, one task per machine)
  from the machine's last four weeks of samples, for each of the 168 hours
  of the week (UTC), each hour also taking the hour before and after:
  **CPU**, **memory**, **load (1 min)**, **network traffic** (all
  interfaces but veth/Docker bridges) and **internet round trip**. Each
  keeps its median, its spread (median absolute deviation, so a past
  incident barely moves it) and its 5th-95th percentile range, one row per
  machine (`machine_baselines`).
- **Used** once a machine has **two weeks** of history and the hour has at
  least 8 readings. Until then its thresholds work as always.
- **Unusual** (health finding, *info*; *warning* when twice as far off):
  the reading (averaged over the last three samples) is above the hour's
  95th percentile, more than *sensitivity* × the spread above the median
  (default 4), and more than a minimum above it: 25 CPU points, 10 memory
  points, a load of 1, 1 MB/s of traffic, 30 ms. Traffic that falls below
  a tenth of a busy link's usual (at least 1 MB/s) is reported as
  collapsed (info). Not repeated when the fixed threshold already reports
  the same reading.
- **Usual, though high**: CPU or memory over the warning threshold that
  is no higher than what the machine reaches at this hour anyway shows as
  *info* ("usual for this machine at this hour, up to 94 %"), not a
  warning. A **critical** level always counts.
- **On the machine**: the health panel (Overview) has *Usual behavior at
  this hour*: each reading now, its usual range and median, flagged when
  unusual; a machine still learning says from when it is compared.
- **Settings** → Checks & retention → Machine health → *Usual behavior*:
  on/off, the muting of usual high readings on/off, and the sensitivity
  (2-20). API: `health_anomaly_detection`, `health_anomaly_mute_usual`,
  `health_anomaly_deviations` in `GET`/`PATCH /api/v1/settings`.
- **API**: `GET /api/v1/machines/{id}/health/usual` (the ranges now;
  `?week=true` adds all 168 hours of each reading, for your own charts).
- **Dashboard**: the *Unusual behavior* [widget](#dashboard-widgets).

![Usual behavior on the health panel](images/usual-behavior.png)

### Problems: what broke, why, since when

**Health → Problems** (`/health/problems`, 0.153.0+, `machine.view`,
scoped to the account's groups) lists what debcontrol could not do in the
background: which machine, what it was doing (facts refresh, package
list, service list, readiness check, update check, monitoring sample, or
a background task that crashed), why (took too long, could not connect,
sign-in refused, host key problem, error — with the full message), when
it first and last happened and how many times in a row. The next success
closes it by itself; closed ones stay listed for 7 days and are deleted
after 30 (with the nightly retention purge). A crashed task that is not
about one machine ("Whole app") needs `settings.view`. A machine's health
panel (Overview) links to its own open problems.

**The proxy setting** (0.165.0+, `settings.view`): with
`TRUST_FORWARDED_FOR=true` and `TRUSTED_PROXY_IPS=*` while the port is
published to the network, anyone who reaches it directly can pretend to come
from any address, which gets around the sign-in limit and the allowed
networks. The page says so and proposes the address the requests really come
from. Set `TRUSTED_PROXY_IPS` to your proxy (every one in the chain) or
`APP_BIND_ADDRESS=127.0.0.1` when the proxy runs on the same host, then
`docker compose up -d`.

A command that runs out of time names the section of its output it had
reached (`app.ssh.exceptions.CommandTimeoutError`), so a hanging
`smartctl` or `docker` shows as "it was at SMART" / "it was at DOCKER".
A command's own time limit is the SSH connect timeout plus 30-60 s (the
connect timeout alone, 10 s by default, was too short for the package,
service and readiness lists on a busy machine).

A monitoring sample that runs out of time *after* its main part (in the
connectivity probe or the hardware sensors) is still stored with what
came back (0.153.1+), and shows here as *Monitoring sample (slow)*
until a sample finishes in time. A command that is only too slow never
makes a machine look unreachable: its health shows *Reachable, but the
monitoring command did not finish in time* as a warning, not *SSH
connection failed* as critical.

How it works (`app.services.background_problems`): the periodic
collectors in `app/tasks/*_jobs.py` are wrapped in `@track("<source>")`,
which opens or bumps one row per (machine, source) in
`background_problems` on a failure and closes it on a success (one cheap
`UPDATE` through a partial index on the open rows). A Celery task that
raises is recorded through the worker's `task_failure` signal as
`task:<name>`. Recording never raises.

A page a browser blocked something on (a CSP violation, 0.154.0+) shows
here too, as *Browser security policy (CSP)* with the directive and
*Blocked in the browser*: of no machine, so with `settings.view`. Such a
row closes by itself after 7 days without a new report; see
[Architecture](Architecture#-security-essentials) for what is kept of a
report.

REST: `GET /api/v1/background-problems` (`?machine_id=`), each with
`source`, `kind`, `message`, `count`, `first_at`, `last_at`,
`resolved_at`, `open`.

### Tune-up ("Komplet")

**Health → Tune-up** (`/health/tune-up`, 0.146.0+) runs every maintenance
step debcontrol can, one after another, on one machine, a group or every
machine the account can see. A machine's health panel (Overview) has a
**Tune-up** button that opens the form with that machine chosen.

| # | Step | Can be turned off |
|---|---|---|
| 1 | Refresh facts, packages, services and update readiness. If the machine doesn't answer, the tune-up of that machine stops here | no |
| 2 | System update: `apt update`, `full-upgrade`, `autoremove`, `autoclean` (the same update run as the Updates tab, optionally with a Proxmox snapshot first) | yes |
| 3 | Check Docker images for newer versions | no |
| 4 | Update every container with a newer image (debcontrol's own are left alone) | yes |
| 5 | Clean up Docker: `docker system prune -a`, stopped containers, unused images, networks and build cache. **Volumes are never removed** | yes |
| 6 | Scan every image for vulnerabilities (Trivy/Grype) | yes |
| 7 | [Security audit](Security-Audit): Lynis, installed or updated first, and the vps-audit checks | yes |
| 8 | Refresh everything again, take a monitoring sample, evaluate health | no |
| 9 | Reboot, only on machines that need it | off by default; needs `action.power` |

**When a step fails, it says why** (0.153.0+): steps 1 and 8 run each
part (facts, packages, services, readiness, update check, monitoring
sample) even when one fails and name the one that did ("Monitoring
sample: the command on the machine did not finish in time (it was at
SMART)"); step 4 lists each container whose update failed, with the
reason and a link to its Docker job. Containers that can't be updated
by pulling - pinned to a digest or built on the machine - are not
failures: step 4 names them apart, with the reason (0.153.3+).

Docker steps are skipped on a machine without Docker. Starting or
stopping needs `action.updates` (audited as `machine.tune_up.start` /
`machine.tune_up.cancel`).

![A tune-up of two machines](images/tune-up.png)

**How it runs** (`app.services.tune_up`, `app.tasks.tune_up`): one
`TuneUpRun` per machine under one batch id, each followed by its own
Celery task. A step that is a job of its own (the update run, Docker
jobs, the audit) is started through the same code as its button and
waited for, its id kept in the step. At most **4 machines** run at once;
the rest wait their turn. debcontrol's own host and the hypervisor under
it go last and are never rebooted. A sweep every 2 minutes
(`reconcile-tune-up-runs`) hands a run whose task stopped (a worker
restart) to a new task, which skips finished steps and waits for the one
under way instead of starting it again. **Stop** ends waiting machines
at once; a running one stops after its current step.

Also as a [scheduled action](Scheduling-and-Power#maintenance-actions)
(`tune_up`) and through the REST API: `GET`/`POST /api/v1/tune-ups`,
`GET /api/v1/tune-ups/{batch_id}`, `POST /api/v1/tune-ups/{batch_id}/cancel`.

## Disks

**Disks** in the menu (`/disks`, `machine.view`, scoped to the account's
groups; 0.144.0+) follows every physical disk by its **model and serial
number**, not by `/dev/sdX` or the machine it sits in, so a disk moved to
another machine keeps its history. It is fed by the S.M.A.R.T. detail read
with facts (bare metal, `smartctl -a -j`, plus the kernel's `ioerr_cnt`)
and by `zpool status`; nothing new runs on the machine.

**What is kept** (`app.services.disk_history`, tables `disks`,
`disk_samples`, `disk_events`):

- **Readings**, at most hourly (straight away when an error counter
  moves): temperature, power-on hours, wear (NVMe *percentage used*, the
  ATA life-left attributes 231/233/177/202/169 as 100 − value), data
  written, and the error counters: reallocated, pending and uncorrectable
  sectors, CRC errors, NVMe media errors and error log entries, unsafe
  shutdowns, SCSI grown defects, kernel I/O errors. Old readings go with
  the monitoring retention.
- **Events**, kept as long as the disk: first seen, moved (to another
  machine or device name), missing, back, S.M.A.R.T. failed / passed again,
  a counter grew, wear or temperature crossed a threshold, ZFS read /
  write / checksum errors on a pool member, a member's state changed. An
  event names the machine it happened on, so a disk's page shows its whole
  life across machines.

**Failure risk**: *low*, *elevated*, *high* or *failing*, with the reasons:
S.M.A.R.T. failed or a faulted ZFS member (*failing*), media errors
(reallocated, pending, uncorrectable, NVMe media errors) growing in the
last 30 days (*high*), other errors growing (*elevated*), and wear past
its thresholds, with the days left estimated from the wear trend of the
last 90 days (once it spans 7 days). It is recomputed with every reading.

**Pages**:

- `/disks` — every disk, riskiest first: machine and device, model, kind,
  temperature, wear, risk and how many events; `?risk=attention` (or
  `elevated`, `high`, `failing`) narrows the list.
- `/disks/{id}` — the risk and why, a wear ring, data written, the
  temperature over 7, 30, 90 or 365 days with its warning line, the error
  counters, every event and the S.M.A.R.T. attributes. The Monitoring
  tab's S.M.A.R.T. table links each disk here.
- `/disks/{id}/report` — the same on one printable page, for a warranty
  claim (print it or save it as PDF).

**Health and notifications**: temperature, wear and an elevated/high risk
are [health problems](#machine-health) of the machine the disk sits in.
`machine.disk_warning` ([Notifications](Notifications#events)) sends one
message per facts refresh for the new warning or critical disk events
(a failing S.M.A.R.T. keeps its own `machine.smart_failed`).

REST: `GET /api/v1/disks` (`?risk=`), `/disks/{id}` (with attributes),
`/disks/{id}/samples?days=`, `/disks/{id}/events`.

### Self-tests

A disk can check itself (0.167.0+): *short* takes about two minutes, *long*
reads the whole disk and can take many hours. The disk stays usable.

- **By hand** on the disk's page (`action.updates`), or `POST
  /api/v1/disks/{id}/self-test`.
- **Regularly**: off until **Settings → Checks & retention** says every how
  many days. At most one disk of a machine is tested at a time, so a pool is
  never busy as a whole; a long test counts for the short one too.
- The result is read from the disk's own log with the facts and becomes an
  event. *Failed* is critical, sent as `machine.disk_warning`, and raises
  the failure risk to *high*.
- A disk that refuses is asked again after 30 days. Before starting,
  debcontrol checks that the device name still is the disk with that serial
  number.

## Docker containers

Any machine with a `docker` CLI gets a Docker section in each sample —
plain `docker` (account in the `docker` group) or `sudo -n docker`
(onboarding grants it when Docker is installed; that is root-equivalent,
like the `apt-get` grant) — and a [Docker](Docker) tab. Without access,
that tab explains how to grant it. Stats come from `docker ps -a` /
`docker stats` (CPU, memory and, since 0.123.0, block I/O; since 0.152.0
run in the background alongside the CPU probe, so a sample takes about two
seconds less), network
bytes from each container's own `/proc/<pid>/net/dev`; each container's
Compose project and service are read from its labels, and so are the
few labels that become links (Traefik and Caddy routes, `debcontrol.*`,
the image's source - see [Docker](Docker#links-to-a-containers-web-interface));
no other label is stored. The container table is on the Docker tab's
**Containers** page: name, ports and links,
image and status — colored by the healthcheck (hover for it) — plus the
actions; CPU, memory, network and disk I/O rates (a rate needs two
samples) are in the charts above it. Updating containers, scans, stacks and backups
are described on [Docker](Docker).

- **Actions** (`action.power`): *Start*, *Stop*, *Restart* per container,
  confirmed; name and action validated before anything runs; audited as
  `machine.container.<action>`. REST
  `POST /api/v1/machines/{id}/containers/{name}/{action}`.
- **Image updates**: once a day by default (Settings → Checks & retention,
  *Docker image update check (hours)*, 1-168; a sweep every hour picks the
  machines that are due) and on demand (*Check image updates*,
  `machine.manage`), each running image's digest is compared with the
  registry's (`docker buildx imagetools inspect`, nothing pulled). An image
  that can't be compared says why under it: pinned by digest, built on
  the machine (neither is asked about at all), the registry's **rate
  limit**, a login needed, tag not found, no buildx, registry unreachable.
  The Docker tab warns when Docker Hub's rate limit stopped a check and
  shows how many Docker Hub requests one check makes (anonymous limit:
  100 per 6 hours per IP address; `docker login` on the machine raises
  it). A failed check is shown there too (`Machine.docker_image_check`). Detection
  only here - the update itself is on the [Docker](Docker#updating-a-container)
  tab; `docker.image_updates_count` can drive a notification.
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

## Live updates: a WebSocket doorbell

Background jobs publish `{"kind": "facts" | "packages" | "services" |
"updates" | "status" | "docker" | "monitoring" | "update-run" | "audit"}` to a per-machine Redis channel after committing
(`app/services/live_updates.py`); `/machines/{id}/live/ws` relays it
(`machine.view`, same hand-rolled auth as the terminal); `live-updates.js`
turns it into a `live-<kind>` event the htmx panels listen for, and they
re-fetch through their normal permission-checked endpoint. No machine
data is pushed. Panels still poll every 60 s as a fallback. Opt-in
**browser notifications** fire for these events while the tab is in the
background (client-side only, no push service); `monitoring` (a new
sample, 0.142.0+, redraws the Overview's live cards) never notifies.

**Fleet pages** listen on one fleet-wide channel (`/machines/live/ws`,
`machine.view`), rung when a machine's update availability changes, when
a machine's reachability actually flips (not on every reachability tick)
and when a Docker job finishes (0.135.0+). The message says only the
kind, never which machine, so it needs no per-machine scope check.
`live-fleet.js` then re-fetches the page and swaps each block marked
`data-live-fleet`, only for the kinds that block lists in
`data-live-kinds` (`data-live-url` names another source to fetch):

| Page | Block | Refreshed on |
|---|---|---|
| Machines | the list | reachability, updates |
| Dashboard (0.135.0+) | the machine cards (from `/fleet/cards`) | reachability, updates |
| Docker → Containers (0.135.0+) | the containers table | a finished Docker job |
| Docker → Settings (0.135.0+) | the machines table | a finished Docker job |

Ticked checkboxes and the bulk bar are kept, a block isn't swapped while
you type in it or have its row menu open, and bursts are coalesced (at
most every 5 s) — a bulk "Check for updates" fills in as each machine
finishes.

**Job pages (0.155.0+)** that used to poll every 3–10 s now wait for the
doorbell too. `live-fleet.js` (loaded on every page, a no-op without a
marker) also fires each fleet message as a `live-<kind>` event, and a
panel marked `data-live-doorbell` re-fetches itself on its kind, with a
slow interval only as the fallback:

| Page | Kind | Fallback |
|---|---|---|
| Group update batch | `update-run` (a run started or ended) | 20 s |
| Update run (one machine) | `update-run` | 3 s while running (the output grows) |
| Runbook runs | `runbook` (a run started, a step finished, it ended) | 20 s |
| Health → Tune-up | `tune-up` (a step or the whole tune-up moved on) | 30 s |
| Machine → Security, Security → Audit | `audit` (an audit started or ended) | 30 s / 60 s |

`update-run` and `audit` ring the machine's channel as well (machine pages
offer a browser notification for them); `runbook` and `tune-up` ring the
fleet channel only. The message names no machine and no run, so a viewer
learns nothing from it beyond "go look". A `data-live-doorbell` value
names another socket of the same site instead of the fleet's: the AI chat
uses its conversation's own socket ([AI Assistant → Streaming and
Stop](AI-Assistant#streaming-and-stop)).
