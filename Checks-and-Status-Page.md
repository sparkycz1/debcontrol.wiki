# 🔐 Checks and Status Page

*Watching services from the outside: HTTP, TLS, ping, TCP, DNS, SMTP and SSH checks run by the debcontrol server or by a managed machine, push (heartbeat) checks for your own scripts, the end of domain registrations, their history and monthly SLA report, and the public status page for people without an account.*

## In practice

- **Checks -> Add check**: an HTTP or TLS address, a host to ping, a TCP
  port, a DNS name, a mail server (SMTP) or an SSH server. It runs from
  the debcontrol server, or from a managed machine you pick when the
  target is only reachable from inside.
- A **push** check watches a job instead: your backup script or cron job
  calls the check's address when it finishes, and the check fails when the
  call doesn't come in time.
- A check that fails **twice in a row** fires the *Endpoint check failing*
  event; a certificate close to expiry fires its own. Send them somewhere
  with a [notification rule](Notifications).
- **Checks -> SLA** is the monthly availability report, also for machines.
- **Checks -> Status page** publishes chosen checks and machines at an
  unguessable link for people without an account — optionally with their
  response times, a bar per day of the last 30 days, and a notice such as
  planned maintenance.

| Endpoint checks | The public status page |
|---|---|
| ![Endpoint checks](images/checks.png) | ![Status page](images/status-page.png) |

## Endpoint checks

Each row of the list has a bar for every one of the last 30 days (0.166.0+,
UTC, the colors of the public status page; hover for the percentage), also
as `GET /api/v1/checks/uptime`. Run now, edit and delete are in the row's
**⋯** menu; on a phone each check is a card. The days come from the daily
aggregate with TimescaleDB; without it the finished days are counted once a
day and kept in memory (`app.services.endpoint_uptime`).

**Checks** (`/checks`; `machine.view` to see, `machine.manage` to change or
*Run now*) run from the debcontrol server, independent of machines:

- **HTTP** — GET with redirects; up when the status matches (or < 400) and
  the optional *must contain* / *must not contain* / JSON path assertions
  hold (first 1 MB of the body). https also reports certificate expiry.
- **TLS** — handshake and certificate expiry (verification optional).
- **Ping** (unprivileged ICMP socket), **TCP** (`host:port`), **DNS**
  (`name` or `name@resolver`, optionally an expected address).
- **SMTP** (0.113.0; `host[:port]`, 25 by default) — the greeting and
  `EHLO` must be answered (2xx); when the server offers `STARTTLS` it is
  used and the certificate's expiry is watched like a TLS check's. Port
  465 is TLS from the first byte. Nothing beyond `EHLO`, `STARTTLS` and
  `QUIT` is sent, so no mail is ever submitted.
- **SSH** (0.113.0; `host[:port]`, 22 by default) — the server's
  identification line (`SSH-2.0-…`) must arrive, which catches an sshd
  that accepts TCP connections but hangs; *must contain* checks the
  banner (`OpenSSH_9`). No authentication is attempted.
- **Domain** (0.168.0+; `example.com`, without www) — when the
  registration ends, asked from the registry over RDAP once a day. Some
  registries, such as those of .eu and .de, don't publish it: type the date
  into the check. It fails when the registration has run out or the domain
  is not registered, and tells you at once instead of after two failures.
  While the registry can't be asked, the date known from last time counts.
  debcontrol needs outbound HTTPS to `data.iana.org` and the registry; it
  sends the domain's name and nothing else. Always runs from the server.
- **Push** (heartbeat) — see below.
- Optional **maximum response time**.

