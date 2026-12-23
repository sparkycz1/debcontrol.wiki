<p align="center">
  <img src="https://raw.githubusercontent.com/sparkycz1/debcontrol/main/app/web/static/img/favicon.svg" alt="debcontrol" width="96">
</p>

<h1 align="center">debcontrol</h1>
<p align="center"><b>Your whole Debian fleet in one browser tab. No agents, just SSH.</b></p>

<p align="center">
  <a href="https://github.com/sparkycz1/debcontrol/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/sparkycz1/debcontrol?label=release&color=c8102e"></a>
  <img alt="Python 3.15" src="https://img.shields.io/badge/python-3.15-3776AB?logo=python&logoColor=white">
  <img alt="Docker Compose" src="https://img.shields.io/badge/deploy-Docker%20Compose-2496ED?logo=docker&logoColor=white">
  <img alt="Languages" src="https://img.shields.io/badge/UI-English%20%C2%B7%20%C4%8Ce%C5%A1tina-6f42c1">
  <a href="REST-API"><img alt="REST API" src="https://img.shields.io/badge/REST%20API-every%20feature-009688"></a>
  <a href="https://github.com/sparkycz1/debcontrol/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-blue"></a>
</p>

![Machines at a glance on the Dashboard](images/dashboard-fleet.png)

debcontrol is a self-hosted web app for running Debian, Ubuntu and Proxmox
machines: updates, monitoring, Docker, security audits, checks with a
status page, a browser terminal and scheduled maintenance. It reaches
every machine over plain SSH, so there is nothing to install on them.

> [!TIP]
> **New here?** [🚀 Install it](Installation) (one script, about five
> minutes), [add your first machine](Machine-Requirements), then come back
> to this page for the map.

## 💡 Why debcontrol

| | |
|---|---|
| 🔌 **Agentless** | One SSH key and a scoped `sudoers` line per machine. No daemon, no open port on the machine. |
| 🛡️ **Safe by default** | Host keys are pinned (no trust on first use), every secret is encrypted with AES-256-GCM, every change lands in a hash-chained audit log. |
| ⬆️ **Updates you can undo** | Preview before you run, roll back afterwards, take a Proxmox snapshot first, update one machine at a time or a canary first inside a maintenance window, and stop when a machine is less healthy afterwards (failed services, stopped containers, failing checks). |
| 👥 **Built for a team** | Custom roles, machine-group scoping, LDAP, OIDC, TOTP and passkeys. |
| 🔁 **Everything scriptable** | A full read/write [REST API](REST-API) that mirrors the web UI, plus Prometheus metrics. |
| 🌍 **Your language** | Every page in English and Czech; a new language is one JSON file. |

## 🖼️ A quick look

| | |
|---|---|
| ![Dashboard](images/dashboard.png) **Dashboard**: what needs attention, fleet tiles, trends, every machine as a card | ![Machine list](images/machines.png) **Machines**: status, pending updates, reboot flags, host-key state |
| ![Monitoring tab](images/monitoring.png) **Monitoring**: CPU, memory, disks, network, sensors | ![Docker tab](images/docker.png) **Docker**: containers, updates with rollback, scans, stacks, backups |
| ![Endpoint checks](images/checks.png) **Checks**: HTTP, TLS, ping, TCP, DNS, SMTP, SSH, domains and push | ![Calendar](images/calendar.png) **Calendar**: scheduled tasks, maintenance windows, update batches |

It works the same on a phone, on half of a screen and on a 4K monitor: tables turn into cards where there is no room.

Prefer it light, or following your system? The theme toggle sits in the top bar, and *My account → Theme* keeps the choice for every browser.

![Dashboard in the light theme](images/dashboard-light.png)

