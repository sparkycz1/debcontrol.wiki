# 🛡️ Security Audit

*A security audit of each machine: debcontrol's own checks (based on [vps-audit](https://github.com/nuver-labs/vps-audit)) and [Lynis](https://cisofy.com/lynis/) with its hardening index from 0 to 100, warnings and suggestions. Every finding says what it means and how to fix it, and can be marked **OK** on a machine where it's fine. Kept per machine and shown across the fleet.*

## In practice

- **How secure is this machine?** Its **Security** tab: *Run audit now*,
  and a minute or a few later a summary (hardening index, failed checks,
  warnings, suggestions, findings marked OK), the **checks**, and Lynis's
  **warnings** and **suggestions** grouped by area (SSH, kernel,
  packages...).
- **How do I fix it?** Each finding has *What it means and how to fix
  it*: an explanation and the steps (for the checks and the most common
  Lynis tests), Lynis's own solution, the `lynis show details <TEST>`
  command and a link to the Lynis control. Where Lynis reports a
  setting's current and recommended value (sysctl, sshd), a table shows
  both — only the row of the setting the finding names (0.153.0+; before,
  every SSH-7408 finding repeated the whole table). A finding Lynis
  reports twice word for word is shown and counted once.
- **It's fine on this machine**: *Mark OK…* (with an optional note why).
  The finding moves to **Marked OK** and no longer counts, on this audit
  and every later one of that machine; *Count again* takes it back.
- **Normal on this machine** (0.152.0+): some findings are how a kind of
  machine works, so they are listed apart with the reason and never
  counted — see [below](#normal-on-this-machine).
- **Which machines are the weakest?** **Security -> Audit**: every
  machine you can see with its newest audit, lowest index first, findings
  marked OK not counted. *Audit all machines* starts an audit everywhere.
- **Every week, unattended**: Scheduling -> new task, action *Security
  audit*.
- **Lynis is not installed, or too old**: nothing to do. Every audit
  installs or updates Lynis first, from CISOfy's repository (from
  0.118.0 always; before, it was an option to tick).

## The checks (from vps-audit)

debcontrol runs its own checks first, over the same SSH connection
([`app/ssh/scripts/security_checks.sh`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/scripts/security_checks.sh)).
They follow [vps-audit](https://github.com/nuver-labs/vps-audit) (MIT
license), reimplemented rather than downloaded: running vps-audit itself
would mean running whatever its GitHub repository holds at the time, as
root, on every machine; it also writes a report file into the current
directory and asks a public web service for the machine's IP address. The
script here ships with debcontrol, only reads, and talks to nothing.

| Check | Fails / to review when |
|---|---|
| Firewall | no input rules drop anything (ufw, firewalld, Proxmox firewall, nftables, iptables) |
| SSH login as root | `PermitRootLogin yes` (fail) or `prohibit-password` (review) |
| SSH login with a password | `PasswordAuthentication` not `no` |
| Brute-force protection | neither fail2ban nor CrowdSec runs (also as a Docker container) |
| fail2ban guards the SSH port | the sshd jail is off, or bans another port than sshd listens on |
| Pending updates | security updates pending (fail), other updates (review) |
| Automatic security updates | unattended-upgrades missing or off |
| Restart pending | `/var/run/reboot-required` exists |
| Failed SSH logins (24 h) | 10 or more (review), 50 or more (fail) |
| Ports open to the network | 10 or more (review), 20 or more (fail) not on localhost |
| SUID programs outside system directories | any on the root file system (container layers left out) |
| sudo log file | no `Defaults logfile` / `log_output` |
| Password quality | pam_pwquality `minlen` below 12 or unset |
| SSH port, running services | for information only |

sshd's settings come from `sshd -T` when connected as root, otherwise from
`/etc/ssh/sshd_config` read the way sshd reads it (Include expanded, first
value wins). The checks run as the SSH account: through the scoped
`debcontrol` account the ones that need root (firewall rules, sudo's
configuration, the full journal) show **not checked**. vps-audit's disk,
memory and CPU checks are left out ([Monitoring](Monitoring) covers them).
The SUID search is capped at five minutes. A machine without Lynis still
gets the checks; the audit then succeeds and says that Lynis is missing.

## Firewall and Fail2Ban

