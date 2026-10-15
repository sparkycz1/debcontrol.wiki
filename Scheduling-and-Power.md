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

## 🕒 Scheduling

**Scheduling** runs an existing action — system update, update check,
facts refresh, monitoring sample, reboot, shutdown, Wake-on-LAN, a
[security audit](Security-Audit), run command — against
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
