# 🔐 Checks and Status Page

*Watching services from the outside: HTTP, TLS, ping, TCP and DNS checks run by the debcontrol server or by a managed machine, their history and monthly SLA report, and the public status page for people without an account.*

## In practice

- **Checks -> Add check**: an HTTP or TLS address, a host to ping, a TCP
  port or a DNS name. It runs from the debcontrol server, or from a
  managed machine you pick when the target is only reachable from inside.
- A check that fails **twice in a row** fires the *Endpoint check failing*
  event; a certificate close to expiry fires its own. Send them somewhere
  with a [notification rule](Notifications).
- **Checks -> SLA** is the monthly availability report, also for machines.
- **Checks -> Status page** publishes chosen checks and machines at an
  unguessable link for people without an account.

## Endpoint checks

**Checks** (`/checks`; `machine.view` to see, `machine.manage` to change or
*Run now*) run from the debcontrol server, independent of machines:

- **HTTP** — GET with redirects; up when the status matches (or < 400) and
  the optional *must contain* / *must not contain* / JSON path assertions
  hold (first 1 MB of the body). https also reports certificate expiry.
- **TLS** — handshake and certificate expiry (verification optional).
- **Ping** (unprivileged ICMP socket), **TCP** (`host:port`), **DNS**
  (`name` or `name@resolver`, optionally an expected address).
- Optional **maximum response time**.

Beat enqueues due checks every minute (interval 30 s–1 day). Each probe is
stored; a check's page shows uptime, average/p95 latency and charts
(`GET /api/v1/checks/{id}/history`). Notifications: `endpoint.down` after 2
consecutive failures, `endpoint.recovered`, `endpoint.cert_expiring`.

**SLA report** (`/checks/sla`, CSV, `GET /api/v1/checks/sla?month=YYYY-MM`):
per check and per visible machine — availability %, estimated downtime,
outages and whether the optional SLA target was met.

REST: `GET/POST /api/v1/checks`, `PUT/DELETE /api/v1/checks/{id}`,
`POST /api/v1/checks/{id}/run`.

### Status page

**Checks -> Status page** (`app.services.status_page`; `machine.manage`)
publishes whether chosen checks and machines are up, for people without
an account. Off by default.

- **Address**: `/status/<token>` (HTML, refreshes every minute) and
  `/status/<token>.json`. The token is 32 random bytes, kept in
  `AppSettings.status_page_token`, compared in constant time and
  replaceable at any time; a wrong link and a page that is off give the
  same 404.
- **Content**: a title and, per chosen item, its name, its state now
  (`EndpointCheck.last_ok` / `Machine.is_reachable`) and the share of the
  last 30 days it was up (one grouped query each over the check results
  and the reachability samples). Nothing else - no address, target, error
  text or version.
- **The one public page.** `/status/` is in the auth middleware's public
  prefixes *and* exempt from the network allowlist, deliberately: a
  status page that the allowlist hides is not one. In exchange it is
  read-only, takes no input but the token, is `noindex` and `no-store`,
  and is rebuilt at most every 30 s (`status_page.cached`).
- Audited as `status_page.update`. REST: `GET`/`PUT /api/v1/status-page`.

### Running a check from a managed machine

A check normally runs from the debcontrol server. With **Run from** set
to a machine (`EndpointCheck.source_machine_id`, 0.96.0) it runs on that
machine instead — for what only it can reach: a service on an internal
network, a port behind a firewall, an internal resolver's answer.

- One shell command over the machine's ordinary SSH connection
  (`app.services.remote_probes`): `curl` for HTTP, `openssl s_client` for
  TLS, `ping`, bash's `/dev/tcp` for TCP, `getent ahosts` or `dig @server`
  for DNS. Nothing is installed, no root is needed. The command prints
  its own exit status and elapsed time, so latency is what the machine
  measured, without the SSH round trip.
- The output is parsed back into the same `ProbeResult` the server-side
  probes return, so assertions, the latency limit, notifications,
  history and the SLA report are shared.
- An unreachable source machine, or a missing tool, is a failed probe
  with a message saying so.
- An HTTP check run from a machine reports no certificate expiry (a TLS
  check does).
- The target is validated when the check is saved and quoted in the
  command. A check can only be pointed at a machine the account can
  see; deleting the machine deletes the checks that ran from it.
