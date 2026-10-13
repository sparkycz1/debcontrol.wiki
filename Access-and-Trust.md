# 🔑 Access and Trust

*How debcontrol is allowed onto a machine and what it keeps about it: pinned SSH host keys, the one shared SSH identity, secrets at rest, self-registration and the readiness check. The step-by-step of confirming a fingerprint is on [SSH Host Key Verification](SSH-Host-Key-Verification); what a machine needs beforehand is on [Machine Requirements](Machine-Requirements).*

## In practice

- **Adding a machine**: Machines -> Add machine. Nothing connects until you
  have compared the fingerprint debcontrol shows with the machine's own and
  confirmed it on the machine's Overview.
- **One key for everything**: Settings shows debcontrol's public SSH key.
  Put it into `authorized_keys` of the account debcontrol uses on each
  machine, or let *Run initial setup* on the machine's Settings tab do it.
- **Rotating the key**: Settings -> generate a new key, push it to all
  machines, then activate. The old key keeps working until you activate.
- **A machine that registered itself** waits under *Pending machines* on
  the Machines page and is not trusted until someone adds it and confirms
  its host key.

## Access and trust

### 🔑 SSH host key pinning

See [SSH Host Key Verification](SSH-Host-Key-Verification). Nothing
connects to a machine whose host-key fingerprint a human hasn't
confirmed, and a later mismatch hard-fails instead of reconnecting.

### Secrets at rest

Machine passwords, the app's SSH private key, TOTP secrets and every
third-party credential (AI providers, LDAP/OIDC, SMTP, push tokens) are
encrypted in Postgres with **AES-256-GCM** (`app.core.security`), keyed by
`ENCRYPTION_KEY`, which lives only in the environment. This protects
against a database-only leak (a backup, a replica); it doesn't replace
authentication.

### FIPS alignment

debcontrol isn't FIPS-*certified* — that needs a NIST-validated crypto
module, a build/deployment choice (base image, OpenSSL build). It only
uses FIPS-approved algorithms, so certification is a module swap:

- secrets: AES-256-GCM (legacy Fernet values still decrypt;
  `scripts/reencrypt_secrets.py` upgrades them);
- signed tickets (pending TOTP, WebAuthn challenge): HMAC-SHA-256;
- session tokens and host-key fingerprints: SHA-256;
- SSH to machines: NIST-curve ECDH or ≥2048-bit DH with SHA-2,
  AES-GCM/CTR, HMAC-SHA-2 — not applied to host-key discovery or the
  accepted host-key algorithm (the key is pinned by fingerprint);
- TOTP and WebAuthn use approved algorithms already.

**One deliberate exception: Argon2id** for password hashing. SP 800-132
only approves PBKDF2, but Argon2id is memory-hard and far more
GPU-resistant — a real security gain kept over the checkbox.

### One shared SSH identity, not one key per machine

debcontrol generates one ed25519 keypair and uses it wherever "SSH key" is
the auth method; the private half is only decrypted in memory. The public
half is on **Settings**. Per-machine passwords remain a fallback.

**Rotation** is staged so the app is never locked out: *Generate
replacement key* creates a pending key; *Push pending key to all machines*
appends it to every pinned SSH-key machine's `authorized_keys` using the
current key; *Activate* swaps it in; *Discard pending key* throws it away.
Web-only on purpose.

### Self-registration is not the same as trust

`POST /api/inform` (bearer `INFORM_TOKEN`, for a first-boot/cloud-init
script — see [Machine Requirements](Machine-Requirements)) only
creates a `PendingMachine` for a human to review. Turning it into a
`Machine` still goes through the add form and host-key confirmation.
`ansible/debcontrol-onboard.yml` prepares the account, key and sudoers
first and makes the same call — see [Ansible Onboarding](Ansible-Onboarding).

### Post-onboarding readiness check

**Settings** shows a banner when `app.ssh.readiness` finds something
missing (ncurses-term, scoped `sudo -n` for apt/shutdown/dmidecode,
flatpak/snap). It runs after host-key confirmation, after onboarding, on
demand and on the facts cadence, so a grant removed later is caught too.
A `root` account never lacks sudo; only ncurses-term can be missing, and
*Install now* fixes it. For a non-root machine the banner shows the exact
sudoers line (the same `app.ssh.onboarding.SUDO_COMMANDS` list onboarding
writes), and *Fix it* can apply it with a one-time root login that is
never stored.