![Security → Firewall](https://raw.githubusercontent.com/wiki/sparkycz1/debcontrol/images/firewall.png)

A **read-only** look at what guards each machine, gathered with the facts
refresh. debcontrol never adds, changes or removes a rule.

- **Machine → Security** opens with a *Firewall and Fail2Ban* panel:
  whether a packet filter is in force and which (ufw, firewalld, the
  Proxmox VE firewall, or nftables itself when none of those manages it),
  the incoming policy, the nftables tables with their chains and rule
  counts, ufw's defaults and rules, and every Fail2Ban jail with failed
  and banned counts and its newest current bans.
- **Security → Firewall** (`/security/firewall`) lists every machine you
  can see, unprotected ones first: *on*, *none* (readable, nothing
  filtering incoming traffic) or *unknown* (not collected yet, or the
  ruleset was not readable), Fail2Ban totals and the newest ban, then the
  newest bans across the fleet. Ban times are the machine's own local
  time, as Fail2Ban prints them.

Reading the ruleset and Fail2Ban needs root; the onboarding sudoers grant
allows exactly `nft -j list ruleset`, `ufw status verbose`,
`fail2ban-client status [jail]` and `fail2ban-client get <jail> banip
--with-time` ([Machine Requirements](Machine-Requirements)). Without
them the page still shows which firewall service runs. REST:
`GET /api/v1/security/firewall` and `GET /api/v1/machines/{id}/firewall`.

## How it works

- debcontrol runs `lynis audit system --cronjob` **on the machine**, over
  the same SSH connection as everything else
  ([`app/ssh/lynis.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/lynis.py)).
  Lynis only reads; nothing on the machine is changed except installing
  or updating Lynis itself.
- **Which Lynis**: the one installed on the machine (`/usr/sbin/lynis`,
  `/usr/bin/lynis`, `/usr/local/bin/lynis`, then `PATH`). debcontrol
  uploads no code of its own. The distributions ship old Lynis releases,
  so from 0.115.0 debcontrol prefers [CISOfy's own signed
  repository](https://packages.cisofy.com/): onboarding adds it
  (`/etc/apt/sources.list.d/cisofy-lynis.list`, key in
  `/etc/apt/keyrings/`), and from then on the newest Lynis arrives with
  ordinary system updates.
- **Every audit installs or updates Lynis first** (from 0.118.0; no
  longer an option): `apt-get update` + `apt-get install lynis`, which
  installs Lynis or upgrades an older one (apt-based
  machines only; elsewhere the audit fails with "Lynis is not
  installed"). Connected as **root**, it also adds CISOfy's repository
  first when the machine has none. Through the scoped `debcontrol`
  account it can't (sudo allows `apt-get`, not writing apt's sources), so
  there it uses the repositories the machine already has: re-run
  onboarding on a machine onboarded before 0.115.0 to add the repository.
- **A machine that can't reach packages.cisofy.com** (no internet, a
  proxy): adding the repository is tested by fetching it once and checking
  that Lynis is offered from it; when that fails, the source and key are
  removed again, so an unreachable repository never breaks later apt
  updates. Lynis then comes from the distribution. A repository already
  configured (by hand, or by the [Ansible playbook](Ansible-Onboarding))
  is left as it is.
- **Root**: Lynis runs as `sudo -n lynis` when the account has a sudo rule
  for it (part of the onboarding line from 0.114.0, see [Machine
  Requirements](Machine-Requirements#-root-access-the-sudoers-line)), or
  directly when connected as root. Without it, Lynis runs unprivileged,
  skips the tests that need root, and the audit is marked **without
  root**: its index is not comparable with a full one.
- **The report** goes to a file in a fresh `mktemp -d` directory owned by
  the account (created empty beforehand, so the account can read it back
  without another sudo). Only the Lynis version, hardening index, test
  count, warnings, suggestions, their `details[]` (a setting's current
  and recommended value), the OS name, firewall software, malware scanner
  and auditd flags, and the vulnerable packages leave the machine; the
  directory is removed afterwards, also on failure.
- **The run log** (from 0.139.0): every run keeps a log —
  debcontrol's timeline and outcome, its checks' results, the install
  step's apt output, Lynis's console output, stderr and the end of
  Lynis's own log file (at most 1 MB) — downloadable as **Download log**
  next to the audit (and in *Earlier audits*). Lynis's console output is
  streamed, so a run cut off by the time limit still brings back how far
  it got, and the error says so ("did not finish within 1200 seconds")
  instead of an empty reason. **On the machine** Lynis logs to
  its usual `/var/log/lynis.log`, emptied right before each run, so it
  always holds exactly the last run (`--logfile`). The file belongs to the account
  debcontrol connects with, so that account can empty and read it while
  Lynis writes into it as root: onboarding creates it for the scoped
  `debcontrol` account, connected as root the audit creates it. A machine
  onboarded before 0.139.0 through the scoped account can't write it (it
  is still root's) — re-run onboarding; until then the log is kept by
  debcontrol only.
- **Background job**: one Celery task per machine
  (`app.tasks.security_audit_jobs.run_security_audit`), Lynis gets up to 20 minutes. An
  audit still waiting or running blocks a second one on the same machine.
- **Interrupted runs**: an audit that is still "running" 40 minutes after
  it started (the worker restarted, or the machine debcontrol runs on was
  being upgraded) is shown as **interrupted** and no longer blocks a new
  run.
- **History**: the last 10 audits per machine are kept (table
  `security_audits`); the tab shows the newest successful one in full and
  the index and counts of the earlier ones.
- **Marked OK** (table `security_audit_suppressions`): per machine, by the
  finding's key: `check:<id>` for a check, `lynis:<TEST-ID>:<hash>` for a
  Lynis finding (one test can report several things, so the hash of its
  text and detail tells them apart). It outlives the audits. Lynis's
  hardening index is Lynis's own and doesn't change.

## Normal on this machine

`app.services.platform_expectations` decides, on every view and from the
machine's own facts, which findings are expected there. They count like
findings marked OK (in the tab's numbers, **Security → Audit**, health
and the API's `active` counts) and the tab lists them in **Normal on this
machine** with the reason:

| Finding | When it is normal |
|---|---|
| Lynis `NETW-3015` (promiscuous interface) | a Proxmox VE node, or any machine with a bridge interface: a bridged port is in promiscuous mode by design |
| Lynis `FIRE-*` (e.g. *iptables module(s) loaded, but no rules active*), the checks *firewall*, *intrusion prevention* and *Fail2Ban on the SSH port* | every IPv4 address of the machine is private (RFC 1918, CGNAT 100.64/10, link-local; IPv6 is judged only when there is no IPv4): it is not reachable from the internet |

Nothing is stored for this: a machine that gets a public address shows its
firewall findings again with the next view. Marking a finding OK by hand
still works the same way and wins over this.

## Permissions and audit log

| What | Permission |
|---|---|
| See the Security tab and Security -> Audit | `machine.view` (scoped to the account's machine groups) |
| Start an audit, install Lynis | `action.updates` (it runs a packaged tool as root and may install a package, like an update) |
| Mark a finding OK, count it again | `action.updates` |
| Download a run's log | `action.updates` (Lynis's log says more about the machine than the findings) |
| **Fix with AI** on a finding | `ai.access` (and a model enabled); what the assistant may then run follows your [command mode](AI-Assistant#-command-mode-my-account--ai-assistant) |
| Schedule it | `scheduling.manage` |

Starting an audit is audited as `machine.security_audit.run` (one machine,
page or API) and `machines.bulk.security_audit.run` (*Audit all
machines*). A scheduled run is recorded by the scheduler, like every other
scheduled action. Marking a finding OK is `machine.security_audit.mark_ok`
(with the note), taking it back `machine.security_audit.unmark_ok`.

## REST API

| Method | Path | |
|---|---|---|
| `GET` | `/api/v1/security-audits` | every visible machine: newest successful audit (`audit`, with `active` counts that leave out findings marked OK) and newest of any outcome (`latest`), without findings |
| `GET` | `/api/v1/machines/{machine_id}/security-audits` | the kept audits, newest first, with `checks` (`id`, `status`, `value`), `warnings` and `suggestions` (`test`, `text`, `detail`, `solution`), `details`, `facts` and `active` counts; every finding has its `key`; `expected` (0.152.0+) maps the keys [normal on this machine](#normal-on-this-machine) to their reason (`bridges`, `private_network`), left out of `active` |
| `GET` | `/api/v1/machines/{machine_id}/security-audits/ok` | the findings marked OK |
| `GET` | `/api/v1/machines/{machine_id}/security-audits/{audit_id}/log` | the run's log as text (`action.updates`); 404 for an audit without one (before 0.139.0, or still running) |
| `POST` | `/api/v1/machines/{machine_id}/security-audits/ok` | mark one OK: `{"key": "...", "label": "...", "note": "..."}`; 201, 200 when it already was, 400 for an unknown key |
| `DELETE` | `/api/v1/machines/{machine_id}/security-audits/ok?key=...` | count it again; 204, 404 when it wasn't marked |
| `POST` | `/api/v1/machines/{machine_id}/security-audits` | start one (Lynis is installed or updated first); a body `{"install_if_missing": ...}` from before 0.118.0 is accepted and ignored; 202 with the pending audit, 409 when an audit is under way or the host key is not confirmed |

An audit's `status` is `pending`, `running`, `succeeded`, `failed` or
`interrupted`; `privileged` is `false` for a run without root. A check's
`status` is `fail`, `warn`, `pass`, `info` or `skip` (not checked).
