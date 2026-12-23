# 🖥️ Terminal, Logs and Runbooks

*Working on a machine from the browser: the interactive SSH terminal and its optional recording, the journal and log file viewer, and runbooks - saved command sequences that can be run without holding a shell.*

## In practice

- **Terminal** tab: a real shell in the browser, for accounts with the
  Terminal permission. With recording turned on (Settings -> Security)
  everything it prints can be replayed from Audit -> Terminal recordings.
- **Logs** tab: the systemd journal with filters by unit, priority, time
  and text, files under the allowed paths, container logs, and live
  follow. Filter sets can be saved and reused on any machine.
- **Runbooks**: write a procedure once (needs the Terminal permission),
  then anyone with *Run runbooks* can run it on a machine or a group -
  after a preview of the exact commands, with every run recorded.

## Logs

**Logs** (`action.terminal`, not `machine.view` — reading logs is a higher
trust level) is a live SSH read on every view; nothing is stored, only
that a view happened is audited. Sources: the **journal**, **one file**
under the `LOG_FILE_ALLOWED_PATHS` allowlist (typed or browsed), **one
Docker container**, or **a whole Compose stack** (0.126.0+).

- Journal filters: **priority** (`-p`), **unit** (`-u`), **boot** (`-b 0`
  … `-20`), search, since/until. Lines are colored by their real priority
  (`journalctl -o json`).
- **Hide debcontrol's own sessions** drops the sshd/logind/sudo lines
  debcontrol's own logins cause, matched on journald fields.
- **Level** (0.126.0+, files and Docker): *errors* or *warnings and
  errors* - a fixed list of words (`error`, `fatal`, `panic`,
  `exception`, `traceback`, `denied`, ... and `warn`, `warning`,
  `deprecated`) matched as whole words, case-insensitive, also when
  following live. The journal keeps its real priority filter.
- **Compose stack** (0.126.0+): the container list has a *Stacks* group;
  picking one merges the logs of every container of that project
  (`com.docker.compose.project` label), each line prefixed with its
  container's name and sorted by time. Following live follows every
  running container of the stack. Docker → Stacks links each project to
  its logs.
- **Download** (0.126.0+) saves the current view - same source and
  filters, the last 20,000 lines whatever the page shows (at most 5,000)
  - as a `.log` file; audited as `machine.logs.view` with `download`.
