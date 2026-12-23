# 🐳 Docker

*A machine's Docker tab: containers with their charts, updates that put the old container back when the new one fails, image vulnerability scans with Trivy and Grype, Compose stacks written in debcontrol or pulled from Git, a shell and a file browser inside containers and volumes, clean-up, and restic backups with restore.*

## In practice

- A machine on which debcontrol found the `docker` CLI gets a **Docker**
  tab (`/machines/{id}/docker`), even when the account can't reach the
  daemon yet - the tab then says how to grant it. Its sub-pages are
  **Containers**, **Stacks**, **Images**, **Volumes**, **Networks**,
  **Backups**, **Host** and **Jobs**.
- **Update a container** from its page, or tick several and *Update
  selected* / *Update all with a newer image*. The new image is pulled,
  optionally scanned, and the container recreated with the same settings;
  if it doesn't stay up, the old one is put back.
- **Automatic updates** are a per-container switch plus a scheduled task
  *Update Docker containers* (see [Scheduling](#scheduled-tasks)).
- **Scan images** with Trivy and Grype on the Images page; a
  **vulnerability gate** can stop an update whose new image is worse.
- **Stacks**: write a `compose.yaml` (and `.env`) in debcontrol, or point
  at a Git repository and let it deploy on every push.
- **Backups**: back up volumes and host paths with restic to a local path
  or S3/B2/Azure/GCS/Swift/REST, check the repository, prune to a
  retention, restore a snapshot.
- Everything long runs as a **job** on the machine and keeps going if
  debcontrol restarts; the Jobs page shows its live output.
- **Docker** in the header (`/docker`) has **the same tabs as a machine's
  Docker tab, for every machine at once** - Containers, Stacks, Images,
  Volumes, Networks, Backups, Hosts and Jobs - with filters and the same
  actions ([below](#every-container-of-the-fleet),
  [the other tabs](#the-other-fleet-tabs-stacks-images-volumes-networks-backups-hosts-jobs),
  0.136.0+). What only makes sense for one machine (a container's charts,
  shell and files, its host check details) stays on that machine's tab.
- **Private registries** (Docker → Registries, 0.131.0+): log the whole
  fleet, a machine group or one machine in to GHCR, GitLab, Harbor or
  your own registry ([below](#private-registries)).
- **Shared variables and secrets** (Docker → Variables, 0.131.0+): define
  `TZ` or `SMTP_PASSWORD` once and let stacks pick them
  ([below](#shared-variables-and-secrets)).
- **Take over what already runs** (0.131.0+): adopt a Compose project
  started by hand, or turn a `docker run` container into a stack
  ([below](#taking-over-what-already-runs)); **drift** tells when a
  managed stack was changed on the machine ([below](#drift)).
- **Autoheal** (0.132.0+): restart a container whose health check says
  *unhealthy*, at most a few times an hour ([below](#autoheal)).
- **Endpoint checks from labels** (0.132.0+): every web link of a running
  container can get an HTTP check of its own
  ([below](#endpoint-checks-for-container-web-links)).
- **Docker → Host** (0.132.0+): how the Docker Engine is set up and what
  in it commonly causes trouble - logs without rotation, an engine
  update, privileged containers ([below](#the-docker-host-check)).
- **Start, stop or restart on a schedule** (0.132.0+): named containers
  or stacks, for example a test environment only during working hours
  ([below](#scheduled-tasks)).
- **Packages inside images (SBOM)** (0.133.0+): every scan keeps the
  image's package list - download it as CycloneDX, or find which images
  on which machines carry a package
  ([below](#packages-inside-an-image-sbom)).
- **Move or clone a stack to another machine** (0.133.0+), with its
  volumes and files, streamed through debcontrol
  ([below](#moving-or-cloning-a-stack-to-another-machine)).
- **Docker → Settings** (0.134.0+): the `daemon.json` keys that should be
  the same everywhere - log rotation, live restore, address pools,
  mirrors, DNS, no-new-privileges, build cache - written to the machines
  with a backup and checked by `dockerd`, Docker restarted only on a
  button; plus defaults for new containers and stacks
  ([below](#docker-settings-daemonjson-and-defaults)).
- **Every row has an actions menu** (⋯, 0.134.0+): start, stop, restart,
  pause, resume, update, remove, logs, shell - in the fleet table and on
  a machine's Containers page.

![A machine's Docker tab: containers, their images, vulnerabilities and status](images/docker.png)

## Every container of the fleet

**Docker → Containers** (`/docker/containers`, `machine.view`) is one
table of every container on every machine the account can see, read from
each machine's last monitoring sample - nothing is asked over SSH, so it
opens at once even for a large fleet. The header shows the **Docker**
entry once some machine has reported Docker. Its second tab links to
[Security → Container vulnerabilities](#across-the-fleet-and-accepting-a-vulnerability).

- **Columns**: machine (and its group), container (with its stack and
  auto-update badge), ports / links, image (with *newer image* when one
  exists), vulnerability counts of the stored scan, status, CPU · memory
  (0.134.0+, from the same sample; hidden on half a screen). Every column
  but ports and CPU · memory sorts with a click on its heading.
- **Grouped by stack** (0.138.0+): in the default order (by machine) the
  rows come machine by machine and stack by stack under a heading row -
  the machine, *stack name* with the stack's state ([how it is
  read](#a-stacks-state)) and which services are down - each container
  named by its service (`web`, not `debcontrol-web-1`; the full name is
  in its tooltip), containers of no stack last. Sorted by any other
  column the list is flat again, with each container's full name and
  stack.
- **Status** is one short word in the UI language - *running* (✓ when
  its health check passes), *starting*, *unhealthy*, *restarting*,
  *paused*, *stopped*, *exited (code)* in red for an exit code other than
  0, *finished* for a one-shot job that is done - with Docker's own text
  (*Up 38 hours*, *Exited (0) 2 weeks ago*) under it. A finished one-shot
  row is dimmed; an image known only by its ID shows Docker's short ID;
  an image that was never scanned shows *-* instead of *not scanned*.
- **The ⋯ menu** at the end of each row (0.134.0+) offers what fits the
  container's state - *Start* for a stopped one, *Restart* / *Pause* /
  *Stop* for a running one, *Resume* / *Stop* for a paused one, *Update*
  when a newer image exists, *Remove* for a stopped one - and links to
  its page, logs and shell. Each item runs the same code and permission
  check as the bulk buttons below, for that one container.
- **Filters** (a plain GET form, so a filtered view can be bookmarked):
  text (machine, container, image, stack, ports, group), machine group,
  *critical* or *critical or high* vulnerabilities, *newer image
  available*, and the state tiles (*Running*, *Unhealthy*, ...). A click
  on a stack name shows only that stack's containers. The tiles count the
  rows matching the other filters.
- **100 rows per page.** For very large fleets the list stops at 20,000
  containers and says so.
- **Several containers at once**: tick rows on any machines and *Start* /
  *Restart* / *Stop*, under *More* *Pause* / *Resume* / *Autoheal on* /
  *Autoheal off* (`action.power`), *Update selected*, *Scan images* or
  *Remove* (stopped ones only; `action.updates`) - the same buttons as on
  a machine's page ([below](#several-containers-at-once)). The action
  runs machine by machine through exactly the code of each machine's own
  bulk buttons (same checks, debcontrol's own containers left out, one
  audit entry per container). A machine whose host key isn't confirmed
  has no checkboxes.
- **Update all with a newer image (N)** (0.134.0+, `action.updates`) in
  the page header queues an update job for every container on every
  visible machine whose image has a newer version (from the last image
  check), machine by machine - as if each machine's own *Update all*
  button was pressed.
- **Live** (0.135.0+): when a Docker job finishes on any machine (an
  update, a stack deploy, a pull, ...) the table reloads by itself, keeping
  ticked rows; it waits while a row menu is open. **Docker → Settings**'
  machines table does the same. See
  [Monitoring](Monitoring#live-updates-a-websocket-doorbell).
- Only machines whose Docker was readable at the last sample are listed.

## The other fleet tabs (stacks, images, volumes, networks, backups, hosts, jobs)

The pages are in four groups (0.166.0+), the open group's pages in a second
row; every address stayed the same:

| Group | Pages |
|---|---|
| Containers and stacks | Containers, Stacks, Networks |
| Images and registries | Images, Container vulnerabilities, Registries |
| Data and backups | Volumes, Backups |
| Management | Docker hosts, Jobs, Variables, Settings |

A machine's own Docker tab keeps one row, in the same order with a gap
between the groups. Since 0.136.0 Docker in the header mirrors a machine's Docker tab: next
to **Containers** come **Stacks**, **Images**, **Volumes**, **Networks**,
**Backups**, **Hosts** and **Jobs** (`/docker/<tab>`, `machine.view`),
plus the fleet-only Registries, Variables, Container vulnerabilities and
Settings
([`docker_fleet_pages.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/docker_fleet_pages.py),
[`docker_fleet_lists.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_fleet_lists.py)).
Each is one table of every machine the account can see, with a text
filter, a machine-group filter and a *Show* filter, 100 rows per page.

| Tab | Rows | *Show* | Actions (row ⋯ menu and ticked rows) |
|---|---|---|---|
| **Stacks** | every Compose project - deployed by debcontrol or started by hand - with its state ([how it is read](#a-stacks-state)), which services are down, its services as state chips (0.138.0+), drift and a failed last deploy | running (incl. partly), stopped (incl. finished), deployed by debcontrol | *Start*, *Restart*, *Stop*, *Down* (`action.power`); *Pull & recreate*, *Up* (`action.updates`) |
| **Images** | every image with size, age, in use / unused and *newer version available* | unused, untagged, newer version | *Pull*, *Scan*, *Remove* (`action.updates`) |
| **Volumes** | every volume with its driver, stack, the containers using it and size | unused, anonymous | - (files: on the machine's own page) |
| **Networks** | every network with driver, scope and attached containers | not built-in, unused | - |
| **Backups** | every restic backup with what it saves and its last backup, check and test restore | last run failed, not on schedule | *Back up now*, *Check repository*, *Test restore*, *Prune* (`action.updates`) |
| **Hosts** | every machine's Docker Engine: version, drivers, containers, the host check's warnings and whether it matches Docker → Settings | with warnings, differs from Settings, waiting for a restart | *Check now* (`machine.manage`), *Write daemon.json* (`settings.manage` + `action.terminal`), *Restart Docker* (`action.power`; never on the machine running debcontrol) |
| **Jobs** | the newest 500 Docker jobs of every machine | waiting or running, failed | - (cancel on the job's page) |

- **One code path.** Every action runs machine by machine through exactly
  the code of the machine's own button
  ([`docker_ops.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/docker_ops.py),
  [`docker_fleet_actions.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/docker_fleet_actions.py)):
  the same permission, refusals (debcontrol's own stack, a job already
  queued) and audit entries. Rows of machines the account can't see, and
  machines without a confirmed host key, are skipped. At most 200 rows
  per request. A single row goes straight to its job's page.
- **Clean up on every machine** (Images, Volumes and Networks;
  `action.updates`): stopped containers, untagged or all unused images,
  unused networks, build cache and unused anonymous volumes, one prune
  job per listed machine (the group filter applies). **Unused named
  volumes are never removed across machines** - they hold data; do that
  on one machine's Images page with its name typed.
- **Nothing is asked over SSH when a tab opens.** Stacks come from the
  containers' last monitoring sample plus the stacks debcontrol manages;
  images, volumes, networks and Compose projects from what was **last
  read and stored on the machine** (`Machine.docker_inventory`, trimmed
  and capped at 500 of each). That copy is refreshed whenever they are
  read anyway - opening a machine's own Docker pages, every image update
  check (hourly and *Check now*) - and by **Refresh** on the fleet tab,
  which queues one read-only task per machine not read in the last
  minute. The page says how old the oldest list is, and reloads by
  itself when a read changes something (live updates, as on Containers).
- **Hosts** replaces writing and restarting machine by machine:
  *Docker → Settings* still has *Write to machines* / *Restart Docker
  where waiting* for all of them, and points here for some.

## Containers

The **Containers** page is the container list of the latest monitoring
sample (how it is collected: [Monitoring](Monitoring#docker-containers)):
name, ports and links, image (with the newer version if one exists),
vulnerability counts, status and CPU · memory of the last sample, plus
each container's auto-update badge and last update job. Their history -
CPU, memory, network and disk I/O - is in the **Docker charts** per
container above the table, with the same time-range picker and
drag-to-zoom as the Monitoring tab.

- **State tiles** above the table count the containers per state
  (*Running*, *Unhealthy* - a failing health check wins over "running" -,
  *Restarting*, *Paused*, *Stopped*, *Finished* - a one-shot job that is
  done, 0.138.0+ -, *Created*); a click shows only that state, *All*
  shows everything again.
- **Grouped by stack** (0.138.0+): a heading row per stack with its state
  and which services are down, each container named by its service,
  containers of no stack last. Sorting by a column shows the plain list;
  *Group by stack* next to the filter brings the groups back. Filtering
  hides a stack's heading when none of its containers is left.
- **The table remembers** its filter text, the state tile picked and the
  sorted column in your browser, and puts them back on your next visit.
  This works on every table of the Docker tab (images, volumes,
  networks, stacks, backups, vulnerabilities, files); it is a per-browser
  convenience, nothing is stored in debcontrol.
- **Fits half a screen and a phone.** The vulnerability counts are one
  short line (critical and high as badges, the rest as a number; the
  line links to the details). When the table is narrower than about
  1000 px the counts move under the image instead of taking a column;
  below about 700 px (a phone) every row of every Docker table turns into
  a card with "column: value" lines.
- *Start*, *Stop*, *Restart*, *Pause* and *Resume* (`action.power`) are
  in each row's ⋯ menu and on the container's page
  (`POST /machines/{id}/containers/{name}/{action}`, audited as
  `machine.container.<action>`). Pausing freezes the container's
  processes (`docker pause`) without stopping it; debcontrol's own
  containers can't be paused.
- *Check image updates* (`machine.manage`) runs the registry-digest
  comparison described on [Monitoring](Monitoring#docker-containers) now;
  on its own it runs every *Docker image update check* hours (Settings →
  Checks & retention, 24 by default). An image that couldn't be checked
  says why under it (rate limit, login needed, built locally, pinned by
  digest, ...), and the card warns when Docker Hub's rate limit stopped
  the check and says how many Docker Hub requests one check makes.
- *Update all with a newer image* (`action.updates`) queues one update
  job per container; they run one after another.

### Several containers at once

Tick containers (or the box in the header for all of them) and use the
buttons under the table. Each needs the same permission as doing it to
one container:

| Button | What it does | Permission |
|---|---|---|
| *Start* / *Restart* / *Stop* | one `docker start/restart/stop` for all the selected containers | `action.power` |
| *More → Pause* / *Resume* (0.134.0+) | `docker pause` / `docker unpause` | `action.power` |
| *More → Autoheal on* / *off* (0.134.0+) | switches [autoheal](#autoheal) for each selected container, keeping its hourly limit | `action.power` |
| *Update selected* | one update job per container, as below | `action.updates` |
| *Scan images* | one scan job of the selected containers' images | `action.updates` |
| *Remove* | `docker rm` of the selected containers - **stopped ones only**: docker refuses a running one, so stop it first; volumes and images stay | `action.updates` |

debcontrol's own containers have no checkbox, and are left out of
everything but *Start* and *Resume* even when asked for over the API
(audited as a refusal). Start/stop/restart/pause/resume/remove wait for docker's answer and report
it, like a single container's buttons; each container gets its own audit
entry (`machine.container.start` / `.stop` / `.restart` / `.pause` /
`.unpause` / `.remove`).

### Resource limits

A container's page has a **Resources** panel: its memory limit and CPU
limit (cores), with what it used at the last monitoring sample.
*Change limits* (`action.updates`) changes them on the running container
with `docker update`
([`app/ssh/docker_resources.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_resources.py)),
without a restart:

- **Memory** like `512m`, `1.5g`, `2 GiB` (at least 6 MiB). The
  memory+swap limit is set to twice the memory, the default
  `docker run --memory` gives, so lowering memory below an earlier swap
  limit works. Docker can't remove a memory limit in place: recreate the
  container for that.
- **CPU** as cores (`0.5`, `2`); `0` removes the CPU limit.
- **Restart policy** (`no`, `on-failure`, `always`, `unless-stopped`) and,
  for `on-failure`, the number of retries.

An empty field keeps its value. For a Compose service the compose file's
values come back the next time the stack is recreated (the page says
so). debcontrol's own containers are refused (audited as a refusal).
Audited as `machine.container.resources` with the new values.

### Autoheal

Docker marks a container *unhealthy* when its `HEALTHCHECK` keeps
failing, but does nothing about it (a restart policy only acts when the
container exits). A container's page has an **Autoheal** panel
(`action.power` to change it): with it on,
debcontrol restarts the container when a monitoring sample finds it
unhealthy
([`app/services/autoheal.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/autoheal.py)).

- **At most N restarts an hour** (1-10, 3 by default), and at least 3
  minutes between two, so a container that keeps failing isn't restarted
  in a loop. Once the limit is reached debcontrol **gives up** until the
  hour has passed, and says so - on the page, in the audit log and in a
  notification.
- Only a running container that is unhealthy right now; *starting*
  (still in its start period) is left alone. For a container without a
  health check the panel says there is nothing to act on, and how to add
  one.
- debcontrol's own containers are never restarted this way.
- The restart is the same job as the *Restart* button. Each restart or
  giving up is audited as `machine.docker.container.autoheal` (actor
  *autoheal (automatic)*, `result` `restarted` or `gave_up`) and fires
  the `docker.container.autoheal` event; changing the setting is
  `machine.docker.container.autoheal_settings`.

Off by default for every container.

### Links to a container's web interface

The **Ports / links** column (and *Web* on a container's page) turns
what the container declares into links that open in a new tab:

| From | Becomes |
|---|---|
| a Traefik router label, ``traefik.http.routers.<name>.rule=Host(`app.example.com`)`` (with `PathPrefix`, if any) | `https://app.example.com` - plain `http` only when the router has no TLS and only `web`/`http` entrypoints; nothing when `traefik.enable=false` |
| a caddy-docker-proxy label, `caddy=app.example.com` | `https://app.example.com` (or the `http://` address given) |
| a published TCP port, `0.0.0.0:8080->80/tcp` | `http://<machine address>:8080` - `https` for ports 443 and 8443; a port bound to `127.0.0.1` only gets no link |
| `debcontrol.url=https://grafana.example.com/d/home` | exactly that link (several, comma-separated); when present, the only links shown |
| `debcontrol.https=9443,10443` | open these published ports with `https` |
| `debcontrol.hide-ports=true` | no links for published ports |

So for a service behind a proxy debcontrol can't see (for example Traefik
on another host with a file provider), add `debcontrol.url` to its
compose file:

```yaml
services:
  grafana:
    image: grafana/grafana:12
    labels:
      debcontrol.url: "https://grafana.example.com"
```

Labels are written by whoever controls the machine, so debcontrol only
accepts `http`/`https` URLs without a user name or password and checks
host names part by part; links open with `rel="noopener noreferrer"`,
and debcontrol's server never fetches them.

### Endpoint checks for container web links

With **Settings → Checks & retention → Endpoint checks for container web
links** on (off by default), every link above of a running container
gets an HTTP [endpoint check](Checks-and-Status-Page), kept in step with
each monitoring sample
([`app/services/docker_endpoint_checks.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_endpoint_checks.py)):

- a link that appears gets a check (every 5 minutes); one that
  disappears - the container stopped or was removed, or no longer offers
  it - loses its check, history included;
- `debcontrol.check=false` on a container leaves it out;
  `debcontrol.check-path=/health` checks that path instead of the link's;
- the checks carry an *auto* badge on the Checks page. You may change one
  (interval, expected text, notifications) - only whether it exists
  follows the container. Turning the setting off removes them all;
- at most 40 per machine.

Each check runs **from the container's machine** (*Run from*, see
[Running a check from a managed machine](Checks-and-Status-Page#running-a-check-from-a-managed-machine)),
never from the debcontrol server: the addresses come from labels anyone
with access to that machine can write, so the server doesn't send
requests to them. HTTPS on a published port (usually a self-signed
certificate) is checked without certificate verification, a host name
behind a proxy with it.

**Image links.** Next to a newer image version: *Registry* (the image's
page on Docker Hub, GHCR or Quay) and, from the image's own
`org.opencontainers.image.source` label, *Source* and *Release notes*
(the `/releases` page on GitHub or Codeberg, `/-/releases` on GitLab) -
so you can see what changed before updating. A container's page shows
them always.

**A container's page** (`/machines/{id}/docker/containers/{name}`) shows
the container as `docker inspect` describes it right now - image, state,
command, restart policy, ports, networks (each links to its page) and
mounts (a volume links to its file browser) - with the names of its environment variables only: their values
never leave the machine, since they usually hold secrets. From there:
*Update*, *Roll back*, the update settings, *Shell* and *Files*.

### Updating a container

An update is one job in two steps
([`app/ssh/docker_update.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_update.py)):

1. **Pull** the reference the container was created from (`nginx:1.27`).
   Pulling changes nothing that runs. If the image id did not change, the
   job ends as **skipped** ("already the newest"). When a vulnerability
   gate is set, the new image is scanned here (and the running image too,
   for the *worse* gate, if it has no scan yet).
2. **Recreate**, only when the image changed and the gate let it through:
   - a container Compose created is recreated by Compose itself
     (`docker compose up -d --no-deps <service>` with the project's own
     files and directory), so the project stays the one source of truth;
   - any other container is recreated from its own `docker inspect`: the
     same configuration minus what came from the old image's defaults (so
     the new image's defaults apply), with every volume kept - anonymous
     ones too - and reconnected to all its networks with their aliases
     and fixed addresses. It is created through the Docker Engine API
     with curl in a helper container, because the CLI can't create a
     container from an inspect record.

The old container is renamed to `<name>-debcontrol-old` (not removed)
until the new one is up. The new one has to be running, not restarting
and with a restart count of 0 after **15 seconds**; otherwise its last 40
log lines go into the job's output, it is removed and the old one is
renamed back and started (for a Compose service: the previous image is
tagged again and the service brought up on it). The job then fails with
"the previous one was put back".

Not updatable, and the job ends **skipped** (not failed, 0.153.3+) with
the reason on its page: a container **pinned** to an image id or digest
(`image: redis:6.2-alpine@sha256:…` in its compose file keeps exactly
that image - change the pin to update it), and one whose image was
**built on the machine** (nothing to pull - rebuild it). "Built on the
machine" means that neither the running image nor the image its tag
points at now has a registry digest: once the tag was pulled (by hand,
by Compose, by an earlier update stopped after its pull), the running
image is left untagged, and Docker's containerd image store then lists
no repo digests for it, although it came from a registry - the tag's
own image settles it.

**Roll back** recreates the container on the image it ran before its
last successful update or rollback - the same recreate step, after
tagging that image with the container's reference again. It needs that
image to still be on the machine; a clean-up of *every image no container
uses* removes it.

### Automatic updates and the vulnerability gate

Each container has three settings (`action.updates`, table
`docker_container_settings`):

- **Update automatically** - the container is picked by the scheduled
  task *Update Docker containers* with the scope "Those set to update
  automatically". Nothing updates on its own without such a task.
- **How far automatic updates may go** (`update_policy`,
  [`app/services/update_policy.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/update_policy.py)) -
  *Any newer image* (`any`, the default and what every container did
  before 0.125.0), *Minor and patch versions* (`minor`: never a new major
  version) or *Patch versions only* (`patch`: same major.minor). It
  applies to that scheduled scope only; an update started by hand (or by
  the scopes "with a newer image" / "all") is not limited. Two parts:
  - **The guard**, for every container: after the pull, the version the
    new image declares (`org.opencontainers.image.version`) is compared
    with the running image's (or, when that declares none, with its
    version tag). Outside the policy - or when the new image declares no
    version - nothing changes: the tag points at the running image again
    and the job ends **skipped** with the versions in its message.
  - **The tag bump**, for a container not created by Compose on a version
    tag (`nginx:1.27.3`): the newest tag of the same shape (same `v`,
    flavour like `-alpine`, number of parts) the policy allows is pulled
    from its public registry (the ones listed on
    [Monitoring](Monitoring#docker-containers)) and the container is
    recreated on it (`nginx:1.27.4` for `patch`, `1.29.0` for `minor`).
    *Roll back* after such an update goes back to the old tag too. A
    Compose container keeps its tag - its compose file decides - and the
    containers table shows the newer tag the policy allows as a hint
    ("change the tag in the compose file"); for any other container it
    shows where the next automatic update moves.
- **Vulnerability gate** - what stops its updates
  ([`app/services/docker_gate.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_gate.py)):

| Gate | The update is stopped when |
|---|---|
| `off` | never (no scan) |
| `critical` | the new image has a critical vulnerability |
| `high` | the new image has a critical or high vulnerability |
| `worse` | the new image has more critical + high vulnerabilities than the running one |

A manual update can choose a gate for that one run (the default is the
container's own setting); a scheduled task can use each container's
setting or one gate for all.

The gate **fails closed**: when it is on and neither scanner could scan
the new image (or, for `worse`, the running image has no scan to compare
with), the update is stopped - "could not check" never counts as
"nothing found". A stopped update changes nothing: the tag is pointed back
at the running image so nothing deploys the new one by accident, the job
ends as **blocked** with the reason, and the *Docker update blocked*
notification fires.

## Images and vulnerability scans

The **Images** page reads the machine live: every image with its size,
whether a container uses it, and its vulnerability counts, plus Docker's
disk-usage summary. *Scan* one image, or a scope:

| Scope | Scans |
|---|---|
| *Scan images in use* (`in_use`) | every image a container uses |
| *Scan new images* (`unscanned`) | images in use that have no scan yet |
| *Scan all images* (`all`) | every image on the machine |

At most 200 images per scan job.

**How a scan works**
([`app/ssh/docker_scan.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_scan.py)):

- **Both scanners, always the newest.** Trivy (`aquasec/trivy:latest`)
  and Grype (`anchore/grype:latest`) run in throwaway containers on the
  machine. Each scan pulls both images first (without internet it falls
  back to the copy already there), and each refreshes its vulnerability
  database, kept between runs in the named volumes
  `debcontrol-trivy-cache` and `debcontrol-grype-cache`.
- **One list.** A finding reported by both scanners for the same
  vulnerability id, package and installed version is one finding; it
  keeps the higher severity and says which scanners saw it. Grype's
  "negligible" counts as low. If one scanner fails, the other's findings
  are kept and the failure is shown with the scan.
- **Little leaves the machine**: each scanner prints one line per finding
  through a template instead of its full JSON report.
- The scanners see the images through the Docker socket, mounted
  read-only, and get no other access to the machine.

A scan is stored per image id (`docker_image_scans`, up to 2,000
findings, most severe first); scans of images no longer on the machine
are dropped. **Vulnerabilities** of an image
(`/machines/{id}/docker/images/{image_id}/vulnerabilities`) lists them
with package, installed and fixed version and a link, filterable by
severity and searchable by id or package.

### One image: details, layers, pull, tag, remove

A click on an image in the list opens its page
(`/machines/{id}/docker/images/{image_id}`, `machine.view`), read live
from the machine
([`app/ssh/docker_images.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_images.py)):
tags, digests, created, size, platform, entrypoint, command, user,
working directory, exposed ports, the containers using it, labels, and
its **layers** (`docker history`, oldest first, each build step with its
size). The image's environment variables are never read: they can carry
secrets baked into an image.

With `action.updates`:

- **Pull** - on the Images page, any reference (`nginx:1.27`,
  `ghcr.io/owner/app@sha256:...`); on an image's page, *Pull ... again*
  per tag gets the newest image for that tag. A pull runs as a job (*Pull
  image*, cancellable) whose result has the pulled image id; running
  containers keep their image until they are updated.
- **Tag** - `docker tag` under a new name (`registry.example.com/app:1.2.3`).
- **Remove** - `docker image rm`, never forced: removing a tag keeps the
  image while another tag points to it, and Docker refuses an image a
  container uses (its answer is shown). The list offers *Remove* only for
  images no container uses.

Audited as `machine.docker.image.pull`, `.tag` and `.remove` (a failed
remove or tag as a failure, with Docker's answer).

The totals over the images the machine's containers use are kept on the
machine (`Machine.docker_vulnerabilities`) and feed the notification
conditions `docker.critical_vulnerabilities` and
`docker.high_vulnerabilities`.

### Packages inside an image (SBOM)

Every scan also keeps the image's packages: Trivy lists each package it
finds (`--list-all-pkgs`) - system packages and language libraries -
with its version, type (`debian`, `alpine`, `python-pkg`, `gobinary`,
`node-pkg`, ...) and package URL, at most 10,000 per image
([`app/services/docker_sbom.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_sbom.py)).
They are replaced with each scan Trivy answered; images scanned before
0.133.0 get theirs with their next scan.

- **An image's page** shows how many packages of which type, and
  **Download CycloneDX** (`machine.view`) gives them as a CycloneDX 1.6
  JSON file for tools that take an SBOM.
- **Security → Package search** (`/security/packages`) also lists the
  packages inside the machines' scanned images (*In Docker images*:
  machine, image, package, version, type; the source filter *Docker
  images* shows only those) - which images carry `openssl 3.0.x`, also
  for a vulnerability without a CVE yet. Images are matched by the
  **start** of the package name (at least 2 characters, case-insensitive,
  up to 500 rows), through an index, so the search stays fast with
  millions of rows; scoped to the machines the account can see.

### Across the fleet, and accepting a vulnerability

**Security → Container vulnerabilities** (`/security/containers`,
`machine.view`, scoped to the machines the account can see) lists every
critical and high vulnerability in the stored scans: **where it is**
(the first four images that have it, each with the containers that run
it and the machine, 0.158.1+), how many machines and images have it,
whether a fixed version exists, most severe and widespread first
(searchable by id, package or image, at most 500 rows). Each
vulnerability's page shows every machine, image, the containers running
that image, package, installed and fixed version - "which of my machines run an image with CVE-...?" in one
place. The critical and high findings are kept one per row
(`docker_image_findings`, indexed by vulnerability id) for this; the
upgrade to 0.125.0 fills it from the scans already stored.

A critical or high vulnerability can be **accepted** until a date
(`action.updates`, and only by an account not limited to some machine
groups, since it applies everywhere): for every image, or for one image
repository (`docker.io/library/nginx`, all its tags), with a reason, for
1-365 days (90 by default). Until then it is left out of each scan's
counts (what the scanners found stays in `raw_counts`), so the gate, the
machine's totals, the vulnerability conditions and every count on the
Docker tab no longer see it; the image's vulnerability list marks it
*accepted until ...*. The counts follow within a minute (a background
job), and an hourly job removes acceptances past their date so the
vulnerability counts again. Revoking does the same at once
(`app/services/docker_acceptances.py`).

### Clean-up (prune)

The Images page's **Clean up** (`action.updates`) shows how many stopped
containers and images each option would remove, then runs Docker's own
prune commands as a job and reports the space reclaimed
([`app/ssh/docker_prune.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_prune.py)):

| Option | Removes |
|---|---|
| Stopped containers | `docker container prune` |
| Untagged images | dangling images only (`docker image prune`) |
| Every image no container uses | `docker image prune -a` |
| Unused networks | `docker network prune` (never the built-in ones) |
| Unused anonymous volumes | `docker volume prune` |
| Also unused named volumes | `docker volume prune -a` - **data**: needs the machine's name typed |
| Build cache | `docker builder prune` |

A volume or image a container uses is never removed - that is Docker's
own rule. A **scheduled** clean-up never removes named volumes.

## The Docker host check

**Docker → Host** (`/machines/{id}/docker/host`, `machine.view`) shows
how the Docker Engine is set up - version, storage driver, logging
driver and its `max-size`, cgroup version, containers, live restore,
whether `/etc/docker/daemon.json` exists - and what in it commonly
causes trouble, warnings first
([`app/services/docker_host_check.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_host_check.py)):

| Finding | Level | What it means |
|---|---|---|
| Logs without rotation | warn | the `json-file` driver (Docker's default) without `max-size`, per container and for the daemon's default - the logs grow until the disk is full |
| Big log files | warn | container log files over 100 MB (only when the account can read them, i.e. root) |
| Docker Engine update | warn | a newer `docker-ce` / `docker.io` / `moby-engine` package waits (from the machine's last package check) |
| Privileged containers | warn | `--privileged` |
| Deprecated storage driver | warn | `devicemapper`, `aufs`, `overlay`, `vfs` |
| Invalid `daemon.json` | warn | the daemon won't start after its next restart |
| No memory limit | info | running containers without one |
| Docker socket mounted | info | root on the host for whoever controls the container |
| Host network or PID namespace | info | `--network host` / `--pid host` |
| Live restore off | info | containers stop while the daemon restarts or is upgraded (not reported under Swarm) |
| Docker warnings | info | what `docker info` itself warns about |

Each finding says how to fix it. The check is read with every *Check
image updates* (also *Check now* on the page) by one read-only SSH
command
([`app/ssh/docker_host.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_host.py))
and stored on the machine (`Machine.docker_host_check`); the Containers
page links to it when it found warnings.

When [Docker → Settings](#docker-settings-daemonjson-and-defaults) apply
to the machine, the page also has a **Docker → Settings on this machine**
panel: each managed key that differs (what the machine's `daemon.json`
has, what the settings want), whether a Docker restart is waiting, and
*Write daemon.json* / *Restart Docker* for this machine alone.

## Docker settings (daemon.json and defaults)

**Docker → Settings** (`/docker/settings`, 0.134.0+;
[`app/services/docker_daemon.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_daemon.py))
keeps the Docker Engine set up the same way on every machine - or only
on the machine groups ticked under *Machines* - and sets the defaults
for containers debcontrol sees for the first time.

**The `daemon.json` keys.** Each field left on *Keep as it is* (or
empty) is not managed: debcontrol changes only the keys set here and
keeps everything else in `/etc/docker/daemon.json` as it is.

| Setting | `daemon.json` | Notes |
|---|---|---|
| Log driver | `log-driver` | `json-file` (Docker's default), `local` (compressed, recommended), `journald` |
| Maximum size of one file / Files kept | `log-opts.max-size` / `max-file` | e.g. `20m` and `5`: at most 100 MB per container; only for `json-file` and `local` |
| Live restore | `live-restore` | containers keep running while the daemon restarts or is upgraded (not with Swarm) |
| No new privileges | `no-new-privileges` | processes in containers can't gain rights (setuid, sudo) |
| Build cache kept | `builder.gc.defaultKeepStorage` (and `enabled`) | e.g. `20GB` |
| Address pools for new networks | `default-address-pools` | one per line, `10.210.0.0/16 24`: a private IPv4 range and network size (prefix to /29), at most 10 - keeps Docker off your LAN or VPN addresses |
| DNS servers for containers | `dns` | up to 4 IP addresses |
| Docker Hub mirrors | `registry-mirrors` | up to 5 `http(s)://` addresses without a user name or password |

Docker reads most of these only when it restarts, and the log settings
and address pools apply to containers and networks created afterwards.

**Writing and restarting are two steps.** *Save* only stores the
settings (`settings.manage`; not for an account limited to some machine
groups, since they are for the whole fleet). Under *Where the machines
stand* every machine in scope shows whether it matches (from its last
[host check](#the-docker-host-check)), what differs, and whether a
restart is waiting:

- **Write to machines (N)** (`settings.manage` + `action.terminal`; also
  *Write daemon.json* on one machine's Host page, `action.terminal`)
  queues a *Write daemon.json* job per machine. It reads the current
  file (an unreadable or invalid one is never written over), merges the
  managed keys in, and - when something changes - checks the new file
  with `dockerd --validate` (Docker 23+; older says it couldn't), copies
  the old one to `daemon.json.debcontrol.bak` and installs the new one
  as root (`sudo -n`; a no-op for root). The file goes over standard
  input, never into a command line. Docker is not restarted; the machine
  shows *Restart needed*.
- **Restart Docker where waiting (N)** (`action.power`; also *Restart
  Docker* on one machine's Host page) queues a *Docker restart* job per
  such machine: `systemctl restart docker` (or `service`), then waits up
  to 90 s for `docker info`. If Docker doesn't come back, the backup is
  put back and Docker restarted again, and the job fails saying so.
  Containers without live restore stop for a moment and start again per
  their restart policy. **The machine debcontrol runs on is never
  restarted this way** - restart Docker there yourself
  (`sudo systemctl restart docker`) when convenient. It shows *Restart
  by hand* until then; since 0.136.0 the host check reads when `dockerd`
  last started, so the next check (hourly, or *Check now* on its Host
  page) notices a restart done by hand and clears *Restart needed* -
  on any machine, not only that one.

**Defaults for new containers.** *Automatic updates* (off, or patch /
minor / any), *Vulnerability gate* and *Autoheal for containers with a
health check*. A container gets them the first time a monitoring sample
sees it (never one that existed before, never debcontrol's own, and
autoheal only when it has a health check); a container's own settings,
once changed, always win. A new stack's form starts with the default
gate.

Audited as `docker.settings.update` (what changed), `docker.settings.apply`
(how many machines) and per machine `machine.docker.daemon.apply` /
`machine.docker.daemon.restart`.

## Volumes and networks

**Volumes** lists every volume with its driver, which containers use it
and - on request, since Docker has to measure them - its size. Each
volume has a file browser (`action.terminal`). **Networks** lists the
networks with their driver, scope and the containers attached.

**A network's page** (`/machines/{id}/docker/networks/{name}`, 0.120.0+;
click its name in the list or on a container's page) shows what
`docker network inspect` says right now: driver, scope, when it was
created, whether it is internal, attachable, an ingress network or has
IPv6, the IPAM driver with each subnet, gateway and IP range, the
driver options, labels, its Compose project, and every attached
container with its IPv4, IPv6 and MAC address (each links to the
container). Docker's own `bridge`, `host` and `none` are marked as
built-in.

## Shell and files inside a container

**Shell** (`action.terminal`) opens a shell inside the container: the
machine terminal's WebSocket with `?container=<name>`, which runs
`docker exec -it` into it (bash if the image has it, else sh) as root
inside the container - the same as `docker exec` by hand. It is the
[machine terminal](Terminal-Logs-and-Runbooks)
in every other respect: same permission, same time limit, same recording,
and audited as `machine.container.shell.open` / `.close`. Like the
terminal it is web-only. It needs a confirmed host key.

**Files** (`action.terminal`) browses, views, edits, downloads, uploads,
creates folders and deletes - in a container or in a volume
([`app/ssh/docker_files.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/docker_files.py)):

- **In a container**, listing, new folders and deleting run inside it
  with `docker exec`, so it must be running and have a shell (a
  "distroless" image has none). Reading and writing go through
  `docker cp`, which works on a stopped container too.
- **In a volume**, everything runs in a throwaway busybox container with
  no network and only that volume mounted at `/data` - read-only for
  listing and reading. Paths are kept inside the volume.
- Limits: 2,000 entries per folder, text edited up to 256 KiB, downloads up
  to 50 MiB, uploads up to 25 MiB, enforced on the machine. A file keeps
  its owner and mode when it is saved.
- **Show changes** (0.126.0+) compares the edited text with the file as it
  is on the machine *now* (a unified diff, at most 2,000 lines shown)
  before anything is saved.
- **Saving never overwrites someone else's change** (0.126.0+): the editor
  remembers the SHA-256 of the version it opened, and the worker reads the
  file again right before writing. When it differs, nothing is written -
  the editor comes back with your text kept, the differences against the
  current version shown, and saving again overwrites that version. The
  refusal is audited (`machine.docker.file.write` with `conflict`).
- **Several files or a whole folder** (0.126.0+): pick several files, or a
  folder (its subfolders kept; the browser sends each file with its path
  inside the folder). Up to 1,000 files and 25 MiB in all, sent as one tar
  stream. Every path is checked (no `..`, nothing absolute, no control
  characters) when the tar is built and again in the worker, which also
  refuses anything but plain files and folders. Several files are written
  owned by root (644, folders 755); a single file replacing an existing
  one still keeps its owner and mode.
- **Download a folder** (0.126.0+) as `.tar.gz` - a folder's row, or
  *Download this folder* - with owners and modes, up to 50 MiB before
  compression (compressed in the worker).
- Every download and every change is audited (`machine.docker.file.*`).

## Stacks

The **Stacks** page lists every Compose project on the machine (0.138.0+:
one table, the stacks debcontrol deploys marked *managed*), and below it,
when there are any, the stacks debcontrol deploys with their source and
last deployment.

### Compose projects on the machine

Any Compose project - started by hand, by another tool, or by debcontrol
- is one row: its name (and directory), its state, and its services as
small chips - a dot coloured by the service's state (green running, grey
stopped, red exited with an error or unhealthy, amber restarting or
paused, an empty dashed one for a finished one-shot job), each a link to
the container. Every action is in the row's **⋯ menu**; read from `docker
compose ls` and its containers' labels.

#### A stack's state

One word for the whole stack, the same on this page, on Docker →
Stacks, in the heading rows of the containers lists and in the REST API
(`summary` / `state`, `running`, `services`, `completed`, `down`):

| State | When |
|---|---|
| *running* | every service that should run runs |
| *partly running* | some do, some don't - the line under it names the ones that are down |
| *stopped* | none runs |
| *finished* | the stack holds nothing but one-shot jobs, all done |

A **one-shot job** - a migration, a data import, a backup run: a
container whose restart policy is `no` or `on-failure` - that exited
with code 0 is *finished*: it did its job, so it is not counted as a
stopped service (debcontrol's own `migrate` and `import-from-*` are
such). The restart policy comes from `docker inspect`, read with the
machine's inventory (its Docker pages, the hourly image check, *Refresh*
on a fleet page) and kept as `one_shot` in the stored inventory, since
`docker ps` has none. Since 0.153.1 every monitoring sample also reads
the restart policy of the stopped containers (one `docker inspect` of
just those), so a job that finished after the last inventory read is
*finished* within a minute too. A one-shot job that failed
(any other exit code) counts as down, like any stopped service.

| Action | Permission | What it runs |
|---|---|---|
| Start, stop, restart | `action.power` | `docker compose start` / `stop` / `restart` |
| Down | `action.power` | `docker compose down --remove-orphans` - containers and networks, never volumes |
| Up | `action.updates` | `docker compose up -d --remove-orphans` with the project's own files |
| Pull & recreate | `action.updates` | `docker compose pull`, then `up -d` |
| View its compose files | `action.terminal` | reads the files (up to 512 KiB each) |
| Edit its compose files | `action.terminal` (+ `action.updates` to apply) | writes one file, checks the project, optionally `up -d` |

Which files a project uses is always read from the machine, never taken
from the request: `up` with a file of one's choosing could start any
container with any mount, which is more than `action.updates` grants.

**Editing a compose file** (0.120.0+; *Edit* on the project's compose
files page) replaces one of the files the machine reports for that
project - any other path is refused - with the text from the editor (up
to 512 KiB, sent on SSH standard input). The old text is kept, the whole
project is checked with `docker compose config`, and when the check
fails the old text is put back and the error shown, so a typo never
stays on disk. A file debcontrol's account can't write (owned by root,
say) is written through a throwaway `busybox` container. Ticking *Apply
right away* runs `up -d --remove-orphans` afterwards, which also needs
`action.updates`. Stacks debcontrol deploys are edited on their own
page instead (their files are rewritten on every deployment), and
debcontrol's own project can't be edited. Audited as
`machine.docker.project.compose_edit`.

### Stacks debcontrol deploys

A **stack** (`action.terminal` to create or edit, table `docker_stacks`)
has a name - the Compose project name: lowercase letters, digits, `_` and
`-`, up to 63 characters, kept once the stack exists - and one source:

- **Editor**: a `compose.yaml` written in debcontrol (it must be YAML with
  a `services` section, nested at most 64 levels deep; the rest is checked by `docker compose config` on
  the machine) and an optional `.env`.
- **Git**: a repository, a branch (default `main`), the compose file's
  path inside it (default `compose.yaml`), optionally **more compose
  files** (0.124.0+, up to 5, one path per line, applied in order after
  the first like `docker compose -f a -f b`), and how to reach it:
  - **HTTPS** (`https://host/owner/repo.git`, no credentials in the
    address) with, for a private repository, an access token (a token
    given as `user:token` sets the user name, otherwise
    `x-access-token` is used);
  - **SSH** (0.124.0+; `git@host:owner/repo.git` or
    `ssh://git@host[:port]/owner/repo.git`) with a **deploy key**:
    *Generate a new key* makes an Ed25519 key and shows its public half
    on the stack page - add it to the repository as a read-only deploy
    key (GitHub: Settings → Deploy keys) - or paste a private key without
    a passphrase (OpenSSH or PEM; Ed25519, ECDSA or RSA of 2048 bits or
    more). The private key is stored encrypted and never shown again.
    The repository **host's key is pinned**: paste its known_hosts
    line(s) (`ssh-keyscan`), or leave it empty and the key seen on the
    first connection is recorded and required from then on; a different
    key stops the deploy. Pointing the stack at another server forgets
    the pinned key.

  The `.env` is still written in debcontrol and never goes into the
  repository. Services with a `build:` section are built on the machine
  from the repository on every deploy (`up --build`; cached layers keep
  an unchanged build quick); their build context is relative to the
  compose file, so a stack can live in a subdirectory of a monorepo.

The compose file and the `.env` are at most 512 KiB each.

**Directory** (0.120.0+): a new stack's files go by default to
`~/.local/share/debcontrol/stacks/<name>/` of the account debcontrol
connects as; *Directory on the machine* puts them anywhere else - an
absolute path or `~/...`, e.g. `/opt/blog` or `/srv/stacks/blog`.
Refused: `..`, system directories (`/bin`, `/boot`, `/dev`, `/etc`,
`/lib*`, `/proc`, `/run`, `/sbin`, `/sys`, `/usr`,
`/var/lib/docker`, `/var/lib/containerd`) and anything inside them,
directories too broad to own (`/`, `/home`, `/root`, `/var`,
`/var/lib`, `/opt`, `/srv`, `/mnt`, `/media`, `/tmp`), and a directory
another stack of the machine already uses. The directory is chosen once,
when the stack is created (the API answers 422 to a different one on
`PUT`). debcontrol marks a directory it deploys into with a
`.debcontrol-stack` file holding the stack's name, and refuses to deploy
into a directory that already has files but not that mark - an existing
project is never overwritten. Deleting such a stack removes only what
debcontrol wrote (`compose.yaml`, `.env`, `repo/` and the mark) and the
directory only if it is then empty.

**Deploying** (`action.updates`; *Deploy*, or *Deploy right after saving*
on the form) writes the
stack's files to its directory - `compose.yaml` and `.env`, or the
repository shallow-cloned into `repo/` plus `.env` - then runs
`docker compose config`, `pull` (unless asked not to) and
`up -d --remove-orphans`. Git runs in a helper container
(`alpine/git:latest`) as the same account. The stack page shows the
deployed commit, when it was deployed, whether the stored settings
changed since, and its recent jobs.

### Deploy safety: check, history, rollback and the gate

Three switches per stack (0.124.0+, *Deploy safety* on the form, all off
by default), plus a check you run when you want it:

- **Check changes** (`action.terminal`; also *Save and check* on the
  form) changes nothing on the machine. For a stack written in
  debcontrol it shows the compose file as saved against the one last
  deployed, and which `.env` variables were added, removed or changed -
  **by name only**, values are secret. For a Git stack it fetches the
  branch into a scratch directory and shows the new commits, the changed
  files and the compose files' diff since the deployed commit. Then it
  runs `docker compose config -q` on the new files with the new `.env`.
  The result is a *Stack check* job; its output is shown only to
  `action.terminal` (it contains the compose file).
- **Keep a history of deployed versions**: every successful deploy is
  saved (the last 20; table `docker_stack_versions`) with its compose
  file or Git source and commit, its `.env` (encrypted), who deployed it
  and when. The **History** panel on the stack page lists them; *Show*
  (`action.terminal`) shows a version's compose file and its differences
  from the stack as saved now; *Roll back* (`action.terminal` and
  `action.updates`) makes that version the stack's settings again and
  deploys it - a Git stack at that version's commit, and with
  **auto-sync turned off** (otherwise the next check would deploy the
  branch's newest commit again).
- **Roll back automatically when a deploy fails**: after `up`, debcontrol
  waits up to 3 minutes for every container to run and be healthy - none
  restarting, dead, unhealthy or exited with an error, no restart count
  going up, three good checks in a row (a container that exited with 0, a
  one-off job, is fine). If that doesn't happen, or `up` itself fails,
  the previous version is written back and started again, and the job
  ends failed with *the previous version was put back*. This needs a
  previous deploy made with 0.124.0 or later (before that, which `.env`
  went with the running version isn't known).
- **Vulnerability gate for new images** (`off`, `critical`, `high`,
  `worse` - the same rules as for [container updates](#automatic-updates-and-the-vulnerability-gate)):
  the deploy writes the files and pulls, then scans with Trivy and Grype
  each image that would **newly** run (an image already running isn't
  what this deploy changes) and compares it with what its tag ran before.
  When the gate stops it, nothing is started: each pulled tag points at
  the image its container runs again, the previous files are put back,
  and the job ends **blocked** with the reason per image (also sent as
  `docker.stack.failed`). Images built on the machine aren't scanned.

Auto-sync doesn't deploy again a commit whose last deploy failed, was
rolled back or blocked - a new commit or a deploy by hand does.

**Deleting** a stack takes it down, deletes its directory on the machine
and forgets it. Its named volumes go too only when asked for, with the
stack's name typed. A stack that was never deployed is simply forgotten.

### GitOps: auto-sync and the webhook

A Git stack is kept up to date in two ways:

- **Auto-sync** (a switch on the stack): every 5 minutes debcontrol asks
  the repository for the branch's newest commit (`git ls-remote`, no
  clone) and deploys it when it isn't the deployed one, or when the stored
  settings changed (but not a commit whose last deploy failed or was
  blocked). *Check Git now* (`action.updates`) does the same at
  once.
- **Webhook** (`action.terminal` to create, replace or remove): debcontrol
  makes a URL `https://<debcontrol>/hooks/docker/<token>` for the Git host
  (GitHub, GitLab, Gitea...) to call on a push:

  ```bash
  curl -fsS -X POST https://debcontrol.example.com/hooks/docker/<token>
  ```

  The URL is **shown once**, when it is made, and stored only as the
  token's SHA-256 - make a new one if it is lost. It is the whole
  credential, so it works without a session and outside the sign-in
  network allowlist, but all it can do is have that one stack pulled from
  its own configured repository and branch and deployed. The request body
  is ignored; what is deployed never comes from the caller. An unknown
  token answers 404; calls less than 10 seconds apart, and calls while a
  deployment is already waiting or running, are accepted (202) without
  queuing another. Audited as `machine.docker.stack.webhook_deploy` by
  "Git webhook (automatic)".

### Shared variables and secrets

**Docker → Variables** (0.131.0+, `action.terminal`, table
`docker_variables`) holds variables several stacks share - `TZ`,
`SMTP_HOST`, a mail password. Each has a name (`[A-Za-z_][A-Za-z0-9_]*`,
up to 128 characters), a value (one line, up to 16 KiB), an optional
description and a **scope**: all machines, one machine group or one
machine. For a stack's machine the most specific definition of a name
wins - the machine's own, then its group's, then the one for all
machines.

- Every value is stored encrypted (`encrypt_secret`). A variable marked
  **secret** is never shown again, on the page or in the API; editing it
  keeps the value unless *Set a new value* is chosen, and it stays secret
  until it gets a new value.
- A stack **picks** variables by name (*Shared variables* on the stack
  form, up to 100). Nothing reaches a stack that didn't pick it.
- On every deploy and check the picked values for the stack's machine are
  appended to the `.env` debcontrol writes, after a
  `# Shared variables (debcontrol)` line, quoted so Compose takes them
  literally. A variable the stack's own `.env` already sets keeps the
  stack's value. A picked name defined nowhere for that machine is left
  out, and the stack page says so.
- The stack's content hash includes the shared values, so changing a
  variable shows the stacks using it as *changed since deploy*; deploy
  them to apply it. Stacks that pick no variable keep exactly the hash
  they had before 0.131.0.
- An account limited to some machine groups manages only its groups' and
  machines' variables and sees the ones for all machines read-only (it
  can still pick them: they apply to every machine by definition).

Audited as `docker.variable.create` / `.edit` / `.delete` (never the
value).

### Taking over what already runs

**Adopting a Compose project** (0.131.0+, *Adopt* on a project under
*Compose projects on the machine*, `action.terminal`). The project's
compose file and `.env` are read from the machine (with several compose
files, `docker compose config --no-interpolate` merges them into one
without filling in variables, so nothing from the environment leaks
into it) and stored as a stack written in debcontrol with the same
name - the Compose project name - and **the same directory**. The only
change on the machine is the `.debcontrol-stack` mark in that directory;
nothing restarts. The first deploy writes `compose.yaml` and `.env` next
to the project's own files and recreates only what differs. Refused
(nothing stored) when debcontrol already manages that name or directory,
the directory is gone, isn't writable by debcontrol's account or is
already marked for another stack, the directory is one debcontrol never
deploys into (see *Directory* above), `docker compose config` fails, or
the project is debcontrol's own. Audited as
`machine.docker.project.adopt` (also a refusal, with its reason).

**A `docker run` container to a stack** (0.131.0+, *Make a stack from it*
on a container not started by Compose, `action.terminal`). debcontrol
reads `docker container inspect` and the image's own settings and fills
in the new-stack form:

- image, `container_name`, restart policy, command / entrypoint / user /
  working directory where they differ from the image, ports, bind mounts,
  tmpfs, capabilities, devices, DNS, extra hosts, sysctls, memory / CPU
  limits, shared memory, logging, labels (not the image's own) and a
  health check the image doesn't already define;
- environment variables the image doesn't set go into the stack's `.env`
  (stored encrypted) and reach the container through `env_file: .env`,
  never into the compose file;
- named volumes and networks other than the default bridge become
  `external`, so the data stays where it is; a container on the default
  bridge keeps `network_mode: bridge`;
- every `$` is doubled, so Compose doesn't interpolate a label holding a
  password hash;
- what has no equivalent (`--link`, `--volumes-from`, GPU requests) is
  listed as a warning above the form.

Review the file and save. The stack remembers the container
(`replace_container`); its **first deploy** stops it and renames it to
`<name>-pre-debcontrol`, runs `up`, and removes the old container once the
stack runs (and is healthy, with automatic rollback on). If `up` or the
health wait fails, the stack is taken down and the old container renamed
back and started. A container that belongs to a Compose project, or
debcontrol's own, is never touched.

### Drift

**Drift** (0.131.0+) is a managed stack changed on the machine outside
debcontrol. *Check drift* on the stack page (`action.updates`; it only
reads) compares the machine with what debcontrol deployed last:

- the SHA-256 of `compose.yaml` (written in debcontrol) and `.env` in the
  stack's directory against the deployed ones (changed or missing);
- for a Git stack, the commit checked out in `repo/` (read from
  `.git/HEAD`) against the deployed commit;
- each container's `com.docker.compose.config-hash` label against
  `docker compose config --hash` of the files there now: a container
  created from other settings (edited files, `docker compose up` or
  `docker run` by hand), a service without a container, or a container
  of the project without a service.

The result, its time and the findings are kept on the stack and shown
on its page and, as a badge, in the stacks list. *Check for drift every
hour* (off by default) adds the stack to an hourly sweep (Beat
`check-stack-drift`, one task per stack); turning to drift sends the
`docker.stack.drift` notification once. A stack that was never deployed
by debcontrol (just adopted, say) isn't checked - there is nothing to
compare with yet.

To put it right, **deploy** (back to what is stored), or - for a stack
written in debcontrol - **Take the machine's files over**
(`action.terminal`): its `compose.yaml` and `.env` are read back and
stored, without the shared variables debcontrol appended (they stay
shared). Nothing is deployed. Audited as `machine.docker.stack.import`.

### Moving or cloning a stack to another machine

A stack's page has **Move or clone to another machine** (`action.terminal`
and `action.updates`; the target must be visible to the account, have a
confirmed host key and Docker access)
([`app/services/docker_transfer.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/docker_transfer.py)).
It adds the stack to the target - same compose file or Git source,
`.env`, deploy key and settings; no webhook (make a new one) and no
history - and starts a **Stack move / clone** job there:

1. It reads the stack on the source: the named volumes Compose created
   for the project and the host paths its containers bind-mount.
2. It refuses before changing anything when the target already has a
   volume of one of those names, or the stack's directory there holds
   other files.
3. It **stops the source** (only when its data is copied, or for a move).
4. It copies the data **through debcontrol**: `tar` in a busybox
   container on the source writes to SSH, debcontrol hands each chunk to
   `tar` in a busybox container on the target. No storage both machines
   can reach and no SSH key between them is needed; ownership,
   permissions and timestamps are kept. The job's output lists what was
   copied and how much; the job can be cancelled while it copies.
5. **Clone**: the source is started again (both run afterwards - mind
   published ports and host names). **Move**: the source is taken
   *down* (`docker compose down`, so a `restart: always` container doesn't
   come back with a reboot); its stack, volumes and files stay until you
   delete them there, after checking the copy. A failed copy always
   starts the source again.
6. It queues an ordinary deploy on the target.

What is copied: named volumes of the project with the `local` driver
and no options (a volume on NFS or a bind-type volume lives elsewhere),
and bind-mounted paths inside the stack's directory (`./data`,
`./nginx.conf`); a Git stack's `repo/` comes from the repository. Other
host paths (`/srv/media`) and skipped volumes are listed in the job's
output, never copied. Without *Copy its data* only the stack is set up.
debcontrol's own stack is refused. If debcontrol restarts during a copy,
the job ends as failed and is not repeated on its own.

Audited as `machine.docker.stack.transfer` on the source machine
(`target`, `mode`, `data`).

## Private registries

**Docker → Registries** (0.131.0+, `action.terminal`, table
`docker_registries`) holds logins to private registries: a server
(`ghcr.io`, `registry.gitlab.com`, `registry.example.com:5000`; entered
with or without `https://`, stored as host[:port]), a user name, a
password or token (stored encrypted, never shown again) and a scope - all
machines, one group or one machine; for a machine the most specific
login per server applies.

- Saving one queues a login on every active machine in its scope that
  has Docker and a pinned host key (one task per machine). The machine
  runs `docker login --password-stdin`: the password travels on SSH
  standard input only, never on a command line. Docker keeps the login in
  the configuration of the account debcontrol connects as
  (`~/.docker/config.json`, or a credential helper set up there), so
  pulls, stack deploys and image update checks all use it.
- Each machine's **image update check** logs in first wherever a login
  is missing, failed, or older than the last change of its entry, so a
  machine added to a group later picks its logins up by itself. Servers
  no entry applies to any more are logged out.
- The page shows per registry how many machines are logged in and which
  failed, with docker's message. *Log in again* forces a new login
  everywhere in scope (after rotating a token). Removing an entry logs
  the machines out (or over to a broader entry for the same server).
- An account limited to some machine groups manages only its groups' and
  machines' logins and sees the ones for all machines read-only, with the
  login results of its own machines only.
- Changing an entry's server needs the password again: a password is never
  sent to another server than it was given for.

Audited as `docker.registry.create` / `.edit` / `.login` / `.delete`
(never the password).

## Backups (restic)

A **backup** (`docker_backups`) backs up Docker volumes and host paths with
[restic](https://restic.net/), run in restic's own container
(`restic/restic:latest`, pulled fresh for every job) on the machine -
nothing to install
([`app/ssh/restic.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/ssh/restic.py)).

Its settings (`action.terminal`):

- **Repository**: a local path on the machine (mounted into the
  container), or one of restic's remote backends that need nothing but
  environment variables: `s3:`, `b2:`, `azure:`, `gs:`, `swift:`,
  `rest:`. `sftp:` and `rclone:` would need keys or configuration inside
  the container and are not offered. The repository is created on the
  first run if it doesn't exist.
- **Password** and **extra environment** (`KEY=value` lines, e.g.
  `AWS_ACCESS_KEY_ID=...`). Left empty on edit, both keep what is
  stored; *Remove the saved variables* (`clear_env: true` in the API)
  removes the environment.
- **Volumes** and **host paths** - at most 50 together; `/`, `/proc`,
  `/sys`, `/dev` and `/run` can't be backed up - and exclude patterns.
- **Stop the containers using the volumes** while the backup runs (a
  database's files are only consistent while it is stopped). They are
  started again when the job ends, whether it succeeded or not.
- **Retention**: keep last / daily / weekly / monthly. With one set, every
  backup run ends with `restic forget --prune`.
- **Run on schedule**: off leaves it out of the scheduled backup tasks;
  it can still be run by hand.
- **Commands around the backup** (0.126.0+): a container and a command
  to run in it *before* the backup (with `docker exec ... sh -c`, before
  any container is stopped) - e.g. `pg_dumpall -U postgres -f
  /var/lib/postgresql/data/dump.sql` - and one *after* it, once the
  stopped containers run again, whether the backup worked or not (it also
  runs when the backup fails part-way). A failing *before* command stops
  the backup (nothing is backed up); a failing *after* command is shown on
  the job. Put the dump in a volume or path the backup covers. Each
  command is at most 4,000 characters. The commands are shown only to
  `action.terminal` (they may carry a password).
- **Show every snapshot in the repository** (0.120.0+): the snapshot
  list shows all snapshots, not only the ones this backup made - for a
  repository that already has backups (another machine's, an old
  install's, or restic run by hand), so they can be restored here.

Each volume is mounted read-only at `/backup/volumes/<name>` and each host
path at `/backup/paths/<path>`; snapshots are tagged `debcontrol` and
`dc-<backup id>` and recorded under the machine's name as host.

| Button | Permission | Does |
|---|---|---|
| Back up now | `action.updates` | `restic backup` (+ forget/prune with a retention) |
| Check repository | `action.updates` | `restic check`, optionally reading 10 % of the data |
| Test restore | `action.updates` | restores the newest snapshot into a temporary volume and verifies it - see below |
| Prune | `action.updates` | `restic forget --prune` to the retention (needs one) |
| Snapshots | `machine.view` | the backup's snapshots, read live from the repository |
| Restore | `action.terminal` | restores a snapshot - see below |

**Restoring** puts a snapshot back where it came from: pick the snapshot
and which of the backup's volumes and paths, and type the machine's name
(it overwrites live data). The containers using those volumes are always
stopped first and started again afterwards. Files created since the
snapshot stay unless *Also delete files that weren't in the snapshot* is
ticked. This is offered for snapshots this backup made.

**Restore into...** (0.120.0+, `action.terminal`) works for any snapshot
in the repository: pick a path inside the snapshot (`/` for all of it;
the form suggests the snapshot's own paths, e.g.
`/backup/volumes/<name>` for a volume debcontrol backed up) and a target
- a Docker volume of this machine (created if it doesn't exist) or a
host directory (the same rules as a backup's host paths) - then type the
machine's name. The containers using the target volume are stopped
first and started again afterwards; *Also delete files that weren't in
the snapshot* works the same. Audited as `machine.docker.backup.restore`.

**Test restore** (0.126.0+) proves a backup can be brought back: the
backup's newest snapshot is restored with `restic restore --verify` (every
restored file is read back and compared with the repository) into a new
temporary volume `debcontrol-verify-<id>`, which is removed however the
job ends. Nothing the containers use is touched; the machine needs room
for one more copy of the backup while it runs. The result - files and
bytes restored out of how many the snapshot holds - is shown on the
backup (`DockerBackup.last_verify_*`). It fails when a file is missing or
restic reports an error, and a failed test restore fires *Docker backup
failed*. It can be scheduled (*Docker backup: test restore*). Audited as
`machine.docker.backup.verify`.

**Importing an existing repository** is two steps: create a backup with
that repository's address and password and tick *Show every snapshot in
the repository*, then restore its snapshots with *Restore into...*.

**Export / import of backup settings** (0.120.0+, `action.terminal`):
*Export all* on the Backups page, or *Export* on one backup, downloads a
JSON file (`"kind": "debcontrol.docker-backups"`) with the names,
volumes, paths, excludes, retention and switches - **never** the
password or the values of the extra environment (only their names), and
the repository only when its address carries no credentials (otherwise
just its redacted form). *Import* takes such a file (upload or paste, at
most 256 KiB and 100 backups) and opens the new-backup form filled in from one of its
backups: the password and any secrets are typed in again, and nothing
is saved until *Save*. It works across machines and debcontrol
instances.

**Deleting** a backup only forgets it in debcontrol; the repository and
its snapshots are left as they are.

The time of the last successful backup is kept on the machine
(`Machine.docker_backup_ok_at`) for the `docker.backup_age_hours`
notification condition; a failed run fires *Docker backup failed*.

## Jobs

Updates, rollbacks, stack deployments and actions, scans, clean-ups and
the backup jobs are `DockerJob`s. The **Jobs** page lists a machine's last
100 with status, who started them and when; a job's page shows its output
live.

- **One job at a time per machine.** The rest wait as *pending* and start
  in turn, so two updates never replace containers at the same time and
  an "Update all" goes container by container. The same job (kind and
  target) is never queued twice.
- **Statuses**: pending, running, succeeded, failed, **blocked** (stopped
  by the vulnerability gate, nothing changed), **skipped** (nothing to
  do, e.g. the image was already the newest) and **cancelled** (0.126.0+).
- **Live output.** A running job's page follows it: the output is saved
  every couple of seconds and the page refreshes it every 3 seconds.
- **Cancel** (0.126.0+). *Cancel job* on a job's page needs the permission
  that starts that kind of job (stack actions `action.power`; stack deploy
  and check, and backup restores, `action.terminal`; everything else
  `action.updates`). A **pending** job is cancelled at once and the
  machine's next waiting job starts. A **running** job is stopped only
  where that is safe: image scans, clean-ups, stack checks, every backup
  job (run, check, prune, restore, test restore) and a container update
  while it is still pulling. A stack deployment, a stack action and the
  recreate step of an update are never interrupted. Stopping sends
  SIGTERM to the job's own process group on the machine (jobs run under
  `setsid`, its id kept next to the job's files); every job script turns
  SIGTERM into a normal exit, so its cleanup still runs - stopped
  containers are started again, temporary volumes removed. A job whose
  current step ends before the signal arrives doesn't start its next
  step. A cancelled restore leaves the volumes partly restored; its
  confirmation says so. Audited as `machine.docker.job.cancel`.
- **Time limits**: 20 minutes for a rollback, 30 for a stack action, 45
  for an update or a stack deployment, 1 hour for a clean-up, 2 hours for
  a scan, 3 for pruning a backup, 6 for a backup check, 12 for a backup
  or a restore. A job pending for 24 hours without starting is given up.
- **Kept** for 90 days, with the last 200,000 characters of output.
- **They survive debcontrol restarting** - see
  [Architecture](Architecture#docker-jobs-detached-on-the-machine).

## debcontrol's own containers

On the machine debcontrol itself runs on, the Compose project its own
containers belong to is protected: updating, rolling back or recreating
one of its containers, deploying a stack of that name, any Compose action
on it except *start*, and restoring onto its volumes are refused - they
would stop debcontrol in the middle of the job. Update debcontrol from
**Settings → Update** instead. Starting, stopping and restarting a single
container stay possible. Such containers carry a badge on the Containers
page; a refused attempt is audited as *denied*, like a typed confirmation
that didn't match.

## Scheduled tasks

Eight actions on [Scheduling](Scheduling-and-Power#docker-actions), each
for a machine, a group or all machines (`scheduling.manage`); machines
without a confirmed host key or without Docker access are skipped:

- **Update Docker containers** (`docker_update`) - the containers set to
  update automatically, those with a newer image, or all; with each
  container's own vulnerability gate or one for all.
- **Scan Docker images** (`docker_scan`) - images in use, not yet
  scanned, or all.
- **Clean up Docker** (`docker_prune`) - stopped containers, untagged
  images, unused networks and the build cache, optionally every unused
  image or unused anonymous volumes. **Never named volumes.**
- **Docker backup** / **Check Docker backups** / **Prune Docker backups**
  (`docker_backup`, `docker_backup_check`, `docker_backup_prune`) - every
  backup marked *Run on schedule*; pruning skips those without a
  retention.
- **Docker backup: test restore** (`docker_backup_verify`, 0.126.0+) - a
  test restore of every backup marked *Run on schedule*.
- **Start / stop / restart Docker containers** (`docker_power`,
  0.132.0+) - the named containers or Compose projects (stacks), for
  example `test-web, test-db`; names a machine doesn't have are skipped.
  Needs `action.power` on top of `scheduling.manage`. debcontrol's own
  containers can only be started.

## Notifications

Eleven events ([Notifications](Notifications#events)) and three condition
fields:

| Event | Fires when | Placeholders |
|---|---|---|
| `docker.update.succeeded` | a container update finished | `{container}` |
| `docker.update.failed` | a container update failed (or was put back) | `{container}`, `{details}` |
| `docker.update.blocked` | the vulnerability gate stopped an update | `{container}`, `{details}` |
| `docker.stack.failed` | deploying a stack failed, was rolled back or was stopped by its vulnerability gate, or an action on a Compose project failed | `{stack}`, `{details}` |
| `docker.backup.failed` | a restic backup run or a test restore failed | `{backup}`, `{details}` |
| `docker.stack.drift` | a stack turned to [drift](#drift): changed on the machine outside debcontrol | `{stack}`, `{details}`: one line per finding |
| `docker.container.crashed` | a container exited with an error (any code but 0, 130, 137, 143) | `{containers}`, `{details}` |
| `docker.container.restart_loop` | a container exited 3 or more times since the previous monitoring sample | `{containers}`, `{details}` |
| `docker.container.oom` | the kernel killed a process in a container for running out of memory | `{containers}`, `{details}` |
| `docker.container.unhealthy` | a container's health check turned unhealthy | `{containers}`, `{details}` |
| `docker.container.autoheal` | [autoheal](#autoheal) restarted a container, or gave up for this hour | `{containers}`, `{details}`: e.g. `api: restarted (1 of 3 this hour)` |

The four container events come from `docker events` read with every
monitoring sample, from where the previous sample stopped by the
machine's own clock (`Machine.docker_events_since`; at most the last hour
and 200 events), so nothing is missed or sent twice. One notification per
kind and sample lists every container. The first sample after the
upgrade only records where to start - nothing from before is reported.
Exit codes 137 and 143 are what `docker stop` leaves, so stopping or
updating a container is not a crash; an OOM kill (137) is reported as
such
([`app/services/container_events.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/services/container_events.py)).

Conditions: `docker.critical_vulnerabilities`,
`docker.high_vulnerabilities` (no match before the first scan) and
`docker.backup_age_hours` (no match while the machine has no successful
backup).

## Permissions

The Docker tab adds no permission of its own; it uses the existing ones,
the same on the web pages and in the REST API
([`machines_docker_common.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/machines_docker_common.py)).

| Permission | On the Docker tab |
|---|---|
| `machine.view` | every page: containers, charts, images and scans, volumes, networks, stacks, backups and their snapshots, the host check, jobs |
| `action.power` | start / stop / restart / pause / resume a container (one or the selected ones, also across the fleet); autoheal on / off for the selected ones; restarting Docker after Docker → Settings; start / stop / restart / down a Compose project; a container's autoheal setting; the scheduled *Start / stop / restart Docker containers* (with `scheduling.manage`) |
| `action.updates` | remove the selected (stopped) containers (also across the fleet), update and roll back containers (also selected across the fleet, and *Update all with a newer image* across the fleet), change a container's memory / CPU limits and restart policy, pull / tag / remove an image, auto-update, update-policy and vulnerability-gate settings, accepting a container vulnerability (Security → Container vulnerabilities; not for an account limited to some machine groups), image scans, clean-up, deploy a stack, roll a stack back to a kept version (with `action.terminal`), up / pull & recreate a Compose project, *Check Git now*, *Check drift*, back up now, check and prune backups, test restore, cancelling the jobs these start |
| `action.terminal` + `action.updates` | moving or cloning a stack to another machine (and cancelling that job) |
| `action.terminal` | the container shell, the file browser, a stack's compose file, `.env` and directory (create, edit, delete a stack), Git sources, deploy keys and the webhook, *Check changes* and its output, a kept version's compose file, viewing and editing a project's compose files, backup settings (including the commands around a backup), their export and import, and restores; the file browser's folder upload and download; adopting a Compose project, making a stack from a `docker run` container, taking a stack's files over from the machine; Docker → Registries and Docker → Variables (an account limited to some groups: only its groups' and machines' entries) |
| `machine.manage` | *Check image updates* (as before), which also refreshes the host check |
| `settings.view` / `settings.manage` | seeing / saving Docker → Settings; with `action.terminal` writing its `daemon.json` keys to the machines (one machine's Host page: `action.terminal`) |
| `scheduling.manage` | the scheduled Docker tasks |

`action.terminal` is the line for anything that decides *what* runs or
*what* is read and written on the machine: a compose file can mount any
host path into a container, and a restore overwrites data.

## Security notes

- **No Docker socket in debcontrol.** debcontrol's own containers never
  mount `/var/run/docker.sock`. Everything goes over SSH to the machine's
  own `docker` CLI - plain `docker` for an account in the `docker` group,
  or `sudo -n docker` through the grant onboarding adds (root-equivalent,
  like the `apt-get` grant; see
  [Machine Requirements](Machine-Requirements)).
- **Names are validated, then quoted.** Every container, image, volume,
  network and project name is checked against what Docker accepts before
  it reaches a command line, and shell-quoted on top of that; nothing
  starting with `-` reaches docker as a name.
- **Helper containers.** Scans, backups, Git, recreating a container and
  browsing a volume use throwaway containers (`aquasec/trivy`,
  `anchore/grype`, `restic/restic`, `alpine/git`, `curlimages/curl`,
  `busybox`, all `:latest` from Docker Hub), removed when they end and
  labelled `io.debcontrol.helper=1`. The machine needs to reach Docker
  Hub for those features.
- **Secrets.** Git tokens, SSH deploy keys, `.env` files (also of kept versions), restic repository addresses,
  passwords and extra environment are encrypted at rest
  (`encrypt_secret`) and never shown again in full - a backup's
  repository only with credentials redacted; leaving a password or token
  field empty on edit keeps the stored one. Webhook tokens are stored only
  as their SHA-256. A job's script, which can carry those secrets, is
  sent on SSH standard input and kept in a mode-600 file of the job -
  never on a command line, which every user of the machine could see in
  `ps`; restic and git get theirs from a mode-600 env file that is removed
  again, and a deploy key goes into a mode-700 temporary directory mounted
  into the git helper. A pinned repository host key makes ssh refuse a
  different one (`StrictHostKeyChecking=yes`).
- **Registry logins and shared secrets** (0.131.0+): a registry password
  reaches `docker login` on standard input only; a shared secret reaches
  only the stacks that pick it, and only through the `.env` debcontrol
  writes (readable by debcontrol's account on that machine). Both need
  `action.terminal`, which already lets one read a stack's `.env`.
- **Typed confirmations**: removing unused named volumes and restoring a
  backup need the machine's name; deleting a stack with its volumes needs
  the stack's name. A wrong name is audited as a refusal.
- **Endpoint checks from labels** run from the container's own machine,
  never from the debcontrol server, so a label can't make the server
  request an address of its choosing.
- **Autoheal** only restarts (never recreates or removes), is capped per
  hour and skips debcontrol's own containers.
- **Moving a stack** (0.133.0+) streams the data through debcontrol, so
  no machine gets a key to another. The names and paths taken from the
  source are validated and quoted before they reach a command on either
  machine, and the copy is unpacked inside a throwaway container that
  only sees the target volume or the stack's directory.
- Every action is CSRF-protected and audited (below).

## Audit log

| Code | When |
|---|---|
| `machine.container.start` / `.stop` / `.restart` / `.pause` / `.unpause` / `.remove` | a container started, stopped, restarted, paused, resumed, removed (one entry per container, also for the selected ones; refused for debcontrol's own) |
| `docker.settings.update` | Docker → Settings saved (`changed`: which settings) |
| `docker.settings.apply` | *Write to machines* (`count`) |
| `machine.docker.daemon.apply` / `.restart` | a *Write daemon.json* / *Docker restart* job queued for a machine |
| `machine.container.shell.open` / `.close` | a shell inside a container |
| `machine.container.resources` | a container's memory / CPU limits or restart policy changed (or refused for debcontrol's own) |
| `machine.docker.container.autoheal` | autoheal restarted an unhealthy container (`result: restarted`) or gave up for this hour (`gave_up`, outcome failure) |
| `machine.docker.container.autoheal_settings` | a container's autoheal switched on or off, or its limit changed |
| `machine.docker.image.pull` / `.tag` / `.remove` | an image pull started, an image tagged or removed |
| `machine.docker.check_images` | *Check image updates* |
| `machine.docker.container.update` | an update started (or refused for debcontrol's own container) |
| `machine.docker.container.rollback` | a rollback started (or refused) |
| `machine.docker.container.settings` | auto-update / update policy / gate settings changed |
| `docker.vulnerability.accept` / `.revoke` | a container vulnerability accepted (or extended) until a date, or the acceptance revoked |
| `machine.docker.images.scan` | a scan started |
| `machine.docker.prune` | a clean-up started (or refused: name not typed) |
| `machine.docker.stack.create` / `.edit` / `.delete` | a stack created, changed, deleted |
| `machine.docker.stack.deploy` | a deployment started |
| `machine.docker.stack.check` | *Check changes* started |
| `machine.docker.stack.rollback` | a stack rolled back to a kept version (and its deployment started) |
| `machine.docker.stack.action` | an action on a Compose project started (or refused) |
| `machine.docker.project.compose_edit` | a project's compose file saved (or refused) |
| `machine.docker.stack.sync` | *Check Git now* |
| `machine.docker.stack.webhook` | a webhook created, replaced or removed |
| `machine.docker.stack.webhook_deploy` | a webhook call started a deployment |
| `machine.docker.backup.create` / `.edit` / `.delete` | a backup's settings created, changed, deleted |
| `machine.docker.backup.run` / `.check` / `.forget` / `.verify` | back up, check, prune, test restore started |
| `machine.docker.backup.restore` | a restore, in place or into a volume or directory, started (or refused) |
| `machine.docker.file.download` / `.write` / `.mkdir` / `.delete` | the file browser (a folder download carries `archive`, a refused save `conflict`, a multi-file upload `files` and the first 50 names) |
| `machine.docker.project.adopt` | a Compose project adopted as a stack (or refused, with `reason`) |
| `machine.docker.stack.import` | a stack's files taken over from the machine |
| `machine.docker.stack.transfer` | a stack's move or clone to another machine started (or refused for debcontrol's own) |
| `docker.registry.create` / `.edit` / `.login` / `.delete` | a registry login added, changed, logged in again everywhere, removed |
| `docker.variable.create` / `.edit` / `.delete` | a shared variable added, changed, removed |
| `machine.docker.job.cancel` | a job cancelled (`was`: `cancelled` for a waiting one, `requested` for a running one) |

A scheduled run is recorded by the scheduler, like every other scheduled
action. How a job ended is on the Jobs page and in the notifications, not
in the audit log.

## REST API

`/api/v1/machines/{machine_id}/docker/...`
([`api_v1_docker.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/api_v1_docker.py))
mirrors the tab with the same permissions, service calls and audit codes.
The full list is on [REST API](REST-API#docker).

- Fleet (0.130.0+): `GET /api/v1/docker/containers` takes the page's
  filters (`q`, `state`, `group`, `update`, `vulns`, `stack`, `sort`,
  `desc`, `page`) and answers the rows with a `key`
  (`<machine id>/<container>`); `POST /api/v1/docker/containers/bulk`
  `{action: start|stop|restart|pause|unpause|update|scan|remove|autoheal_on|autoheal_off,
  containers: [key, ...]}` answers `done`, per-machine `errors` and the
  `scan_jobs` started; `POST /api/v1/docker/containers/update-all`
  (0.134.0+, `action.updates`) answers `{ok, queued, errors}`. A
  machine's own `POST .../containers/bulk` takes the same actions.
- The other fleet tabs (0.136.0+,
  [`api_v1_docker_fleet_lists.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/api_v1_docker_fleet_lists.py)):
  `GET /api/v1/docker/{stacks|images|volumes|networks|backups|hosts|jobs}`
  (`q`, `group`, `show`, `page`) answer the rows - each with `key`
  (`<machine id>/<item_id>`), `machine_id`, `machine_name`, `group`,
  `item_id`, `own` and the row's fields - plus `total`, `pages`,
  `machines`, `truncated`, `oldest_read` and `never_read`;
  `POST /api/v1/docker/{stacks|images|backups|hosts}/bulk`
  `{action, items: [key, ...]}` (the actions in the table above, same
  permissions) answers `{ok, done, skipped, errors, jobs}`;
  `POST /api/v1/docker/prune` `{containers, images, all_images, networks,
  volumes, build_cache, group}` (`action.updates`, never named volumes)
  and `POST /api/v1/docker/refresh` `{group}` (`{queued, machines}`).
- Docker → Settings (0.134.0+,
  [`api_v1_docker_settings.py`](https://github.com/sparkycz1/debcontrol/blob/main/app/web/routes/api_v1_docker_settings.py)):
  `GET|PUT /api/v1/docker/settings` (`{daemon: {log_driver, log_max_size,
  log_max_file, live_restore, address_pools, registry_mirrors, dns,
  no_new_privileges, builder_keep_storage}, group_ids, defaults:
  {update_policy, vulnerability_gate, autoheal}}`; a field left out stops
  being managed; 422 `{field, error}` for a bad value),
  `GET /api/v1/docker/settings/machines`, `POST /api/v1/docker/settings/apply`
  and `/restart` (`{queued, jobs}`), and per machine
  `POST /api/v1/machines/{id}/docker/daemon/apply` / `/restart` (`{job}`;
  409 when not in scope, already queued, or - for a restart - the
  machine debcontrol runs on).
- Images (0.130.0+): `GET .../images/{image_id}` (details and layers),
  `POST .../images/pull` `{ref}` (202, a job), `POST .../images/tag`
  `{image, tag}`, `POST .../images/remove` `{image}` (502 with Docker's
  answer when it refuses).
- `POST .../containers/{name}/resources` (0.130.0+) `{memory, cpus,
  restart_policy, max_retries}` (each optional; memory as `512m` or
  bytes) answers what changed; 409 for debcontrol's own container.
- Autoheal (0.132.0+): `PUT .../containers/{name}/autoheal` `{enabled,
  max_per_hour}` (`action.power`; 1-10); the container list carries
  `autoheal` (bool), a container's `GET` an `autoheal` object (`enabled`,
  `max_per_hour`, `restarts_last_hour`, `gave_up_at`).
- `GET .../docker/host` (0.132.0+) answers `{"host_check": ...}` - the
  stored check (`at`, `ok`, `error`, `facts`, `findings`), `null` before
  the first one - and, since 0.134.0, `daemon_settings` (`in_scope`,
  `configured`, `checked`, `differences`, `restart_pending`,
  `applied_at`, `error`).
- Endpoint checks from labels (0.132.0+): the setting is
  `docker_endpoint_checks` in `PATCH /api/v1/settings`; such checks carry
  `auto_key` in `/api/v1/checks`.
- Registries and variables (0.131.0+): `GET|POST /api/v1/docker/registries`,
  `GET|PUT|DELETE /api/v1/docker/registries/{id}`,
  `POST /api/v1/docker/registries/{id}/login`; `GET|POST
  /api/v1/docker/variables`, `GET|PUT|DELETE /api/v1/docker/variables/{id}`.
  `scope` is `all`, `group:<id>` or `machine:<id>`; a password or secret
  value omitted on `PUT` is kept and never returned (a secret's `value`
  is `null`). Registry answers carry `logins` per machine and
  `machines_queued`.
- SBOM (0.133.0+): `GET .../images/{image_id}/sbom` returns CycloneDX
  1.6 JSON (404 before the first scan); `GET .../images/{image_id}` adds
  `packages` (count per type). `GET /api/v1/machines/package-search`
  adds `images` and `images_truncated`; `pkg_source=docker` returns only
  those.
- Move / clone (0.133.0+): `POST .../stacks/{id}/transfer`
  `{target_machine_id, mode: copy|move, data}` (`action.terminal` +
  `action.updates`) answers 202 with the job (on the target), `stack_id`
  and `machine_id`; 404 for a target the token can't use, 409 when the
  target already has a stack of that name or a job of the stack runs.
- Taking over (0.131.0+): `POST .../projects/{project}/adopt` (201, the
  stack; 422 with the reasons as i18n keys), `GET
  .../containers/{name}/compose` (`compose`, `env`, `warnings`,
  `replace_container` - create the stack with these on `POST
  .../stacks`), `POST .../stacks/{id}/drift` (`status`, `details`,
  `summary`; 400 before the first deploy), `POST .../stacks/{id}/import`.
- Stack fields (0.131.0+): `shared_variables` (names), `drift_check`,
  `replace_container` (on create); reads add `shared_variables_missing`,
  `drift_status`, `drift_details`, `drift_summary` and
  `drift_checked_at`.
- Long operations answer **202** with `{"job": {...}}`; follow it with
  `GET .../docker/jobs/{job_id}` (which includes the output). **409**
  when the same job is already waiting or running, or the target is
  debcontrol's own.
- Typed confirmations become `confirm`: the machine's name for
  `POST .../prune` with `all_volumes` and for `POST .../backups/{id}/restore`
  and `.../restore-to` (`{snapshot, source, volume | path, delete}`);
  `DELETE .../stacks/{id}?remove_volumes=true&confirm=<stack name>`.
- Stack fields (0.124.0+): `git_compose_overrides` (list), `git_ssh_key`
  (`"generate"`, a pasted private key, `""` to remove, omitted to keep;
  only `git_ssh_public_key` ever comes back), `git_known_hosts` (`""`
  forgets the pinned key), `keep_history`, `auto_rollback`,
  `vulnerability_gate` (`off` | `critical` | `high` | `worse`).
- `POST .../stacks/{id}/check` (`action.terminal`) queues the check;
  `GET .../stacks/{id}/versions` lists the kept versions
  (`machine.view`); `GET .../stacks/{id}/versions/{version_id}` adds the
  compose file and `diff` (`action.terminal`);
  `POST .../stacks/{id}/versions/{version_id}/rollback`
  (`action.terminal` + `action.updates`) restores and deploys it (202).
  A stack check's job output is returned only to `action.terminal`.
- Jobs (0.126.0+): `POST .../jobs/{job_id}/cancel` answers
  `{"outcome": "cancelled" | "requested", "job": {...}}`, or **409** when
  the job can't be cancelled; every job carries `cancel_requested_by`,
  `cancel_requested_at` and `cancellable`.
- Backups (0.126.0+): `hook_container`, `pre_command`, `post_command` on
  create/save (omitted keeps them); reads return `hooks_set` and the
  commands only to `action.terminal`, plus `last_verify_at`,
  `last_verify_status` and `last_verify_details`.
  `POST .../backups/{id}/verify` starts a test restore (202).
- Files (0.126.0+): `GET .../files/content` returns `sha256`;
  `PUT .../files/content` takes `expect_sha256` (**409** when the file
  changed since); `POST .../files/upload`
  `{path, files: [{path, content_b64}]}` (relative paths, up to 1,000
  files, 25 MiB); `GET .../files/archive?path=` returns the folder as
  `application/gzip`.
- Secrets are write-only: a stack's Git token and deploy key and a backup's password,
  repository and environment never come back (`has_git_token`; the
  repository only redacted). A stack's compose file and `.env` are
  returned only to `action.terminal`. A webhook URL is in the answer of
  `POST .../stacks/{id}/webhook` only.
- `POST .../stacks` and `PUT .../stacks/{id}` with `"deploy": true` also
  deploy, which needs `action.updates` as well; without it (or without a
  confirmed host key) the request is refused before anything is saved.
- `PUT .../projects/{project}/compose` takes `{path, content, up}`; a
  failed `docker compose config` answers 422 with the error, the old
  file put back. A stack's `directory` is set on `POST .../stacks` only.
- `GET .../docker` (the containers page) adds to each container its
  `row_state` (the tile it counts under), `web_links` (`url`, `label`,
  `kind`: `custom`, `proxy` or `port`) and `image_links`
  (`registry_url`, `source_url`, `releases_url`), and the tile totals in
  `state_counts`.
- `POST .../containers/bulk` takes `{"action": "start" | "stop" |
  "restart" | "remove", "containers": [...]}` (up to 100) and answers
  `{containers, skipped, output}`; start/stop/restart need
  `action.power`, remove `action.updates`; 409 when every container
  asked for is debcontrol's own, 502 with docker's message when it
  refused (removing a running container). Updating the selected
  containers is `POST .../update`; scanning their images is
  `POST .../images/scan` with `{"refs": ["nginx:1.27", ...]}` (resolved
  to image ids on the machine when the job runs).
- `GET .../networks/{name}` is the network's page; `GET .../backups/export`
  and `.../backups/{id}/export` the export file. Importing has no
  endpoint of its own: it is `POST .../backups` with the file's fields
  and the password.
- Files travel base64-encoded (`GET`/`PUT .../files/content`); too large
  is 413.
- **Web-only**: the container shell - an interactive WebSocket, like the
  machine terminal.
