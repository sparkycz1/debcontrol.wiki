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
- **SSH certificates (optional)**: Settings -> *Create certificate
  authority*, then on a machine's Settings tab *Switch to certificates*.
  debcontrol then signs in with a certificate that is valid for 10 minutes
  ([below](#optional-ssh-certificates)).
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

### Optional: SSH certificates

Since 0.158.0 debcontrol can also be an **SSH certificate authority (CA)**
for its own sign-ins. It is off until you turn it on, one machine at a
time, and only for machines that use debcontrol's SSH key.

- **Settings -> General -> SSH certificate authority -> Create** makes a
  second ed25519 key pair, the CA. Its private half is encrypted at rest
  like every other secret and decrypted only in the worker's memory. The
  page shows its public key, its fingerprint, how many machines use it,
  and the script for setting a machine up by hand. It can only be removed
  while no machine uses it.
- **Machine -> Settings -> SSH certificate -> Switch to certificates**
  connects with today's key and runs a script through `sudo` (root, or an
  account allowed every command). The script:
  - writes the CA's public key to `/etc/ssh/debcontrol_user_ca.pub`;
  - adds `TrustedUserCAKeys` to sshd. It uses the drop-in
    `/etc/ssh/sshd_config.d/50-debcontrol-user-ca.conf` when
    `sshd_config` includes that folder. Otherwise it adds a line at the
    top of `sshd_config` and keeps a copy in `sshd_config.debcontrol-bak`;
  - checks the result with `sshd -t`, undoes its change if that fails,
    and reloads sshd only when the check passes.

  debcontrol then signs in once with **only** a certificate. Only when that
  works does the machine switch over, so a machine never ends up on
  something it does not accept.
- **Set it up by hand** shows the same script. Use it for an account that
  only has the sudo rules of *Run initial setup*. Run it as root on the
  machine, then press *Check and switch*, which changes nothing on the
  machine.
- **A machine that already trusts another CA** (its `sshd -T` names a
  different `TrustedUserCAKeys` file) is left alone. debcontrol names that
  file so you can add its key there by hand.

On every connection debcontrol signs a new certificate for its identity
key. Each certificate:

- is valid from 5 minutes before to 5 minutes after the moment it is made,
  so a machine's clock may be a little off;
- names exactly the machine's account (the principal);
- carries a key ID naming debcontrol and the machine, which shows up in
  the machine's sshd log;
- allows a PTY for the terminal, but no port, agent or X11 forwarding and
  no `~/.ssh/rc`.

debcontrol's plain key is offered after the certificate for as long as it
is still in `authorized_keys`. Once you remove it there, the machine
accepts only certificates.

*Back to the plain key* switches the machine back at once. The machine
keeps trusting the CA until you remove the `TrustedUserCAKeys` line.

Host keys stay pinned exactly as before. This feature changes how
debcontrol signs in, not how it recognises the machine. The REST API
mirrors all of it: `POST`/`DELETE /api/v1/settings/ssh-ca`,
`POST`/`DELETE /api/v1/machines/{id}/ssh-certificate`, and
`ssh_certificate` on every machine. The audit actions are
`settings.ssh_ca.create`/`remove` and
`machine.ssh_certificate.enable`/`disable`.

### Optional: host certificates

Since 0.161.0 the same CA can also sign a machine's **host key**, so that
your other SSH clients (your own computer, scripts, Ansible) recognise
every such machine without asking "Are you sure you want to continue
connecting?". It works for any machine with a confirmed host key, whatever
the machine signs in with.

- **Machine -> Settings -> Host certificate -> Install host certificate**
  lists `/etc/ssh/ssh_host_*_key.pub` (no `sudo` needed), takes the key
  whose fingerprint is the one you confirmed, and signs it. The
  certificate is valid for 90 days for the host name debcontrol
  discovered on the machine, its first label, the address and the
  machine's name in debcontrol (when that is a valid host name). Then a
  script through `sudo` writes it next to the key
  (`/etc/ssh/ssh_host_ed25519_key-cert.pub`) and adds `HostCertificate`:
  the drop-in `/etc/ssh/sshd_config.d/50-debcontrol-host-cert.conf` when
  `sshd_config` includes that folder, otherwise a marked line at the top
  of `sshd_config`. It checks with `sshd -t`, puts everything back if that
  fails, and reloads sshd.
- **Renewal** is automatic: a daily job (04:40) renews every certificate
  that runs out within 30 days, one task per machine. *Renew now* does it
  at once.
- **Remove host certificate** takes the setting off, checks with
  `sshd -t`, and only then deletes the certificate file.
- **Settings -> General -> SSH certificate authority** shows the line for
  your `~/.ssh/known_hosts`, `@cert-authority * <CA key>`. You can narrow
  `*` to a pattern such as `*.lan`.

**debcontrol itself still checks the pinned fingerprint** and never
accepts a different key just because it carries a certificate (decided on
purpose: a stolen CA key must not let anyone pose as your machines to
debcontrol). It offers sshd only plain host key algorithms, so a machine
with a host certificate, from debcontrol or set up by an administrator,
still shows its bare key and the pin is compared as before. A reinstalled
machine still needs its new fingerprint confirmed, after which you
install a new host certificate.

The CA can't be removed while a machine has a host certificate from it. The
REST API: `POST`/`DELETE /api/v1/machines/{id}/host-certificate`,
`host_certificate_path` and `host_certificate_expires_at` on every machine,
and `ssh_ca_known_hosts_line` in `GET /api/v1/settings`. The audit actions
are `machine.host_certificate.install`/`remove`.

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
