<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/debcontrol/main/app/web/static/img/favicon.svg" alt="debcontrol" width="96">
</p>

<h1 align="center">🐧 debcontrol</h1>
<p align="center"><em>A fleet of Debian boxes, herded from one browser tab — no agents, just SSH.</em></p>

---

Every page needs a login (local, LDAP, or OIDC — plus TOTP/passkey 2FA),
gated by RBAC roles you define. Theme toggle lives in the header, dark by
default, because that's how sysadmins like it. Full design decisions live
in [🏗️ Architecture](Architecture); this page is the map, not the
territory.

```mermaid
flowchart LR
    App(("🐧 debcontrol"))
    App --> Dash["📊 Dashboard"]
    App --> M["🖥️ Machines"]
    App --> G["🗂️ Groups"]
    App --> Sched["⏱️ Scheduling"]
    App --> AI["🧠 AI assistant"]
    App --> Audit["📝 Audit log"]
    App --> Set["⚙️ Settings"]
    M --> M1["Overview · Monitoring · Docker · Updates<br/>Terminal · Logs · Settings"]

    classDef hub fill:#1b2430,stroke:#c8102e,stroke-width:2px,color:#fff
    classDef leaf fill:#c8102e,stroke:#1b2430,stroke-width:1px,color:#fff
    classDef sub fill:#f4f4f4,stroke:#1b2430,color:#1b2430
    class App hub
    class Dash,M,G,Sched,AI,Audit,Set leaf
    class M1 sub
```