- **The AI assistant** (0.140.0+) can read the journal the same way
  (`get_service_logs`, needs `action.terminal`, at most 200 lines), audited
  as `machine.logs.view` with `via: ai_assistant` ([AI
  Assistant](AI-Assistant#-what-runs-and-when)).
- **Saved log views** (per account, offered on every machine; they keep
  the level too); REST
  `GET/POST /api/v1/account/saved-log-views`.
- **Follow live** streams over a WebSocket (`journalctl -f`, `tail -F`,
  `docker logs -f`), authenticated like the terminal, capped at one hour,
  audited as `machine.logs.follow` / `.follow_end`. Web-only.
- REST snapshot: `GET /api/v1/machines/{id}/logs` (`level`, a stack as
  `container=@<project>`, `lines` up to 20,000).

### Searching the logs of all machines

**Logs** in the menu (`/logs`, 0.168.0+, `action.terminal`) asks the systemd
journals of many machines one question and puts the answer in one list, the
newest line first.

- Give a text, a unit or a priority (at least one of them), a time (last 15
  minutes to 30 days, or exact) and, if you like, a group or some machines
  by name, address or tag. The text is taken literally; in small letters it
  matches any case.
- Only the **journal** is searched. Log files and Docker logs stay on each
  machine's own Logs tab.
- The machines are asked at that moment over SSH; nothing is stored. One
  search covers at most 200 machines, shows 1,000 lines (500 of one machine)
  and ends after 45 seconds.
- A machine that could not be read is listed with the reason. *May not read
  the journal* means that debcontrol's account needs the `systemd-journal`
  group there; the lines of its own journal, if any, are still shown.
- Audited as `logs.search`: what was looked for and on which machines, never
  what was found.
- REST: `GET /api/v1/logs/search`.

## 🖥️ Interactive SSH terminal

**Terminal** opens a real shell in the browser — the most powerful
capability in the app:

- its own permission, `action.terminal`, and a pinned host key;
- start and end are audited (`machine.terminal.open` / `.close` with
  duration); keystrokes never are, output only when recording is on (see
  [Recording terminal sessions](#recording-terminal-sessions));
- a WebSocket authenticated by hand (session cookie, permission, scope,
  required second factor, same-origin check) before `accept()`, checked
  again every 20 seconds, so revoking the session closes the terminal;
  hard 2-hour cap;
- AsyncSSH PTY with raw bytes; binary frames for terminal data, JSON text
  frames for `resize` / `error`;
- **xterm.js 6, vendored** (`@xterm/xterm` 6.0.0, `addon-fit` 0.11.0,
  `addon-webgl` 0.19.0). The WebGL renderer keeps ANSI colors working
  under `style-src 'self'` (xterm's DOM renderer injects `<style>`, which
  CSP blocks); if WebGL is unavailable, `xterm-csp.css` supplies those
  rules (only 24-bit color is lost). To upgrade, replace the vendored files
  from the npm tarballs and check the terminal in a real browser for CSP
  errors.
- Not in the REST API.
- **A shell inside a Docker container** (the [Docker](Docker#shell-and-files-inside-a-container)
  tab's *Shell*) is this same WebSocket with `?container=<name>`, running
  `docker exec -it` into it: same permission, cap and recording, audited
  as `machine.container.shell.open` / `.close`.
- **A console into a Proxmox guest** (0.145.0+, the guest page's
  *Console*, see [Proxmox](Proxmox#guest-console)) is the same WebSocket
  with `?guest=<vmid>`: `pct enter` for a container, `qm terminal` for a
  VM's serial console, only for a running guest on that node. Same
  permission, cap and recording, audited as `machine.guest.console.open` /
  `.close`.

### Several terminals, reconnecting, a key bar (0.147.0+)

**Terminals** (`/terminals`, `action.terminal`; from a machine's Terminal
tab, *More terminals*, or the Machines list's menu) opens the terminals of
several machines on one page, as **tabs** or **side by side** in a grid,
up to 8 (the same machine twice is fine). Each pane is that machine's own
terminal over the same WebSocket: same permission, cap, recording and
audit. Adding or closing one never reloads the page, so the others keep
running; the address keeps the open ones (`?m=<id>&m=<id>&layout=grid`)
for a reload or a bookmark.

![Two terminals side by side](images/terminals.png)

Every terminal (machine, container shell, guest console) shares
`partials/terminal.html` and `static/js/terminal.js`
(`DebcontrolTerminal.create(pane)`):

- **Reconnects by itself** when the connection drops (network gone, a
  laptop waking up, debcontrol restarted, the machine rebooting): after
  1, 2, 4 ... up to 30 seconds, at most 8 times, at once when the tab
  becomes visible again or the network comes back, and not while the tab
  is hidden. A reconnect is a **new SSH session** (what ran in the old
  shell is gone, use `tmux` or `screen` to keep it) and the terminal says
  so. A session that **ended** (`exit`, the time limit: close code 1000)
  or was **refused** (permission, host key: 1008) does not; its
  *Reconnect* button starts a new one.
- **Key bar** for a phone's keyboard: Esc, Tab, arrows (in the
  application cursor mode when the program asks for it), Home/End,
  PgUp/PgDn, `|` `~` `/` `-`, Ctrl+C and a sticky **Ctrl** and **Alt**
  that apply to the next key. Shown on touch screens, on any screen with
  the *Keys* button.

### Recording terminal sessions

Off by default; turned on in **Settings → Security → Terminal session
recording**. When on, `terminal_ws.py` hands everything the session prints
to a `Recorder` (`app/services/terminal_recording.py`) and saves one
`TerminalRecording` row when the session ends.

- **Output only.** What is typed is never recorded, so a password entered
  at a prompt that does not echo is not there. Anything the session
  prints is — including a secret someone displays. The terminal page says
  the session is recorded before it starts.
- **Format.** asciicast v2 lines (`[seconds, "o", text]`, `"r"` for a
  resize), compressed with zlib and encrypted with `encrypt_secret` into
  `data_encrypted` — so the full backup re-encrypts it like every other
  secret. At most 4 MB of output per session; past that the session
  continues and the recording is marked cut short.
- **Watching.** **Audit → Terminal recordings** lists the sessions and
  replays one in the same vendored xterm.js (`terminal-player.js`: play,
  pause, speed, long pauses shortened to two seconds). It needs
  `audit.view`, not `action.terminal`, and each viewing is audited
  (`terminal.recording.view`). The `.close` audit entry carries the
  `recording_id`.
- **Retention.** Its own setting, 30 days by default, empty for forever;
  `purge_old_terminal_recordings` runs daily and keeps running after
  recording is turned off.
- **REST API.** `GET /api/v1/terminal-recordings` and
  `/api/v1/terminal-recordings/{id}` (with the events), same permission
  and the same audit entry. The switch and the retention are read-only in
  `GET /api/v1/settings`.
- xterm opens with its DOM renderer for a moment before the WebGL addon
  takes over, so a terminal page logs a few blocked `<style>` injections
  in the browser console. That is the CSP working; the browser smoke test
  expects it on the player page only.

## Runbooks

A **runbook** (`app.services.runbooks`, `/runbooks`) is a saved sequence
of one-line shell commands, run in order on a machine as the machine's own
account; a step that exits non-zero stops the rest.

- **Two trust levels on purpose.** Writing or changing a runbook takes
  `action.terminal` - it is writing shell commands. Running one takes
  `runbook.run` only, on machines the account may see. No existing role
  gets `runbook.run` at upgrade.
- **Parameters cannot become commands.** A step may use `{{key}}`; the
  value is checked against `[A-Za-z0-9_.:/@=+,-]{0,200}` *and* put into
  the command with `shlex.quote`. Either alone would do; both are there
  because the person supplying the value is deliberately less trusted
  than the one who wrote the step.
- **Preview, then run.** The preview renders the exact commands and lists
  the machines (ones without a confirmed host key are skipped); nothing
  starts before the confirmation. One `RunbookRun` per machine under a
  shared `batch_id`, one Celery task each (`run_runbook`), output stored
  step by step. The run keeps its rendered commands, so its record
  survives edits and deletion of the runbook.
- Audited as `runbook.create` / `.update` / `.delete` / `.run`.
- REST: `/api/v1/runbooks` (CRUD), `POST /api/v1/runbooks/{id}/run`,
  `GET /api/v1/runbooks/runs/{batch_id}`. Not a scheduled action and not
  an AI tool (yet).
