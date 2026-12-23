# 🔔 Notifications

*Rules that send an email, webhook or push message when something happens
on the fleet: events, conditions, recipients, scope, templates, delivery
history and maintenance windows. See [Architecture](Architecture) for
the rest.*

## In practice

- **A rule** says *when* (an event such as "machine unreachable", or a
  condition such as "disk above 90 %"), *for which machines* and *how*:
  email, webhook, ntfy, Gotify, Telegram, Discord, Pushover, Mattermost,
  Slack or Microsoft Teams.
- **Send test** on a rule fires a sample through its channel;
  **History** lists every delivery attempt and why one failed.
- **Planned work?** A [maintenance window](#maintenance-windows) mutes
  the covered machines and can pause their scheduled tasks.
- **Already on it?** [Snooze the problem](#snoozing-a-machine-or-a-check)
  and notifications about it are held back until it recovers (or for a
  time you choose).

> [!TIP]
> Rules can be exported and imported as YAML, so a set of rules can live
> in Git next to the rest of your configuration.

## Where it lives

`/notifications` (`notification.view` to see, `notification.manage` to
change — separate from settings and user management) holds the **rules**,
`/notifications/templates` the wording, `/notifications/history` every
delivery attempt. Everything is also in the REST API (bottom).

## Rules

A `NotificationRule` has a unique `name`, `description`, `enabled`, the
**events** that fire it, optional **conditions**, **recipients**,
**scope** and a **delivery channel**.

- **Recipients** (email only): listed users plus every active account
  holding one of the listed **roles**, re-evaluated at each firing and
  deduplicated. Accounts that are disabled or have no email
  (`User.email`, set on **My account** or by an admin; not used for
  login) are skipped.
- **Scope**: machines and/or machine groups. Empty = every machine. Events
  that aren't about a machine (fleet summary, endpoint checks) always
  match.
- The pickers on the form filter as you type (`checklist-filter.js`).

## Events

A fixed, code-defined set (`NotificationEventType`). Every event provides
`{event}`, `{timestamp}` (UTC ISO-8601) and `{details}`; machine events
also `{machine_name}` and `{machine_ip}`.

| Event | Fires when | Extra placeholders / `{details}` |
|---|---|---|
| `machine.unreachable` | a known-reachable machine stops answering | `{guests}` (also `{details}`): the VMs and containers that went down with a Proxmox VE host, otherwise empty |
| `machine.reachable_again` | it answers again | — |
| `machine.update_run.failed` | an update run fails | `{details}`: the run's error |
| `machine.update_run.succeeded` | an update run succeeds | `{details}`: its output |
| `machine.onboarded` | onboarding finishes | — |
| `machine.condition_matched` | all of a rule's conditions match (added automatically to rules with conditions) | `{rule_name}`, `{condition_summary}` |
| `machine.config_changed` | a facts refresh found tracked facts changed | `{changes}`, one line per change |
| `machine.security_updates` | new security updates are pending | `{package_count}`, `{packages}`, `{cves}` |
| `machine.reboot_required` | the machine newly needs a reboot | `{details}`: running kernel |
| `machine.smart_failed` | a disk's S.M.A.R.T. health turned FAILED | `{devices}` |
| `machine.disk_warning` | a facts refresh found new warning or critical [disk events](Monitoring#disks): error counters growing, wear or temperature over the threshold, ZFS errors, a disk missing | `{devices}`, `{details}`: one line per event, `{status}` |
| `machine.service_failed` | systemd units entered the failed state | `{units}` |
| `machine.disk_full_predicted` | a filesystem is forecast full within 7 days | `{mount}`, `{days}` |
| `machine.zfs_pool_unhealthy` | a ZFS pool left ONLINE | `{pools}` |
| `machine.backup_failed` | a Proxmox VE backup, or a Backup Server job/task, newly failed | `{details}`: one line per failure |
| `machine.mail_queue_backlog` | a Mail Gateway queue reached 50 deferred/held | `{count}` |
| `machine.cluster_quorum_lost` | a Proxmox VE cluster lost quorum | `{cluster}`; `{details}`: offline nodes |
| `machine.ups_on_battery` | a UPS the machine's NUT serves went on battery (monitoring sample, [UPS](Monitoring#devices-pcie-usb-ipmi-and-ups)); urgent | `{ups}`; `{details}`: status, charge, runtime, load |
| `machine.ups_power_restored` | that UPS is back on mains | `{ups}`, `{details}` |
| `machine.config_backup_failed` | a [configuration backup](Configuration-Backups) of the machine failed (started by hand or scheduled) | `{details}`: the error |
| `machine.login_new_address` | an SSH login from an address [nobody used on that machine before](Access-and-Scheduled-Jobs#ssh-logins) (0.167.0+) | `{addresses}`; `{details}`: time, account, address and method per login |
| `machine.scheduled_job_problem` | a systemd timer or cron job [failed or did not run](Access-and-Scheduled-Jobs#scheduled-jobs) (0.167.0+) | `{jobs}`; `{details}`: schedule, account and reason per job |
| `machine.health_degraded` | a machine's [health](Monitoring#machine-health) got worse (OK → warning, warning → critical, ...) | `{status}`, `{previous_status}`, `{problem_count}`, `{problems}`: one line per problem |
| `machine.health_recovered` | a machine's health is back to OK | `{status}`, `{previous_status}` |
| `fleet_summary.generated` | the AI's scheduled fleet summary is ready | `{details}`: the report |
| `endpoint.down` | an endpoint check failed twice in a row | `{endpoint_name}`, `{endpoint_target}` |
| `endpoint.recovered` | it succeeds again after an announced outage | same |
| `endpoint.cert_expiring` | a certificate enters its warning window | also `{days}`, `{expires_at}` |
| `endpoint.domain_expiring` | the registration of a [Domain check](Checks-and-Status-Page#endpoint-checks) enters its warning window (0.168.0+) | also `{days}`, `{expires_at}` |
| `docker.update.succeeded` | a [Docker](Docker#updating-a-container) container update finished | `{container}` |
| `docker.update.failed` | a container update failed (also when the old container was put back) | `{container}`; `{details}`: the job's error |
| `docker.update.blocked` | the vulnerability gate stopped a container update; nothing changed | `{container}`; `{details}`: the gate's reason |
| `docker.stack.failed` | deploying a stack failed, was rolled back or was stopped by its vulnerability gate, or an action on a Compose project failed | `{stack}`; `{details}`: the job's error |
| `docker.backup.failed` | a restic backup run or a test restore on the Docker tab failed | `{backup}`; `{details}`: the job's error |
| `docker.stack.drift` | a managed stack turned to [drift](Docker#drift) (files, commit or containers changed on the machine outside debcontrol) | `{stack}`; `{details}`: one line per finding |
| `docker.container.crashed` | a Docker container exited with an error since the previous monitoring sample ([Docker](Docker#notifications)) | `{containers}`; `{details}`: each container's exit code |
| `docker.container.restart_loop` | a Docker container exited 3 or more times since the previous sample | `{containers}`; `{details}`: how many times |
| `docker.container.oom` | the kernel killed a process in a Docker container for running out of memory | `{containers}`; `{details}`: the containers |
| `docker.container.unhealthy` | a Docker container's health check turned unhealthy | `{containers}`; `{details}`: the containers |
| `docker.container.autoheal` | [autoheal](Docker#autoheal) restarted an unhealthy container, or gave up for this hour | `{containers}`; `{details}`: e.g. `api: restarted (1 of 3 this hour)` or `...; gave up` |

Health events (`app.services.health_events`) fire once on the transition
and never when the previous state is unknown, so upgrading debcontrol
doesn't page anyone about old problems.

### A Proxmox VE host and its guests

When a host goes down, its VMs and containers go with it: one message, not
twenty (0.165.0+, `app.services.host_outage`).

- When a machine stops answering, its host (or its guests) is checked in the
  same sweep, so cause and consequence are known at once.
- The host's notification lists the guests that went down within 15 minutes
  of it. Their own are recorded in the history as **suppressed**, with
  "runs on "pve1", which reported it". The same goes for "reachable again".
- **Per rule**: a rule that watches only the guest, and not its host, still
  fires.
- A guest that doesn't answer 10 minutes after its host is back is announced
  on its own.
- A guest that goes down while its host answers is announced as always.

Guests are matched to machines like on the [Proxmox](Proxmox) tab. Problem
lists and availability history keep showing every machine.

**Adding an event**: add a member to the enum (no migration — stored as
JSON), call `app.services.notifications.notify(db, event, machine=…,
context=…)` right after the commit that makes it true, and add default
templates to `_DEFAULT_TEMPLATES` for **every** shipped locale.

## Conditions: thresholds instead of a fixed event

A rule can carry conditions such as "CPU over 90 %" or "/var over 85 %",
evaluated by a Beat sweep (Settings → Checks & retention → Notifications,
default 60 s). Fields come from a fixed registry
(`app.services.condition_fields.CONDITION_FIELDS`):

| Field | Type |
|---|---|
| `machine.os_id`, `.os_version`, `.kernel_version`, `.cpu_architecture` | string |
| `machine.cpu_cores`, `.uptime_seconds`, `.upgradable_count`, `.security_upgradable_count` | number |
| `machine.reboot_required`, `.is_reachable` | bool |
| `monitoring.cpu_percent`, `.cpu_iowait_percent`, `.load1/5/15`, `.ram_percent`, `.failed_services_count` | number |
| `monitoring.gateway_latency_ms`, `.internet_latency_ms`, `.internet_loss_percent`, `.dns_ms`, `.ntp_offset_ms` (either way; [connectivity from the machine](Monitoring#connectivity-from-the-machine)) | number |
| `monitoring.filesystem_use_percent` (needs a mount point) | number |
| `monitoring.max_temperature_c`, `.smart_failed_count` (bare metal) | number |
| `monitoring.disk_full_days` | number |
| `docker.unhealthy_count`, `.restarting_count`, `.image_updates_count`, `.exited_error_count` | number |
| `docker.critical_vulnerabilities`, `.high_vulnerabilities` (images the containers use, from their latest [scans](Docker#images-and-vulnerability-scans); no match before the first scan) | number |
| `docker.backup_age_hours` (since the machine's last successful [Docker backup](Docker#backups-restic); no match without one) | number |

Operators: `gt gte lt lte eq ne` for numbers/booleans, plus `contains
not_contains in not_in` for strings. All conditions must match (AND; use
two rules for OR). A rule notifies on the false→true transition per
machine (`NotificationConditionState`), optionally only after the match
held for `sustained_seconds`. `monitoring.*` fields use the latest sample;
no sample = no match.

Thresholds (`gt`/`gte`) are drawn as dashed lines on the machine's
Monitoring charts.

### Rules as YAML

Conditions can be added row by row or pasted as YAML. A whole rule
exports and imports as YAML (`/notifications/rules/{id}/export`,
`/notifications/rules/export`, `/notifications/rules/import`), with
recipients, scope and template referenced by email/name. Import upserts
by `name`; YAML aliases and anything nested more than 64 levels deep are refused.

```yaml
name: High CPU on web servers
enabled: true
conditions:
  - field: monitoring.cpu_percent
    operator: gt
    value: "90"
    sustained_seconds: 300
recipients:
  users: [oncall@example.com]
  roles: [Operators]
scope:
  machine_groups: [Web]
template_name: High CPU alert
```

## Templates

Templates are plain text with `{placeholder}`s substituted by
`str.format_map` — no logic, no code; an unknown placeholder stays as
literal text.

- **Per event**: `/notifications/templates` shows each event's subject and
  body. The **built-in defaults are localized** — each recipient gets
  them in their own `User.locale` (English and Czech ship). An edited
  **override** is one text for everyone; *Reset to default* deletes it.
- **Custom templates**: named subject/body pairs a rule can pick in its
  Delivery section instead of the per-event text. Deleting one in use
  falls the rule back to the default.

## Delivery

Each rule picks one channel:

- **Email** — SMTP relay in Settings → Integrations (password encrypted;
  choosing the encryption fills in the usual port). One email per
  recipient, rendered in their language. With SMTP off, email rules are a
  silent no-op.
- **Webhook** — one JSON POST per rule: `{"event", "rule_name",
  "subject", "body", "machine_name", "machine_ip", "timestamp"}`. Put any
  secret in the URL itself (as Slack/Discord do). Only
  `notification.manage` accounts see the full URL; everywhere else —
  view-only accounts, the delivery history and error messages — it is
  shortened to `https://host/…` (`push_channels.redact_url`).
- **Push** (`app.services.push_channels`): one HTTPS request each.

| Channel | URL | Token (encrypted, write-only) | Recipient |
|---|---|---|---|
| ntfy | topic URL | access token, for protected topics | — |
| Gotify | server URL | application token | — |
| Telegram | — | bot token | chat id |
| Discord | webhook URL | — | — |
| Pushover | — | application token | user/group key |
| Mattermost | incoming webhook URL | — | — |
| Slack | incoming webhook URL | — | — |
| Microsoft Teams | Workflows webhook URL | — | — |

Mattermost and Slack get the subject in bold and the body as one message.
Teams gets an Adaptive Card (the format Microsoft's Workflows "Post to a
channel when a webhook request is received" expects; the older Office 365
connector webhooks are being retired). All three URLs carry their secret
in the path, so they're shortened in the history like a webhook's.

Tokens are never shown again, never exported (an import may supply
`channel_token`; the API only reports `channel_token_set`) and masked out
of error text.

`notify()` finds every enabled rule for the event whose scope matches and
sends per rule (two rules matching the same person send two messages).
Failures are logged and recorded, never raised — a notification can't
break the job that triggered it. No retries.

## The AI's reading of the likely cause

A rule can ask for it (`NotificationRule.ai_summary`, off by default;
`app.services.ai_cause`). It applies to **Service failed** and **Update
run failed** only.

- **What is read**: the last 30 journal lines of the failed units (the
  first three), fetched from the machine, or the end of the failed update
  run's output. That excerpt, the machine's name and the event are sent
  to the AI provider — which is why this is a per-rule choice.
- **What is added**: at most three short sentences and one next step,
  under the details, marked *Likely cause (AI, not verified)*. The
  placeholder `{ai_summary}` holds the same text (empty when there is
  none) and a webhook's payload carries it as `ai_summary`.
- **Which model**: the one chosen for the fleet summary, else the first
  model enabled for the assistant. Usage is recorded and counts towards
  the token limits.
- **Never in the way**: no model, a limit reached, nothing to read or a
  provider error — the notification goes out as it always did. The AI is
  asked once per event, however many rules want it.
- The log excerpt is untrusted data: the model is told not to follow
  anything in it, and its answer only ever becomes text in a message.

In the YAML/JSON form and the REST API the field is `ai_summary`.

## Throttling

A rule's **At most one notification every (minutes)** box
(`NotificationRule.throttle_minutes`, empty = no limit, up to a week):

- The same event about the same machine (or the same endpoint check) is
  sent at most once per window. A different machine, check or event has its
  own window, so a recovery still arrives after the outage notice.
- What arrives inside the window is not sent; the history lists it as
  **throttled**.
- The first notification after the window ends with a line saying how many
  were held back and since when. Webhooks get the number as `held_back`.
- The window is read from the delivery history itself (the rule's last
  `sent` row for that event and source), so there is no extra state. A
  failed send does not start a window.
- Fleet-wide events with no machine or check (the fleet summary) share one
  window per rule and event.

In the YAML/JSON form and the REST API the field is `throttle_minutes`.

## Quiet hours and the daily summary

Each rule can hold back notifications instead of sending them at once
(**Quiet hours and daily summary** on the rule form). Times are `HH:MM` in
the instance's time zone (`TZ`, see [Installation](Installation)).

- **Quiet hours** (`quiet_hours_start`–`quiet_hours_end`, may cross
  midnight, e.g. 22:00–07:00): what arrives inside them is held and goes
  out as **one message** when they end.
- **Urgent events still go out** at once (`quiet_hours_urgent`, on by
  default): a machine unreachable, a failing SMART disk, an unhealthy ZFS
  pool, a lost cluster quorum, a UPS on battery, an endpoint down, and health turning
  critical. Turn it off and quiet hours hold everything.
- **Daily summary** (`digest_time`): every notification that isn't urgent
  is collected all day and sent once, at that time, as one message.
  Urgent ones still go out at once. With a summary time, what quiet hours
  held also waits for the summary.
- **Fleet status in the summary** (`digest_fleet_status`, the morning fleet
  summary): the summary starts with the state of the rule's machines (its
  scope, or all of them): count and [health score](Monitoring#machine-health),
  OK/warning/critical, unreachable machines, pending security updates,
  snoozed problems and the five machines needing attention most, each with
  its worst problem. With it on, the summary goes out every day, even when
  nothing was collected.

How it works:

- A held notification is a `NotificationHeldItem` row (rule, event,
  rendered context) and a delivery-history row with status **held**,
  saying until when.
- A Beat task (`app.tasks.notification_jobs.send_due_notification_digests`, every
  minute) sends what is due through the rule's own channel: email to each
  recipient in their own language, push services and webhooks in the
  default language. A webhook gets the event `notification.digest`. Each
  listed notification is one line (`HH:MM  subject`), at most 100, the rest
  counted. The items are removed once sent; the summary's own delivery is
  one history row per target (`sent` or `failed`).
- Throttling applies first: a throttled notification is not held as well.

In the YAML/JSON form and the REST API the fields are
`quiet_hours_start`, `quiet_hours_end`, `quiet_hours_urgent`,
`digest_time` and `digest_fleet_status`. Quote the times in YAML
(`"07:30"`); an unquoted `7:30` is read as a number and refused.

## Delivery history and testing

Every attempt is a `NotificationLog` row (rule, event, channel, target,
`sent`/`failed`/`suppressed`/`throttled`/`held`, error, test flag). `/notifications/history`
shows the latest 200 (`?rule_id=` for one rule). Kept for
`notification_log_retention_days` (default 90).

**Send test** on a rule fires a sample through its channel and template —
email only to the admin clicking it, a webhook/push to its real target —
logged as a test.

## Maintenance windows

**Scheduling → Maintenance windows** (`/scheduling/maintenance`; old
`/notifications/maintenance` URLs redirect; `notification.view` /
`.manage`): a named time range (≤ 31 days) covering all machines, groups
and/or machines.

- While active, notifications **about covered machines** are withheld and
  recorded as **suppressed** with the window's name. Endpoint checks and
  the fleet summary are not muted.
- Condition rules that became true during the window don't re-announce
  afterwards; they fire again only after clearing and tripping again.
- **Pause scheduled tasks** (default on for new windows): scheduled tasks
  skip covered machines; manual actions are never blocked.
- *End now* ends it early; *Delete* removes it. Overview shows a banner.
- Audited as `maintenance_window.create`/`.update`/`.end`/`.delete`.

## Snoozing a machine or a check

"I know about this one." On a machine's Overview, on a check's page, and
with the **Snooze** button of an unreachable machine or a failing check in
[Needs attention](Monitoring#needs-attention) (`machine.manage`): a
duration (until it recovers, or 1 hour to 7 days) and an optional note.
Before 0.164.0 this was called *acknowledging*; the API and the audit
action codes keep that name. A single problem of a machine that is up (a
full disk, a failed service) is snoozed [on its
own](Monitoring#machine-health), which leaves the machine's other
notifications alone.

- While it is active, notifications about that machine or check are
  withheld and recorded as **suppressed** with "acknowledged by <user>".
  Never withheld: the recovery itself, and the result of an update someone
  started (`machine.update_run.*`) or an onboarding.
- It ends when the machine is reachable again after being unreachable, or
  the check passes again; when its time is up; or when someone clears it.
  A problem on a machine that stays reachable (a full disk, a failed
  service) is not ended by the reachability check, so give it a duration
  or clear it by hand.
- A snoozed machine that is unreachable no longer counts in its health
  either; it counts again once the time is up.
- The page shows who snoozed it, when, until when and the note; the
  machine and check lists show a "snoozed" badge.
- Unlike a maintenance window it does not pause scheduled tasks, and it
  covers exactly one machine or check.
- Audited as `machine.acknowledge` / `machine.acknowledge.clear` and
  `endpoint_check.acknowledge` / `endpoint_check.acknowledge.clear`. An
  acknowledgement that ends on its own is not audited.

REST API: `POST /api/v1/machines/{id}/acknowledge` and
`POST /api/v1/checks/{id}/acknowledge` with `{"hours": 8, "note": "..."}`
(omit `hours` for "until it recovers"), `DELETE` on the same path to clear.
Machines and checks carry an `acknowledgement` object (or `null`).

## Audit logging

Rule and template changes are audited (`notification_rule.create`/
`.update`/`.delete`/`.import`/`.test`, `notification_template.update`/
`.reset`, `notification_custom_template.create`/`.update`/`.delete`).
Individual sends are not — they're in the delivery history.

## REST API

`/api/v1/notifications/…` uses the same permissions, audit codes and
validation (`app.services.notification_rules`) as the web pages.

| Method & path | What it does |
|---|---|
| `GET /rules`, `GET /rules/{id}` | Rules in the YAML-export shape plus `id` (webhook URL shortened for view-only tokens) |
| `POST /rules` · `PUT /rules/{id}` · `DELETE /rules/{id}` | Create (409 on duplicate name) · replace · delete |
| `POST /rules/import` | Import a list, upsert by name, all or nothing |
| `POST /rules/{id}/test` | Send test (email to the token owner) |
| `GET /history?rule_id=&limit=&offset=` | Delivery history |
| `GET /templates` · `PUT/DELETE /templates/{event_type}` | Per-event templates · override · reset |
| `GET/POST /custom-templates` · `PUT/DELETE /custom-templates/{id}` | Custom templates |
| `GET/POST /maintenance-windows` · `PUT/DELETE /maintenance-windows/{id}` · `POST …/{id}/end` | Maintenance windows |