> [!NOTE]
> Three processes, one Redis: **web** (FastAPI), **worker** (Celery — every
> SSH call), **beat** (the one and only scheduler — never scale this past
> 1 replica, or your daily purge job will fire once per clone like some
> kind of cron-job hydra). See [Background tasks](Architecture#background-tasks-celery-and-celery-beat).

## 📑 Where to read what

**Set it up**

| Page | For when you need to... |
|---|---|
| [🚀 Installation](Installation) | Stand the thing up: Docker, env vars, backups, updating |
| [📏 Host Requirements](Host-Requirements) | Size your own server for 10 machines or 10,000 |
| Reverse proxy: [Caddy](Reverse-Proxy-Caddy) · [nginx](Reverse-Proxy-Nginx) · [Traefik](Reverse-Proxy-Traefik) | Put TLS in front of it - debcontrol itself only speaks plain HTTP on port `8080` |

**Add machines**

| Page | For when you need to... |
|---|---|
| [🧰 Machine Requirements](Machine-Requirements) | Know what a target box needs before adding it |
| [🤖 Ansible Onboarding](Ansible-Onboarding) | Prepare and self-register machines without clicking through the UI |
| [🔑 SSH Host Key Verification](SSH-Host-Key-Verification) | Understand why there is no "trust on first use" |
| [🔑 Access and Trust](Access-and-Trust) | See what debcontrol keeps about a machine and how it is protected |

**Run the fleet**

| Page | For when you need to... |
|---|---|
| [🖥️ Machine Management](Machine-Management) | Find your way: the machine list, filters, bulk actions, comparing two machines |
| [⬆️ Updates](Updates) | Update one machine or many, preview, retry, roll back, snapshot first |
| [📈 Monitoring](Monitoring) | Read the charts, sensors, Docker containers and image versions |
| [🐳 Docker](Docker) | Update containers with rollback, scan images, deploy Compose stacks from Git, back up volumes with restic |
| [📦 Inventory](Inventory) | See what a machine is, what changed on it, which files are watched, when its warranty ends |
| [🟧 Proxmox](Proxmox) | Work with guests, their backups and snapshots, Backup Server and Mail Gateway |
| [🛡️ Security Audit](Security-Audit) | Audit a machine (Lynis and checks from vps-audit), see how to fix each finding, mark what's fine as OK |
| [🔐 Checks and Status Page](Checks-and-Status-Page) | Watch services from outside and publish a status page |
| [🖥️ Terminal, Logs and Runbooks](Terminal-Logs-and-Runbooks) | Open a shell, read logs, run a saved procedure |
| [⏱️ Scheduling and Power](Scheduling-and-Power) | Run things on a schedule, plan maintenance, shut down and wake machines |

**Know what happened**

| Page | For when you need to... |
|---|---|
| [🔔 Notifications](Notifications) | Be told: rules, channels, templates and every placeholder |
| [📝 Audit Log](Audit-Log) | Find out who did what; replay a terminal session |
| [🧠 AI Assistant](AI-Assistant) | Wire up the assistant and understand its guardrails |

**Administer and extend**

| Page | For when you need to... |
|---|---|
| [🔐 Authentication & RBAC](Authentication-RBAC) | Set up logins, roles, 2FA, scoping and API tokens |
| [🔌 REST API](REST-API) | Script debcontrol: conventions, examples, every endpoint |
| [🏗️ Architecture](Architecture) | Understand *why* it is built this way, and its security model |
| [🛠️ Development](Development) | Run it locally, add a feature, ship a migration |

## ✨ What's in the box

| Page | Highlights |
|---|---|
| 📊 **Dashboard** | Fleet tiles linking to filtered lists, trend charts, upcoming schedules, recent activity, an optional AI fleet summary, and every machine as a card colored by its worst reading |
| 🖥️ **Machines** | Facts, packages, services, monitoring (CPU/RAM/disk/network, bare-metal sensors, GPUs, S.M.A.R.T.), a Docker tab, updates with preview, retry, rollback, a Proxmox snapshot first, holds, changelogs and CVEs, a browser terminal, logs, History time line, watched files, hardware and warranties, Wake-on-LAN, tags, filters, saved views, bulk actions, export/import |
| 🐳 **Docker tab** | Containers with their charts and newer image versions, updates that put the old container back if the new one doesn't stay up, automatic updates on a schedule, Trivy + Grype vulnerability scans and a gate that stops a worse image, Compose stacks from the editor or Git (auto-sync, webhook) in a directory of your choice, editing the compose files of any project on the machine, a page per network, a shell and a file browser inside containers and volumes, clean-up, restic backups with restore into any volume or directory, attaching an existing repository and export/import of backup settings |
| 🟧 **Proxmox tab** | Proxmox VE (guests with start/stop, cluster quorum, ZFS, storage, backups and when each guest was last backed up, failed tasks, snapshots taken before updates, guests linked to their managed machines), Backup Server (datastores, jobs, backup groups) and Mail Gateway (mail stats, queue, ClamAV) |
| 🛡️ **Security** | Pending security updates fleet-wide with their CVEs; package search across the fleet; a security audit of every machine (Lynis and checks from vps-audit) with its hardening index, findings grouped by area, how to fix each, and findings marked OK per machine |
| 🔐 **Checks** | A public status page for chosen checks and machines; HTTP, TLS, ping, TCP, DNS, SMTP and SSH checks from the server or a machine, push (heartbeat) checks for cron jobs and backups, with history, notifications and a monthly SLA report; the status page can show response times, a daily history and a notice |
| 🗂️ **Groups** | Groups for bulk updates and power actions, plus "All machines" |
| 📋 **Runbooks** | Saved command sequences with parameters, run on a machine or a group after a preview; written with the terminal permission, run with a narrower one |
| ⏱️ **Scheduling** | Cron any action per time zone — updates (reboot only if needed, one machine at a time, only in a maintenance window), power, commands — maintenance windows, and a month calendar of all of it |
| 🔔 **Notifications** | Event or threshold rules by email, webhook, ntfy, Gotify, Telegram, Discord, Pushover, Mattermost, Slack or Microsoft Teams, with templates, YAML import/export, test sends, delivery history and an optional AI reading of the likely cause |
| 🧠 **AI assistant** | Chat with your fleet via Anthropic, OpenAI, Gemini, OpenRouter or any OpenAI-compatible endpoint — it only *proposes*; you confirm every command |
| 📝 **Audit log** | Hash-chained, exportable, optionally forwarded to a SIEM, optional GeoIP; optional recording and replay of browser terminal sessions |
| 👤 **Users & Roles** | Custom roles, temporary grants, machine-group scoping, LDAP/OIDC, TOTP/passkeys, impersonation |
| 🔎 **Search** | One box in the header (press `/`) finds machines by name, address, hostname or tag, plus groups, checks, scheduled tasks, notification rules and users by name — each kind only for an account that may open it, machines and groups within its scope. Also `GET /api/v1/search?q=` |
| 💾 **Backup & restore** | All configuration exports/imports in one place, plus an encrypted backup and restore of the whole application (also `POST /api/v1/backup`) and scheduled backups kept on the data volume |
| 📚 **API docs** (`/api`) | Swagger UI over the read/write REST API that mirrors the web UI |
| ⚙️ **Settings** | SSH key rotation, check intervals and retention (no restart), sign-in policy, integrations with **Test** buttons, AI providers, and **updating debcontrol itself** from the browser through a watcher on the host ([Installation](Installation#from-the-web-ui)) |

Details live on the pages linked above.
