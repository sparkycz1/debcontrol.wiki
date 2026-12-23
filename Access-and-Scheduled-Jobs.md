# 🔑 Access and Scheduled Jobs

Who gets onto your machines over SSH, with which key, and what the machines
run by themselves (0.167.0+). Read-only, over the same SSH connection as the
other checks, every 10 minutes; turned off in **Settings → Checks &
retention → Access and scheduled jobs**.

## In practice

| I want to… | Go to |
|---|---|
| see who signed in, from where and with which key | **Security → SSH logins** |
| hear about a login from an address never seen before | a [notification rule](Notifications) with *SSH login from a new address* |
| know where a key works, and who has sudo | **Security → Accounts and keys** |
| take a leaver's key off every machine | **Security → Accounts and keys** → the key → **Remove from the ticked devices** |
| see which timers and cron jobs failed or did not run | **Health → Scheduled jobs** |
| see all of it for one machine | the machine's **Security** tab → **Access and scheduled jobs** |

## SSH logins

- Every accepted login: when, account, address, and the key (by the name it
  has in `authorized_keys`) or *password*. debcontrol's own logins (its
  account, its address **and** its key) are left out.
- **New address**: nobody signed in to *that machine* from there before. For
  IPv6 the /64 network counts, since a device changes the rest by itself.
  The first reading of a machine only sets what is known and tells nobody.
- **Failed attempts** are added up per day and address. No notification: a
  machine reachable from the internet gets them all day.
- Logins are kept 90 days (Settings, empty = for ever). An address nobody
  signed in from for that long counts as new again.
- Only lines the system itself wrote to the journal count (`_UID=0`), so a
  local account can't forge a login. A machine without systemd's journal
  shows none.

## Accounts and keys

- Listed: accounts a person can sign in to, and any account with an SSH key.
  With each: sudo (*full* or *some commands*), whether its password is set,
  locked or missing, and its keys.
- Keys come from `~/.ssh/authorized_keys` of each account (and Proxmox VE's
  shared file). A server with another `AuthorizedKeysFile` in `sshd_config`,
  or keys served by a command, is not covered.
- A key or a sudo right that came or went is a change in the machine's
  [history](Inventory) and is sent with `machine.config_changed`.

### Removing a key

Needs `action.terminal` and is confirmed each time. A background task per
machine takes the key out of every account there that has it, running *as
that account*; the page shows how each machine went, and the audit log has
`ssh_key.remove`. Sessions already open stay open.

- **debcontrol's own key can't be removed**, checked when you ask and again
  just before it happens.
- Changing another account's file needs root or full sudo. With the scoped
  `debcontrol` account the result is *not allowed to change it*: remove the
  key by hand there.

## Scheduled jobs

systemd timers and cron (`/etc/crontab`, `/etc/cron.d`, `/etc/cron.hourly`
and friends, every user's crontab): schedule, last and next run, and state.

| State | Timer | cron |
|---|---|---|
| **failed** | its service ended with an error | cron logged a failure (Debian's cron does with `EXTRA_OPTS="-L 5"`) |
| **did not run** | overdue, or enabled but not running | its time passed and the journal shows no start |
| **in order** | the last run succeeded | it started. cron itself does not say whether the job succeeded |
| **not known** | never ran | too little journal to tell |

A job that goes wrong sends `machine.scheduled_job_problem` once. For a job
whose *result* matters, use a [push check](Checks-and-Status-Page).

A cron job's full command line may hold a password, so only accounts with
`action.terminal` see it; the others see the program's name.

## What the machine must allow

As root nothing. The scoped `debcontrol` account needs the
[sudoers line](Machine-Requirements) of 0.167.0 or newer. On a machine set up
earlier the pages say what could not be read; re-run onboarding or paste the
new line from the machine's **Settings** tab.

## REST API

`GET /api/v1/security/logins`, `/security/failed-logins`,
`/security/accounts`, `/security/ssh-keys`, `/security/ssh-keys/removals`,
`/scheduled-jobs`, and `POST /api/v1/security/ssh-keys/remove`; see
[REST API](REST-API).
