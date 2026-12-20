# ⏱️ Scheduling and Power

*Doing things at set times and switching machines off and on: scheduled tasks and their calendar, maintenance windows, reboot and shutdown, and waking a machine with Wake-on-LAN.*

## In practice

- **Scheduling -> New task**: pick an action (system update, update
  check, reboot, shut down, wake up, run a command...), a machine, group
  or all machines, and a cron expression in a time zone. The form previews
  the next runs.
- **Scheduling -> Calendar** shows a month of what is due, the maintenance
  windows and the update batches that ran.
- **Maintenance windows** silence notifications for chosen machines for a
  while and can pause scheduled tasks; a task can also be told to run
  *only* inside a window.
- **Reboot and shut down** are on a machine's Settings tab and on groups,
  each behind a typed confirmation. A machine that is off can be woken
  from its Overview when another managed machine shares its network.

![The month calendar of scheduled tasks, maintenance windows and update batches](images/calendar.png)

## 🕒 Scheduling

**Scheduling** runs an existing action — system update, update check,
facts refresh, monitoring sample, reboot, shutdown, Wake-on-LAN, a
[security audit](Security-Audit), run command, a [tune-up](#maintenance-actions), and the
[Docker](Docker#scheduled-tasks) actions — against a machine, a group or
all machines on a cron expression.

- Actions come from a registry (`register_action()`) wrapping the same
  `machine_actions` functions the buttons use, so a scheduled run and a
  click behave identically.
- A Beat tick every minute runs due tasks with one indexed query on
  `next_run_at`, advanced before the action runs.
- Expressions are parsed by croniter 8 (since 0.153.4): a field that
  starts at its maximum followed by `/` (`59/15 * * * *`) fires only at
  that value; use `*/15` for "every 15 minutes". A day-of-month `*/N`
  together with a restricted day-of-week means either one, like any other
  pair of day fields. An expression that can never fire (`0 0 31 2 *`) is
  refused when saved. A task whose stored expression is no longer valid
  or can never fire again is disabled and logged; enabling it again opens
  its edit form with the reason (API: 422). See
  [Architecture](Architecture#dependency-version-notes).
- **Calendar** (`/scheduling/calendar?month=YYYY-MM`,
  `app.services.month_calendar`): one month, day by day in the instance's
  `TZ` - each task on the days its cron (read in the task's own zone) is
  due, each maintenance window on the days it covers, each update batch
  on the day it started with its failures. Nothing is stored: runs are
  computed from the expression, a task due more than three times a day is
  one line with the count. Scoped like the lists it draws from (tasks and
  batches by the account's machines, windows by `notification.view`). API:
  `GET /api/v1/scheduling/calendar`.
- **Time zone per task** (IANA name, default the instance `TZ`). The form previews the next 5 runs
  (`GET /api/v1/scheduling/cron-preview?expression=…&timezone=…`).
- **Unattended updates**: *reboot afterwards only if needed* (waits up to
  15 min for SSH to return), *one machine at a time* (stops at the first
  failure) or *one machine first, then the rest at once* (canary,
  0.157.0+), and the *health gate* (0.157.0+: stops the rollout when a
  machine has newly failed services, stopped containers or failing checks
  after its update — see [Updates](Updates#system-updates)).
- **Maintenance windows**: a task can be limited to machines inside an
  active window, and a window can pause scheduled tasks.
- Reboot/shutdown are schedulable and not re-confirmed when they fire
  (marked ⚠ on the form). No per-run history beyond `last_run_summary` —
  each action keeps its own record.
- A restricted account can't target "All machines" and can only schedule
  within its scope.

### Maintenance actions

| Action | Parameters |
|---|---|
| **Tune-up (everything)** (`tune_up`) ⚠ | *Reboot afterwards*: never (default) or only if the machine needs it. Starts the same [tune-up](Monitoring#tune-up-komplet) as Health → Tune-up with every step on: refresh, full-upgrade with autoremove/autoclean, container updates, `docker system prune -a` (never volumes), image scans, a security audit and a fresh health check. Machines with a tune-up already under way or without a confirmed host key are skipped (0.146.0+) |

### Docker actions

Seven actions run the [Docker](Docker) tab's jobs, through the same
`app.services.docker_actions` functions as its buttons. Machines without
a confirmed host key or without Docker access are skipped; on each
machine the jobs run one after another.

| Action | Parameters |
|---|---|
| **Update Docker containers** (`docker_update`) | *Containers*: those set to update automatically (default), those the image check found a newer image for, or every container. *Vulnerability gate*: as set for each container (default), don't check, stop on a critical, on a critical or high, or when worse than the running image |
| **Scan Docker images** (`docker_scan`) | *Images*: those containers use (default), those not scanned yet, or every image |
| **Clean up Docker** (`docker_prune`) ⚠ | *Also remove*: nothing more (default — stopped containers, untagged images, unused networks, build cache), every image no container uses, or unused anonymous volumes. Named volumes are never removed by a schedule |
| **Docker backup** (`docker_backup`) | — runs every backup marked *Run on schedule* |
| **Check Docker backups** (`docker_backup_check`) | — `restic check` of each of them |
| **Prune Docker backups** (`docker_backup_prune`) ⚠ | — `restic forget --prune` of each of them that has a retention; the rest are skipped |
| **Docker backup: test restore** (`docker_backup_verify`) | — restores each one's newest snapshot into a temporary volume with `--verify` and removes it (0.126.0+) |
| **Start / stop / restart Docker containers** (`docker_power`) ⚠ | *Action*: start, stop or restart (default). *What*: containers or Compose projects (stacks). *Names*: comma-separated, up to 50; names a machine doesn't have are skipped. Needs `action.power` too; debcontrol's own containers can only be started (0.132.0+) |

*Update automatically* on a container only means "picked by an *Update
Docker containers* task with the first scope" — without such a task
nothing updates on its own.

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
