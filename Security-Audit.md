# 🛡️ Security Audit

*A security audit of each machine with [Lynis](https://cisofy.com/lynis/): a hardening index from 0 to 100, the warnings to fix first, and suggestions for hardening the system, kept per machine and shown across the fleet.*

## In practice

- **How secure is this machine?** Its **Security** tab: *Run audit now*,
  and a minute or a few later the hardening index, the warnings and the
  suggestions. Each finding links to the Lynis control that explains it.
- **Which machines are the weakest?** **Security -> Audit (Lynis)**: every
  machine you can see with its newest audit, lowest index first.
  *Audit all machines* starts an audit everywhere.
- **Every week, unattended**: Scheduling -> new task, action *Security
  audit (Lynis)*.
- **Lynis is not installed**: tick *Install Lynis with apt-get where it is
  missing* (also an option of the scheduled action), or install it
  yourself.

## How it works

- debcontrol runs `lynis audit system --cronjob` **on the machine**, over
  the same SSH connection as everything else
  ([`app/ssh/lynis.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/lynis.py)).
  Lynis only reads; nothing on the machine is changed (except installing
  Lynis, when asked).
- **Which Lynis**: the one installed on the machine (`/usr/sbin/lynis`,
  `/usr/bin/lynis`, `/usr/local/bin/lynis`, then `PATH`): the
  distribution's `lynis` package, or [CISOfy's own
  repository](https://packages.cisofy.com/) for the newest version.
  debcontrol uploads no code of its own. *Install where missing* runs
  `apt-get update` + `apt-get install lynis`, so only on apt-based
  machines; elsewhere the audit fails with "Lynis is not installed".
- **Root**: Lynis runs as `sudo -n lynis` when the account has a sudo rule
  for it (part of the onboarding line from 0.114.0, see [Machine
  Requirements](Machine-Requirements#-root-access-the-sudoers-line)), or
  directly when connected as root. Without it, Lynis runs unprivileged,
  skips the tests that need root, and the audit is marked **without
  root**: its index is not comparable with a full one.
- **The report** goes to a file in a fresh `mktemp -d` directory owned by
  the account (created empty beforehand, so the account can read it back
  without another sudo). Only the Lynis version, hardening index, test
  count, warnings and suggestions leave the machine; the directory is
  removed afterwards, also on failure.
- **Background job**: one Celery task per machine
  (`app.tasks.jobs.run_security_audit`), Lynis gets up to 20 minutes. An
  audit still waiting or running blocks a second one on the same machine.
- **Interrupted runs**: an audit that is still "running" 40 minutes after
  it started (the worker restarted, or the machine debcontrol runs on was
  being upgraded) is shown as **interrupted** and no longer blocks a new
  run.
- **History**: the last 10 audits per machine are kept (table
  `security_audits`); the tab shows the newest one in full and the index
  of the earlier ones.

## Permissions and audit log

| What | Permission |
|---|---|
| See the Security tab and Security -> Audit | `machine.view` (scoped to the account's machine groups) |
| Start an audit, install Lynis | `action.updates` (it runs a packaged tool as root and may install a package, like an update) |
| Schedule it | `scheduling.manage` |

Starting an audit is audited as `machine.security_audit.run` (one machine,
page or API) and `machines.bulk.security_audit.run` (*Audit all
machines*). A scheduled run is recorded by the scheduler, like every other
scheduled action.

## REST API

| Method | Path | |
|---|---|---|
| `GET` | `/api/v1/security-audits` | every visible machine: newest successful audit (`audit`) and newest of any outcome (`latest`), without findings |
| `GET` | `/api/v1/machines/{machine_id}/security-audits` | the kept audits, newest first, with `warnings` and `suggestions` (`test`, `text`, `detail`, `solution`) |
| `POST` | `/api/v1/machines/{machine_id}/security-audits` | start one; body `{"install_if_missing": false}`; 202 with the pending audit, 409 when an audit is under way or the host key is not confirmed |

An audit's `status` is `pending`, `running`, `succeeded`, `failed` or
`interrupted`; `privileged` is `false` for a run without root.