Beat enqueues due checks every minute (interval 30 s–1 day). Each probe is
stored; a check's page shows uptime, average/p95 latency and charts
(`GET /api/v1/checks/{id}/history`). Uptime, failure count, average latency
and the latest failures count every probe in the range; a range with more
than 20,000 probes draws its charts and p95 from every n-th probe, evenly
across the whole range (see [Monitoring](Monitoring#samples-charts-and-history)).
Notifications: `endpoint.down` after 2
consecutive failures, `endpoint.recovered`, `endpoint.cert_expiring`,
`endpoint.domain_expiring`. The last two come once per certificate or
registration period, the set number of days ahead.

Changing a check's type or target asks the new one right away (0.168.0+).

**SLA report** (`/checks/sla`, CSV, `GET /api/v1/checks/sla?month=YYYY-MM`):
per check and per visible machine — availability %, estimated downtime,
outages and whether the optional SLA target was met.

REST: `GET/POST /api/v1/checks`, `PUT/DELETE /api/v1/checks/{id}`,
`POST /api/v1/checks/{id}/run`, `POST /api/v1/checks/{id}/push-token`.

### Push (heartbeat) checks

The one kind nothing probes. Something else calls the check's
own address at least every *Check every* seconds:

```sh
curl -fsS -m 10 --retry 3 https://debcontrol.example/push/<token>
curl -fsS -m 10 "https://debcontrol.example/push/<token>?status=down&msg=disk+full"
```

- **Address**: `/push/<token>`, GET or POST; `?status=down` (also `fail`,
  `error`, `0`) with an optional `msg` (200 characters) reports a failure.
  The token (`EndpointCheck.push_token`, 24 random bytes, unique) is
  created with the check, shown on the check's page to `machine.manage`
  only, returned by the API as `push_path` only from create, update and
  `POST /api/v1/checks/{id}/push-token` (which replaces it, audited as
  `endpoint_check.push_token.rotate`), and dropped when the check stops
  being a push check.
- **Public, like the status page**: `/push/` is in the auth middleware's
  public prefixes and exempt from the network allowlist, because cron
  jobs call it from wherever they run. All a call can do is report that
  one check up or down; an unknown token, a disabled check and a check of
  another kind give the same 404, and the answer is just `OK`.
- **Recording**: the route only enqueues `receive_endpoint_push`, which
  stores the heartbeat like a probe result (history, SLA, notifications),
  so a slow notification channel never holds up the caller. Heartbeats
  with the same verdict less than 10 s apart are accepted but not
  recorded again.
- **Missed heartbeat**: overdue after the interval plus a tenth of it (at
  least 60 s), counted from the last heartbeat or from when the check was
  created (`endpoint_checks.push_overdue`). The minute sweep then records
  a failure, once per interval while it stays overdue. One missed or
  failed heartbeat is already `endpoint.down` (`failures_before_down`):
  the job either ran or it didn't.
- Push and SMTP checks always run from the debcontrol server (the schema
  refuses a source machine).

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
  text or version - unless one of the options below is on.
- **Options** (0.113.0, all off after an upgrade, so an existing page
  looks the same):
  - *Notice* (`status_page_message`, 500 characters) — text at the top,
    e.g. planned maintenance.
  - *Response times* (`status_page_show_latency`) — per item the latest
    response time (only while it is up) and the average of the successful
    probes over 24 hours: a check's probe latency, a machine's SSH
    connect time from the reachability samples. JSON: `latency_ms`,
    `avg_latency_ms_24h`.
  - *Daily history* (`status_page_show_history`) — a bar per UTC day of
    the last 30 days, coloured by that day's availability (≥ 99.5 %,
    ≥ 95 %, below, no data), with the exact value on hover. One grouped
    query per table, by item and `date(checked_at)`. JSON: `days`.
- **The one public page.** `/status/` is in the auth middleware's public
  prefixes *and* exempt from the network allowlist, deliberately: a
  status page that the allowlist hides is not one. In exchange it is
  read-only, takes no input but the token, is `noindex` and `no-store`,
  and is rebuilt at most every 30 s (`status_page.cached`).
- Audited as `status_page.update`. REST: `GET`/`PUT /api/v1/status-page`
  (also `message`, `show_latency`, `show_history`).

### Running a check from a managed machine

A check normally runs from the debcontrol server. With **Run from** set
to a machine (`EndpointCheck.source_machine_id`, 0.96.0) it runs on that
machine instead — for what only it can reach: a service on an internal
network, a port behind a firewall, an internal resolver's answer.

- One shell command over the machine's ordinary SSH connection
  (`app.services.remote_probes`): `curl` for HTTP, `openssl s_client` for
  TLS, `ping`, bash's `/dev/tcp` for TCP and SSH (reading the banner
  line), `getent ahosts` or `dig @server` for DNS. SMTP and push checks
  can't run from a machine. Nothing is installed, no root is needed. The command prints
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
- **Automatic checks** (0.132.0+): with Settings → Checks & retention →
  *Endpoint checks for container web links* on, debcontrol creates and
  removes HTTP checks for the web links of running Docker containers,
  each run from the container's machine. They carry an *auto* badge;
  see [Docker](Docker#endpoint-checks-for-container-web-links).