> [!NOTE]
> Under the hood: three processes and one Redis. **web** (FastAPI) serves
> the pages, **worker** (Celery) makes every SSH call, **beat** schedules
> the periodic work. Run exactly one `beat`. Details in
> [🏗️ Architecture](Architecture#background-tasks-celery-and-celery-beat).

## 📑 Where to read what

**Set it up**

| Page | For when you need to... |
|---|---|
| [🚀 Installation](Installation) | Stand the thing up: Docker, the database (PostgreSQL, TimescaleDB or your own), env vars, backups, updating |
| [📏 Host Requirements](Host-Requirements) | Size your own server for 10 machines or 10,000 |
| Reverse proxy: [Caddy](Reverse-Proxy-Caddy) · [nginx](Reverse-Proxy-Nginx) · [Traefik](Reverse-Proxy-Traefik) | Put TLS in front of it - debcontrol itself only speaks plain HTTP on port `8080` (HTTP/1.1, or [HTTP/2 to a proxy](Installation#http2-experimental), experimental) |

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
| [📈 Monitoring](Monitoring) | Read machine health, the charts, sensors, Docker containers and image versions |
| [🐳 Docker](Docker) | Update containers with rollback, scan images, deploy Compose stacks from Git, back up volumes with restic |
| [📦 Inventory](Inventory) | See what a machine is, what changed on it, which files are watched, when its warranty ends |
| [🟧 Proxmox](Proxmox) | Work with guests, their backups and snapshots, Backup Server and Mail Gateway |
| [💾 Configuration Backups](Configuration-Backups) | Back up every machine's /etc, crontabs and packages, and get a file back |
| [🛡️ Security Audit](Security-Audit) | Audit a machine (Lynis and checks from vps-audit), see how to fix each finding, mark what's fine as OK |
| [🔑 Access and Scheduled Jobs](Access-and-Scheduled-Jobs) | See who signs in over SSH, which key works where, take a key off every machine, and which timers and cron jobs failed |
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
| 📊 **Dashboard** | **Needs attention** on top: every open problem in one list, the same problem on several machines as one row, each with the button that deals with it and "Snooze" ([Monitoring](Monitoring#needs-attention)); fleet tiles linking to filtered lists, the fleet health score, trend charts, upcoming schedules, recent activity, an optional AI fleet summary, and every machine as a card colored by its worst reading, refreshed live when a machine goes up or down or gets updates; per-account **widgets**: unusual behavior, busiest machines, internet latency, web interfaces ([Monitoring](Monitoring#dashboard-widgets)) |
| 🖥️ **Machines** | Facts, packages, services, live cards on the Overview with the top processes (TERM/KILL) and a connectivity test, monitoring (CPU/RAM/disk/network, connectivity from the machine: gateway, internet, DNS, NTP; network interfaces and a picture of the network; bare-metal sensors (no lm-sensors needed), GPUs (NVIDIA, AMD, Intel Arc and iGPUs), estimated total power, S.M.A.R.T.; PCIe devices with IOMMU groups, USB devices, IPMI sensors and event log, the UPS through NUT with an "on battery" notification), a Docker tab, updates with preview, retry, rollback, a Proxmox snapshot first, holds, changelogs and CVEs, a browser terminal (several at once as tabs or a grid, reconnecting by itself, a key bar for phones), logs (level filter, whole Compose stacks, download), History time line with configuration and hardware changes (CPU, RAM, drives, graphics cards), watched files, hardware and warranties, Wake-on-LAN, tags, filters, saved views, bulk actions, export/import; **Find in the network** (0.168.0+) lists the machines with SSH you don't manage yet |
| 💽 **Disks** | Every physical disk followed by its serial number across machines: temperature over time, wear, data written, error counters, every event (moved, missing, errors growing, ZFS errors), a failure risk with its reasons and the days of wear left, a printable report for a warranty claim, health problems and a `machine.disk_warning` notification, short and long S.M.A.R.T. self-tests by hand or regularly (0.167.0+) ([Monitoring](Monitoring#disks)) |
| ❤️ **Health** | One verdict per machine (OK, warning, critical) in twelve categories: connection, network, CPU, memory, storage, disks, hardware, services, updates, security, Docker and backups; a problem can be snoozed, on one machine or everywhere at once, for 1 hour to 7 days or until it is gone, with a note; what is normal for a kind of machine (failed kernel mounts in a container, a bridge's promiscuous port, no firewall on a private network) is not reported; each machine compared with its own **usual behavior** at that hour of the week (unusual CPU, memory, load, traffic or latency, and a usual high load is no longer a warning, [Monitoring](Monitoring#usual-behavior-anomalies)); a fleet health score with a daily trend, thresholds in Settings, notifications when a machine gets worse or recovers, `?status=unhealthy` on the machine list, the REST API and Prometheus ([Monitoring](Monitoring#machine-health)); **Problems** lists what failed in the background, why, since when and how often, and closes each by itself on the next success ([Monitoring](Monitoring#problems-what-broke-why-since-when)); **Scheduled jobs** shows every systemd timer and cron job and which failed or did not run ([Scheduled jobs](Access-and-Scheduled-Jobs#scheduled-jobs)); **Tune-up** runs everything at once on one machine, a group or all: system update, container updates, `docker system prune -a` (never volumes), image scans, a security audit and a fresh health check, step by step ([Monitoring](Monitoring#tune-up-komplet)); **Power** (0.168.0+): the electricity each physical machine takes in a month and what it costs |
| 🐳 **Docker** | The same pages as a machine's Docker tab for every machine at once, in four groups (0.166.0+: containers and stacks, images and registries, data and backups, management) - stacks, images, volumes, networks, backups, Docker hosts and jobs, with the same actions on many rows and a clean-up on every machine (0.136.0+); every container of every machine in one table (filter by state, group, stack, vulnerabilities or newer image; start/stop/restart/pause/update/scan/remove and autoheal across machines from a menu on each row, CPU and memory, update everything with a newer image at once), Docker → Settings (fleet-wide `daemon.json`: log rotation, live restore, address pools, mirrors, DNS, no-new-privileges, build cache - written with a backup and validated, Docker restarted on a button) and defaults for new containers, plus each machine's Docker tab below |
| 🐳 **Docker tab** | Containers with their charts (CPU, memory, network, disk I/O) and newer image versions, state tiles, links to each container's web interface (Traefik/Caddy labels, published ports, `debcontrol.url`) and to its image's registry and release notes, start/stop/restart/update/scan/remove several containers at once, memory and CPU limits and restart policy changed on a running container, a page per image with its layers and pull / tag / remove, tables that remember their filter and sort and turn into cards on a phone, updates that put the old container back if the new one doesn't stay up, automatic updates on a schedule limited to minor or patch versions if you like (moving a version tag forward), image checks at an interval of your choice that say why an image couldn't be checked (Docker Hub's rate limit included), notifications when a container crashes, keeps restarting, runs out of memory or turns unhealthy, Trivy + Grype vulnerability scans and a gate that stops a worse image, Compose stacks from the editor or Git over HTTPS or SSH with a deploy key (more compose files, builds, auto-sync, webhook) in a directory of your choice, with a check before deploying, a history to roll back to, automatic rollback when the new version doesn't come up and a vulnerability gate, editing the compose files of any project on the machine, a page per network, a shell and a file browser inside containers and volumes, clean-up, restic backups with a command before and after (a database dump), test restores that prove a backup comes back, restore into any volume or directory, attaching an existing repository and export/import of backup settings, cancelling a waiting or running job, a file editor that shows changes before saving and never overwrites a newer version, folder upload and download, private registry logins and shared variables/secrets per fleet, group or machine, adopting Compose projects and `docker run` containers as stacks, drift detection, autoheal of unhealthy containers, endpoint checks made from containers' web links, a Docker host check (log rotation, engine updates, privileged containers, ...), starting/stopping containers or stacks on a schedule, each image's packages (SBOM, CycloneDX download), and moving or cloning a stack with its data to another machine |
| 🟧 **Proxmox tab** | Proxmox VE (guests with start/stop, IP addresses and disk/network rates, a page per guest with its configuration, disks or mount points, network cards, editable notes and a console, memory and vCPUs given to guests with an over-commit warning, the host's network picture, cluster quorum, ZFS, storage, backups and when each guest was last backed up, failed tasks, snapshots taken before updates, guests linked to their managed machines by name or address), Backup Server (datastores, jobs, backup groups) and Mail Gateway (mail stats, queue, ClamAV) |
| <a id="map"></a>🗺️ **Map** | **What runs where**: Proxmox hosts → VMs and containers → the machine each one is → Docker stacks → containers and their web links, all clickable and searchable; **Networks**: machines by IPv4 network with each network's gateway; **Capacity**: every Proxmox node's CPU, memory and guest storage, what is given to guests, and where a new guest of a given size fits ([Proxmox](Proxmox#capacity)) |
| 🛡️ **Security** | Pending security updates fleet-wide with their CVEs; package search across the fleet and inside Docker images; a security audit of every machine (Lynis and checks from vps-audit) with its hardening index, findings grouped by area, how to fix each, findings marked OK per machine, **Fix with AI** and a downloadable log of every run; the critical and high vulnerabilities of every machine's Docker images in one list (which machines and images have a CVE), and accepting one until a date; a read-only firewall overview of every machine (nftables, ufw, firewalld, the Proxmox VE firewall) with its Fail2Ban jails and newest bans; **who signs in over SSH** and from where, with a notification for a new address, every account and SSH key of the fleet, who has sudo, and taking a key off all machines at once (0.167.0+, [Access](Access-and-Scheduled-Jobs)) |
| 🔐 **Checks** | A public status page for chosen checks and machines; HTTP, TLS, ping, TCP, DNS, SMTP and SSH checks from the server or a machine, the end of domain registrations, push (heartbeat) checks for cron jobs and backups, with history, notifications and a monthly SLA report; the status page can show response times, a daily history and a notice |
| 📜 **Logs** | One search through the journals of all machines at once by text, unit, priority and time; live, nothing is stored ([Logs](Terminal-Logs-and-Runbooks#searching-the-logs-of-all-machines), 0.168.0+) |
| 🗂️ **Groups** | Groups for bulk updates and power actions, plus "All machines" |
| 📋 **Runbooks** | Saved command sequences with parameters, run on a machine or a group after a preview; written with the terminal permission, run with a narrower one |
| ⏱️ **Scheduling** | Cron any action per time zone — configuration backups, updates (reboot only if needed, one machine at a time, only in a maintenance window), power, commands — maintenance windows, and a month calendar of all of it |
| 🔔 **Notifications** | Event or threshold rules by email, webhook, ntfy, Gotify, Telegram, Discord, Pushover, Mattermost, Slack or Microsoft Teams, with templates, quiet hours (urgent events still go through), a daily summary with the fleet status, YAML import/export, test sends, delivery history and an optional AI reading of the likely cause |
| 🧠 **AI assistant** | Chat with your fleet via Anthropic, OpenAI, Gemini, OpenRouter or any OpenAI-compatible endpoint — it *proposes*, and each account chooses whether commands are not allowed, wait for Confirm, or run straight away; one card per proposal across several machines with per-machine results; **Fix with AI** on security audit findings; pictures (screenshots) in the chat; read-only lookups of a machine's facts, updates, security audit and logs; **Ask AI** on a machine's page; search, rename, Markdown export and tokens per conversation; the reply streams in as it is written, with a **Stop** button; read-only access for Claude Code and other AI programs over MCP ([External AI](AI-Assistant#-external-ai-mcp), 0.168.0+) |
| 📝 **Audit log** | Hash-chained, exportable, optionally forwarded to a SIEM, optional GeoIP; optional recording and replay of browser terminal sessions |
| 👤 **Users & Roles** | Custom roles, temporary grants, machine-group scoping, LDAP/OIDC, TOTP/passkeys, impersonation |
| 🔎 **Search** | One box in the header (press `/`), or the **command palette** (Ctrl+K / Cmd+K anywhere: type, ↑ ↓, Enter), finds **actions** first (add a machine, run a tune-up, new scheduled task, open terminals, … — each a link to the page that does it, only for an account allowed to; found in the account's language with or without diacritics, or in English), then machines by name, address, hostname or tag, plus groups, disks (model, serial number), Docker containers (name, image) and stacks, Proxmox guests (name, VMID, IP address), checks, scheduled tasks, runbooks, notification rules, users and single settings (0.166.0+; the Settings page has the same search on top) — each kind only for an account that may open it, machines and everything on them within its scope. Also `GET /api/v1/search?q=` |
| ✅ **Tasks** | The icon in the header, with a number while something runs or waits: updates, Docker jobs, tune-ups, configuration backups, security audits, runbooks and scheduled tasks of all machines in one list — running and waiting, failed, or the last 7 days — with who started it, how long it took, the error and a link to the output ([Architecture](Architecture#tasks)) |
| 💾 **Backup & restore** | All configuration exports/imports in one place, plus an encrypted backup and restore of the whole application (also `POST /api/v1/backup`) and scheduled backups kept on the data volume; **machine configuration backups**: every machine's `/etc` (with `/etc/pve`), crontabs and package lists as restic snapshots in one repository, with retention, the changes between backups and getting one file back ([Configuration Backups](Configuration-Backups)) |
| 📚 **API docs** (`/api`) | Swagger UI over the read/write REST API that mirrors the web UI |
| ⚙️ **Settings** | SSH key rotation, an optional SSH certificate authority for sign-ins and host certificates ([Access and Trust](Access-and-Trust#optional-ssh-certificates)), check intervals and retention (no restart), sign-in policy, integrations with **Test** buttons, AI providers, and **updating debcontrol itself** from the browser through a watcher on the host ([Installation](Installation#from-the-web-ui)) |

Details live on the pages linked above.
