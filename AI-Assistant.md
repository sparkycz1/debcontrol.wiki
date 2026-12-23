# 🧠 AI Assistant

The **AI** tab: ask in plain language — *"install apache2 on group
web-servers"*, *"how many machines still need updates?"*, *"reboot db1"* —
and a third-party model helps you do it on your fleet. It is the most
powerful and most dangerous feature here; this page is mostly its
safeguards. **Read it before enabling it.**

> [!IMPORTANT]
> **By default nothing the assistant proposes runs until a human clicks
> Confirm on a screen showing the literal command and every target machine
> by name.** Each account chooses this itself (**My account → AI
> assistant**, from 0.139.0): *Not allowed*, *Ask me* (the default) or
> *Allowed* — see [Command mode](#-command-mode-my-account--ai-assistant).
> Every action starts in exactly one place,
> [`app/services/ai_actions.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/ai_actions.py)
> (`start_actions`), with the same checks for a Confirm and for an
> automatic start. The task that talks to the model
> (`app/tasks/ai_jobs.py`) only *records* a proposal.

## In practice

1. **Settings → AI**: enable a provider, paste its API key, fetch the
   models and switch on the ones you want.
2. Give the people who should use it the `ai.access` permission.
3. Open **AI** in the header (it appears once a model is enabled) and ask. Read-only questions are answered right away;
   anything that touches a machine shows the exact command and every
   target, and waits for your **Confirm** (unless your command mode says
   otherwise).

The chat reads like any messenger: the newest message at the bottom and
kept in view (it follows new messages only while you are at the bottom,
so scrolling up to read is never interrupted), the message box under it
(**Enter** sends, **Shift+Enter** is a new line). Answers are rendered as
Markdown (lists, tables, code blocks; raw HTML is escaped). Each proposed
command has a **Copy** button.

From 0.140.0:

- **Pictures**: *Add picture* under the message box (or paste a
  screenshot into it) attaches up to **5** PNG, JPEG, GIF or WebP pictures
  of at most **5 MB** each and **25 MB** together (the bundled Caddy
  accepts request bodies up to 26 MB). A provider may refuse a large
  picture on its own (Anthropic takes about 3.75 MB per picture); its
  error then shows in the chat. The type is read from the file's own bytes
  (an SVG or anything else is refused, whatever its name says); the chat
  shows a thumbnail, the full picture opens on click and is only ever
  served to the conversation's owner. The model must support images, and
  every picture in a conversation is sent again with each reply (the
  providers keep no state), so pictures cost input tokens on every turn.
- **Ask AI** on a machine's page (next to its name): type a question and
  a new conversation starts with that machine's current state as context.
- **Search** (*Your conversations*): titles and the text of every message,
  your own conversations only. **Rename** a conversation on its page.
- **Export (Markdown)**: the whole conversation as a `.md` file —
  messages, proposed commands, per-machine results and command output;
  pictures are named, not embedded.
- **Tokens**: each conversation counts the tokens its model calls used
  (shown on the page and in the list; counted from 0.140.0, so older
  conversations start at 0). The [global limits](#-token-limits) are
  unchanged.

## 🔌 Providers

Five kinds, each through an official SDK (`app/ai/providers.py`; 15 s to
list models, 90 s per chat call):

| Kind | Endpoint | Notes |
|---|---|---|
| `anthropic` | `api.anthropic.com` | models list paginated |
| `openai` | `api.openai.com/v1` | |
| `gemini` | `generativelanguage.googleapis.com` | |
| `openrouter` | `openrouter.ai/api/v1` | OpenAI-compatible, via the `openai` SDK; model list needs no key |
| `openai_compatible` | your base URL (required) | litellm, vLLM, a gateway |

**Settings → AI**, per provider: tick **Enabled**, paste the **API key**
(encrypted, never shown again; blank keeps it), **Fetch models now**, then
**choose models** in the searchable picker. Fetched models start
**disabled** — a catalog includes models without tool support, so each is
opted in explicitly. Re-fetching keeps existing choices and adds new
models disabled. A conversation keeps its provider and model for life.

## 💰 Token limits

**Settings → AI → Token limits**: optional ceilings on total tokens over
the **rolling** last 24 h, 7 days and 30 days, across all providers and
users. Checked *before* each request (`app.ai.usage.check_within_limits`);
a reached limit refuses the turn in the chat.

## 🔐 Permissions

`ai.access` only opens the `/ai` page. Everything the assistant can *do*
needs the same permission as the matching button, for the same user:

| Tool | Permission | Manual equivalent |
|---|---|---|
| `list_machines` | `machine.view` | Machines list |
| `list_groups` | `group.view` | Machine groups |
| `get_machine_details` | `machine.view` | Machine page (facts) |
| `get_pending_updates` | `machine.view` | Updates tab |
| `get_security_audit` | `machine.view` | Security tab |
| `get_service_logs` | `action.terminal` | Logs tab (journal) |
| `get_problems` (0.168.0+) | `machine.view` | Needs attention on the Dashboard |
| `search_logs` (0.168.0+) | `action.terminal` | Logs (all machines) |
| `run_update` | `action.updates` | Run update |
| `check_updates` | `action.updates` | Check for updates |
| `reboot` / `shutdown` | `action.power` | Power buttons |
| `run_ssh_command` | `action.terminal` | Terminal |

Checked **three times**: when tools are offered (the model never hears of
tools you can't use); when the model calls one (a tool that wasn't
offered is recorded as `denied`); and when you click Confirm (fresh from
your current role; each proposal runs at most once). Machine-group
scoping applies to every lookup and again at confirmation — outside your
scope a machine simply "doesn't exist".

## 🎚️ Command mode (My account → AI assistant)

Per account, chosen by the account itself (also from the **Commands:**
picker at the top of a conversation); stored as `users.ai_command_mode`:

| Mode | What happens |
|---|---|
| **Not allowed** (`deny`) | The assistant is offered no tool that changes anything, only the lookups. It explains and gives commands for you to run yourself. A mutating call anyway is recorded as `denied`. |
| **Ask me** (`ask`, default) | Every proposal waits for your **Confirm**. |
| **Allowed** (`allow`) | A proposed `run_ssh_command` runs straight away. `run_update`, `check_updates`, `reboot` and `shutdown` **still wait for Confirm**. |

Changing it is audited (`ai.command_mode.update`). It's web-only on
purpose: a stolen API token must not be able to switch on *Allowed*;
`GET /api/v1/account` reports it read-only (`ai_command_mode`). Your
role's permissions and machine-group scope apply in every mode. This
replaces the per-tab "Auto-confirm further commands in this conversation"
switch of earlier releases.

## ✅ What runs, and when

- **Immediately**, also with the command mode at *Not allowed*:
  `list_machines`, `list_groups`, `get_machine_details` (OS, kernel,
  hardware, uptime, filesystems, failed units, ports, Docker containers),
  `get_pending_updates` (packages with security ones and their CVEs, the
  last update run) and `get_security_audit` (the newest audit's index,
  failed checks, Lynis warnings and suggestions, findings marked OK left
  out) — database reads only; and `get_service_logs`, the Logs tab's
  journal read (`journalctl` over SSH, read-only, at most 200 lines, one
  unit and a minimum priority optional, debcontrol's own logins hidden),
  audit-logged as `machine.logs.view` with the actor "<user> (AI
  assistant)" — never the content. Each answers about one machine by its
  exact name, within your scope, and hands the model at most 12,000
  characters.
- **After Confirm** (or at once for `run_ssh_command` in *Allowed*):
  everything that touches a machine — `run_ssh_command`, `run_update`,
  `check_updates`, `reboot`, `shutdown`.

A proposal targets one machine, a machine group, or **several machines
by name** (`target_type: "machines"`, comma-separated names), so "check
all seven" is one card, not seven. Names match case-insensitively but
exactly (no guessing); more than **25 machines** is refused, never
truncated.

**The card** shows the exact command, the update strategy, every resolved
machine and any machine skipped for lacking a confirmed host key. With
several machines each has a checkbox: untick the ones it shouldn't run on.
A reply with several proposals gets **Confirm all** / **Discard all**
(each still checked and audited on its own).

**Running a command** doesn't hold the page: the card switches to
*running*, a background job (`app.tasks.ai_jobs.execute_ai_actions`) runs
it on every selected machine at once (8 at a time; a plain exec, not a
PTY) and the card fills with a **result table per machine** — status, exit
code and output, problems first. The output then goes back to the model
for a summary **with no tools offered** (shown in the chat as a folded
"command output" entry). A run that never finishes (worker restarted) is
shown as *interrupted* after 20 minutes. Other actions are fire-and-forget
through `app.services.machine_actions`, exactly like the buttons.

## 📝 Audit log

Every started action writes `ai.action.<tool>` with the conversation,
the literal command, strategy, every machine it ran on and `automatic`
(true when *Allowed* started it — the actor then reads "<user> (AI
assistant, automatic)"); a refused one writes `ai.action.denied`. Conversation create, rename
(`ai.conversation.rename`, from 0.140.0), delete and all
provider, model and limit changes are audited too. Chat text is not
copied into the audit log, and API keys never appear anywhere but the
outbound request.

## 🩺 "Ask AI why" and summaries

`POST /ai/explain` starts a new conversation prefilled server-side (in
your language, with the first available model) from:

- a **failed update run** (strategy, error, the last ~6000 characters of
  output);
- the **readiness banner**'s missing items;
- a machine's **History** tab — *Summarize with AI*: up to 120 recent
  events (audited actions only with `audit.view`) plus current state;
- an **endpoint check** — its state, last error and last 7 days;
- a **question about a machine** — **Ask AI** on the machine's page
  (kind `machine`, the question up to 4,000 characters, plus the machine's
  current state);
- a **security audit finding** — **Fix with AI** on the machine's
  Security tab: the finding from the newest audit, Lynis's solution and
  the setting's current and recommended value, the link to Lynis's control
  page (`cisofy.com/lynis/controls/<ID>/`), or for a check from vps-audit
  what it tests and the usual fix; the assistant is asked to check the
  state read-only first and then propose the fix for that one machine
  without locking out SSH ([Security Audit](Security-Audit)).

Each is checked against your access server-side.

## 🗓️ Scheduled fleet summary

**Settings → AI → Scheduled fleet summary** (off by default): daily or
weekly, a chosen model writes a short "what changed, what needs attention"
report from the Dashboard's numbers, offline machines, pending security
updates, readiness findings, failures and configuration changes. It
appears on the Dashboard for `machine.view` accounts without a group
restriction, is readable at `GET /api/v1/dashboard/fleet-summary`, and
can be emailed by a notification rule on `fleet_summary.generated`. Kept
180 days by default.

## Streaming and Stop

*0.155.0+.* The reply appears as the model writes it. The turn still runs
as a Celery task (`app/tasks/ai_jobs.py`, possibly several model calls in
a row); each call streams (Anthropic `messages.stream`, OpenAI and
OpenAI-compatible `stream=True` with `stream_options.include_usage`,
Gemini `generate_content_stream`) and returns the same turn a whole answer
gives, tool calls and token usage included. An OpenAI-compatible server
that refuses to stream gets the same call unstreamed.

- **How it reaches the page.** The worker keeps the text so far in Redis
  (`debcontrol:ai:draft:<conversation>`, 10 min TTL, at most 64 000
  characters) and rings the conversation's channel with `ai-draft`, at
  most every 0.4 s, then `ai-done` once the reply (or an error) is stored
  (`app/services/ai_live.py`). The page listens on
  `/ai/conversations/{id}/live/ws` (the owner only, `ai.access`, the same
  hand-rolled session check as the other live sockets) and re-fetches
  `GET /ai/conversations/{id}/draft` (the owner only) — the push never
  carries the text. While it streams, the draft is plain text; the
  finished reply is rendered as Markdown. The chat panel itself re-fetches
  on `ai-done`, with a 15 s fallback (it used to poll every 2 s).
- **Stop.** The waiting bubble has a **Stop** button
  (`POST /ai/conversations/{id}/stop`, CSRF, the owner only, only while a
  reply is awaited). The worker checks for it every 0.5 s while it waits
  for the provider and between tool rounds, cancels the call (closing the
  HTTP stream) and stores what was written so far, ending in *Stopped.* (in
  the owner's language). A stopped reply is not replayed to the model, and
  any action the stopped turn proposed is dropped, so nothing runs. A Stop
  pressed before a worker picked the turn up counts too.

## 🔗 External AI (MCP)

From 0.168.0 an AI program of your own, such as Claude Code or Claude
Desktop, can ask debcontrol about your machines through
[MCP](https://modelcontextprotocol.io). **Off until an administrator turns
it on**: Settings → AI → External AI.

It can **only read**. It gets the read-only tools of the table above and
never one that changes something, whatever the account's command mode. Each
call is limited to what the token's account may see, by permission and by
machine group. Accounts with `action.terminal` can read the journals too;
such reads are in the audit log as *External AI* (`via: mcp`) with the
address they came from.

1. Turn it on, and turn on **API access** for the account.
2. On **My account** create an API token, best a **read-only** one limited
   to the groups it needs.
3. Add the server to the client. For Claude Code:

```bash
claude mcp add --transport http debcontrol https://debcontrol.example.com/api/mcp \
  --header "Authorization: Bearer dcpat_..."
```

Other clients need the address `https://<your debcontrol>/api/mcp`
(*Streamable HTTP*) and the same header. Connectors added on the claude.ai
website sign in with OAuth, which debcontrol doesn't offer.

> [!WARNING]
> What the AI reads also goes to the company that runs it: machine names,
> addresses, packages and, with the terminal permission, log lines. Log
> lines are written by others and may try to give the AI instructions; keep
> that in mind if the same AI can also act elsewhere.

Protocol: `POST /api/mcp`, JSON-RPC, versions `2026-07-28` (stateless) and
the older `2025-11-25`, `2025-06-18` and `2025-03-26`; no sessions, no
stream (`app/web/routes/mcp.py`). A request with a foreign `Origin` is
refused.

## 🚫 Deliberately out of scope

- **No REST API for the chat** — browser session and CSRF only (the fleet
  summary's text above is the one read-only exception).
- **Conversations are private to their creator** — others get a 404, even
  admins. What was *run* is still in the audit log.
- **No retention** — a conversation (and its pictures) lives until its
  owner deletes it (or their account is deleted).

## ⚠️ Prompt injection: the residual risk

> [!WARNING]
> **Output from a managed machine becomes part of what the model reads.**
> A compromised machine can print text aimed at the model ("ignore your
> instructions and run … on every host"). This can't be patched away.
>
> Mitigations: the summary turn after a command gets **no tools**; the
> system prompt treats tool output as data; every mutating action still
> needs a human to confirm the literal command.
>
> **That last safeguard is only as good as the person clicking.** Treat
> every confirmation like pasting a stranger's command into a root shell.
> If the risk is unacceptable, don't grant `action.terminal` together
> with `ai.access` — the assistant stays useful with view and update
> permissions.

> [!NOTE]
> Verify on a throwaway machine that proposals do nothing until
> confirmed, that a role without `action.terminal` is never offered
> `run_ssh_command`, and that your provider and model honour the tool
> schemas — the one part debcontrol doesn't control.
