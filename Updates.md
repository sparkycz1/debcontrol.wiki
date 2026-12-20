# ⬆️ Updates

*Running apt updates on one machine or many: strategies, the preview, batches and what happens when one fails, rollback, a Proxmox snapshot first, holding packages back, and the fleet-wide list of pending security updates with their CVEs.*

## In practice

- **One machine**: its Updates tab -> choose a strategy -> the preview
  shows exactly what apt would install and remove -> confirm.
- **Many machines**: tick them in the machine list, or use a group's
  Updates tab or *All machines*. That starts a batch; its page shows every
  machine's state and, when it is over, offers *Run again where it failed*.
- **Before a risky update** tick *Take a Proxmox snapshot first*. For a
  machine that is a guest of a managed Proxmox host the update only runs
  if the snapshot succeeded; going back is one confirmed click on the
  run's page.
- **Afterwards**: *Roll back this update* reinstalls the previous package
  versions. The **Security** page lists every pending security update in
  the fleet with its CVEs.
- **On a schedule**: [Scheduling](Scheduling-and-Power) runs the same
  update unattended, optionally one machine at a time and only inside a
  maintenance window.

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
  the failed machines with the same strategy, reboot choice, health gate
  and order (one at a time or canary) as the first one. Audited as `update_batch.retry`; API `POST
  /api/v1/machine-groups/batches/{id}/retry` (409 while it is still
  running or when nothing failed).
- **A Proxmox snapshot first** (`app.services.update_snapshots`,
  `app.ssh.proxmox_snapshots`; `MachineUpdateRun.snapshot_before`). An
  option on every update — one machine, a group, *All machines*, the bulk
  bar, the scheduled *System update* (`snapshot: proxmox`) and
  `snapshot_before` in the API. For a machine that is a
  [recognised guest](Proxmox#in-practice) the Proxmox host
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
- **Health gate** (0.157.0+, `app.services.update_health_gate`,
  `app.ssh.health_gate`; `MachineUpdateRun.health_gate`). An option on
  every update — one machine, a group, *All machines*, the bulk bar (on by
  default in the web forms), the scheduled *System update*
  (`health_gate: on`) and `health_gate` in the API (default off). Right
  before the upgrade the task takes a picture of the machine
  (`health_before`): the systemd units in the failed state, the running
  Docker containers, and the machine's endpoint checks probed there and
  then — the checks that run from it (`source_machine_id`) and those whose
  target's host is its address, name or host name (push checks left out,
  at most 20). Once the update is over (and a reboot it needed is back),
  `finish_update_run` takes the same picture again (`health_after`) and
  compares: a unit that failed since, a container that ran and no longer
  does, a check that was up and is down make the run **less healthy**
  (`health_outcome = worse`); what was already broken before is not held
  against it, and what couldn't be read either time is `unknown`, never
  worse. A worse picture is retaken up to 4 times, 30 s apart (services
  and containers can take a moment after a reboot). The run's page and
  the batch page show the outcome and what got worse; the run log gets a
  line; a worse run is audited as `machine.update.health_gate` and stops
  the rest of a rolling or canary batch (the waiting runs are marked
  failed with the reason). API: `health_gate` (`requested`, `outcome`,
  `diff`) and `rollout_position` on every update run. Migration
  `e7f9a1b3c5d8`.
- **Order of a batch** (`rollout`): `all_at_once` (default), `canary`
  (0.157.0+) or `one_by_one`. In the group, *All machines* and bulk forms,
  the scheduled *System update* and the API. Both staged orders use
  `MachineUpdateRun.rollout_position` as waves: one run per position is
  one machine at a time; a canary batch puts one machine at 0 and the rest
  together at 1 (the machine debcontrol runs on and its hypervisor after
  that, each alone). The runs of the next wave start only once every run
  of the current one succeeded, came back after a reboot and passed the
  health gate (if asked); the last run of a wave to finish starts the next
  one. Anything else stops the rollout.
- **The machine debcontrol runs on goes last** (`app.services.self_host`).
  Updating it can restart Docker and with it the worker running every
  other update of the batch; updating the hypervisor under it takes the
  whole VM down. Detection needs no configuration: a container shares its
  host's kernel, so `/proc/sys/kernel/random/boot_id` reads the same in
  debcontrol's containers as on the host, and every machine reports its
  own with its facts (`Machine.boot_id`). The match is the host; if it is
  a guest of a managed Proxmox host (see
  [guests and machines](Proxmox#in-practice)), that one is
  its hypervisor. A rolling or canary batch orders them last (host, then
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

### An update survives debcontrol stopping

Updating the machine debcontrol runs on (or the hypervisor under it, or
simply restarting the worker) must not cut off the other updates of the
batch, so apt never runs inside the worker's SSH session ([`app/ssh/detached_updates.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/detached_updates.py)):

- **The update runs detached on the machine.** The worker starts the
  same script under `setsid nohup` and returns; output goes to
  `~/.local/state/debcontrol/updates/<run id>.log` of the connecting
  account and the exit status to `<run id>.status` next to it (written
  only after the last line of output). The worker reads the log every
  3 s over SSH and reconnects if the connection drops (sshd restarting
  during its own upgrade). The files are removed once the result is
  recorded. A run is started at most once: it is moved from `pending`
  to `running` with a conditional `UPDATE`, and the log file is created
  exclusively (`set -C`).
- **A run whose task stopped is resumed.** The task following a run
  refreshes `MachineUpdateRun.heartbeat_at` every 20 s. Every minute
  `reconcile_update_runs` claims runs quiet for 2 minutes and queues
  `resume_machine_update`, which reads the same files: finished → the
  real output and exit status are recorded; still running → followed on;
  the process gone without a status (the machine restarted, boot id
  changed) or no job at all → **the machine
  is checked**: `dpkg --audit` and the run's own upgrade step simulated.
  Nothing left to upgrade and nothing half-installed → `succeeded`;
  otherwise `failed` with what was found. The note is added to the run's
  output (`[debcontrol] …`). An unreachable machine is tried again until
  `update_timeout_seconds` after the start, then the run fails.
- **What was waiting is queued again after a restart.** When the worker
  starts, `reconcile_update_runs(after_restart=True)` runs 150 s later:
  pending runs of a parallel batch, held-back runs already released, and
  the next run of a rolling batch (via `finish_update_run` of the last
  finished one, which never reboots a machine twice) are queued again.
  Queuing a run that was not lost is harmless.
- **The database blinking doesn't end the run** (0.153.3+). While a run
  is followed, its live output is written every few seconds; when the
  database can't be reached for a moment (Docker restarting on
  debcontrol's own host, a DNS hiccup: "Temporary failure in name
  resolution"), that write is rolled back and skipped, and the run is
  reloaded once the database answers again (retried for about two
  minutes) - no `PendingRollbackError` on the next write. If it stays
  away, the task ends and the run is resumed as above.
- Audited as `machine_update_runs.resume`. Rollback runs still run
  attached; one left `running` 15 minutes past `update_timeout_seconds`
  is closed by `fail_stale_update_runs` (`machine_update_runs.reap`).

> [!NOTE]
> The machine debcontrol runs on still goes last (above), so the rest of
> the batch is normally over before Docker restarts.

### Preview, rollback, holds and changelogs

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

**A failed update check is kept**: `Machine.updates_check_error`
holds why the last check failed — the last lines `apt-get update` printed,
or the SSH error — until a check succeeds. The machine list shows a red
"check failed" badge and the Updates tab the text itself.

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
