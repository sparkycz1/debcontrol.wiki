# 📝 Audit Log

*Who did what, with what outcome, when — tamper-evident, exportable and
optionally forwarded to a SIEM. Also the Dashboard's daily trend snapshot.*

## In practice

- **Administration → Audit log** lists who did what, from where, and
  whether it worked or was refused. Filter, save the filter as a view,
  export CSV or JSON.
- **Settings → Security → Verify** walks the hash chain: an edited or
  deleted entry breaks it.
- **Terminal recordings** (if turned on) replay a browser terminal
  session exactly as it appeared on screen.
- **Forward to a SIEM** over syslog, so a copy lives outside debcontrol.

> [!NOTE]
> The log records what *people and schedules* did, and every safeguard
> that stopped them. Routine background sweeps are left out on purpose,
> so the log stays readable.

### 📝 Audit log: who, what, outcome, when

**Audit** (`audit.view`, not scoped by machine group) records every
human- or schedule-initiated change and every safeguard that refused one
(wrong typed confirmation, unpinned host key, CSRF rejection, bad
self-registration token, failed or locked-out login), with the actor,
source IP and time.

- `actor` is a username, or a fixed label for automatic runs ("scheduler
  (automatic)", "retention policy (automatic)"); empty only before login.
- `app.audit.log_event()` is the only write path, called **after** the
  action's own commit, so a logging failure can never undo the action.
- Targets are stored as `target_type`/`target_id` plus a `target_label`
  snapshot — not a foreign key, since things get renamed and deleted.
- **Repeated refusals from one address are merged** (0.165.0+,
  `app.audit_repeats`). Failures before sign-in need no account, so anyone
  could fill the log with them. Per address (an IPv6 /64 counts as one) and
  action, the first 30 in 5 minutes are listed one by one, then only the
  50th, 100th, 200th, 500th and so on, each with the count so far
  (`details.repeated`). 30 is also the sign-in limit, so every password
  really tried is listed. Without Redis everything is written.
- **Unattended periodic sweeps aren't logged** (reachability, facts,
  update checks, config drift) — only what people and schedules did.
- `summary` is stored in **English** (exports, syslog and the API carry it
  as-is); the pages show other languages the translated
  `audit.action_label.<code>`, with the English text on hover.

### 🌍 GeoIP

Optional (**Settings → Integrations → GeoIP**): a public source IP is
resolved to country/city once, at write time, and shown next to the IP
and in exports. You supply the download URL for a MaxMind-format database
(e.g. a GeoLite2 permalink, stored encrypted); it's refreshed on your
chosen interval or with *Download now*. Private addresses are never
looked up, and geo fields are not part of the hash chain.

### Hash chain: what it guarantees

Each entry stores `sequence`, `prev_hash` and `entry_hash` — SHA-256 over
its canonical fields plus the previous hash — so editing or deleting an
entry breaks the chain; the newest hash is also kept in
`AuditChainState`, so deleting the latest entries is caught too. Writes
are serialized with `SELECT … FOR UPDATE` on that row. **Verify** on
Settings → Security (or `POST /api/v1/audit/verify`) walks the chain and
is itself audited. It detects corruption and casual tampering, not a
database superuser who recomputes the chain. Entries from before the
chain existed are skipped. Each retention purge records
the number of the first entry it kept (`first_kept_sequence` in its own
entry); a log that starts anywhere else was shortened by somebody else and
is reported. The log
is read in batches, and so are the CSV/JSON exports, so a log of hundreds
of thousands of entries neither fills memory nor holds up other pages.

A summary, actor or target longer than its column is shortened (`…`) and
characters PostgreSQL can't store are replaced: an overlong user name can't
keep a failed sign-in out of the log.

### Audit log retention

**Settings → Security → Audit log retention** (default 90 days, empty =
forever); a daily job removes only the oldest entries, so the remaining
chain still verifies. The purge is itself audited (`audit_log.purge`).

### 📊 Dashboard trends

One `FleetSnapshot` row per day (02:00 UTC) of the same counts the
Dashboard shows live (both use `compute_fleet_stats`), kept for
`dashboard_trends_retention_days` (default 90). The chart appears once
two snapshots exist; `GET /api/v1/dashboard/trends` returns the series.

### Terminal recordings

**Audit → Terminal recordings** replays what a browser terminal session
printed, when recording is turned on in Settings. Recordings are not part
of the hash chain and have their own retention; who watched which one is
an ordinary audit entry. Details:
[Recording terminal sessions](Terminal-Logs-and-Runbooks#recording-terminal-sessions).

### What an entry was about

A translated label says what kind of thing happened ("Guest restarted"),
not to what. Where the details are not listed next to it — the Dashboard's
recent activity and a machine's History — the label is followed by the
subject taken from the entry's details (`app.services.audit_subject`): a
guest id, a package, a container, a file… values only, so it reads the
same in every language. English shows the stored summary, which already
names it.

### Export and syslog

- **Export**: `GET /audit/export?format=csv|json` with the page's filters
  (including an exact `target_type` + `target_id`, used by "audit history
  for this machine"); formula-like cells are neutralized in CSV; each
  export is audited. REST: `GET /api/v1/audit`, `/api/v1/audit/export`.
- **Syslog**: every entry is mirrored right after its commit over UDP, TCP
  or TLS (TLS 1.2 or newer, certificate verified; RFC 5424, JSON message) — best effort, so an unreachable SIEM
  never blocks the audited action. Configured in Settings → Integrations
  (web-only).
