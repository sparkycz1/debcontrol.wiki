# 🧰 Machine requirements

*A stock Debian install is already 90 % of the way there.*

What a **managed machine** needs. [Ansible Onboarding](Ansible-Onboarding)
— or the app's own *Run initial setup* — automates all of it. For
debcontrol's own host see [Host Requirements](Host-Requirements).

## 🌐 Network

- Reachable from the debcontrol host on its SSH port (default 22); allow
  it in any firewall or security group.
- Nothing needs to reach debcontrol, except the optional
  [self-registration](#self-registration-optional-for-future-automation).

## OS

- **Debian and its derivatives (Ubuntu, Proxmox VE, Proxmox Backup Server,
  Proxmox Mail Gateway), for as long as each is supported upstream.**
  Only standard tooling is used (`dpkg`, `apt`, systemd, optionally
  flatpak/snap).
- `openssh-server` installed and running:
  ```bash
  sudo apt install openssh-server
  sudo systemctl enable --now ssh
  ```

## 👤 Account

- A dedicated, non-root account with scoped passwordless sudo (below) is
  recommended; connecting as `root` also works (debcontrol then never
  calls `sudo`).
- **SSH key** (recommended): add the public key from **Settings** to
  `~/.ssh/authorized_keys` (`chmod 600`). debcontrol uses
  [one shared SSH identity](Access-and-Trust#one-shared-ssh-identity-not-one-key-per-machine).
- **SSH certificate** (optional, instead of the key in
  `authorized_keys`): the machine trusts debcontrol's
  [certificate authority](Access-and-Trust#optional-ssh-certificates)
  through `TrustedUserCAKeys`. Needs OpenSSH 5.4 or newer.
- **Host certificate** (optional, for your other SSH clients): sshd
  presents a certificate for its host key from the same CA
  ([host certificates](Access-and-Trust#optional-host-certificates)).
- **Password**: a fallback; needs `PasswordAuthentication yes` in sshd.

## 🔐 Root access: the sudoers line

Updates, power actions and a few readings need root. For a non-root
account, one scoped sudoers file covers everything (onboarding writes it;
the machine's edit page shows the exact current line):

```
# /etc/sudoers.d/debcontrol — check with: visudo -cf /etc/sudoers.d/debcontrol
debcontrol ALL=(root) NOPASSWD: /usr/bin/apt-get, /usr/sbin/shutdown, /usr/sbin/dmidecode, /usr/sbin/smartctl, /usr/bin/apt-mark, /usr/bin/pvesh, /usr/bin/proxmox-backup-debug, /usr/sbin/proxmox-backup-debug, /usr/bin/proxmox-backup-manager, /usr/sbin/proxmox-backup-manager, /usr/bin/pmgsh, /usr/sbin/postqueue, /usr/sbin/lynis, /usr/bin/lynis, /usr/bin/ipmitool sdr list, /usr/bin/ipmitool sel elist last 20, /usr/sbin/nft -j list ruleset, /usr/sbin/ufw status verbose, /usr/bin/fail2ban-client status, /usr/bin/fail2ban-client status *, /usr/bin/fail2ban-client get * banip --with-time, /usr/bin/tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron, /bin/tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron, /usr/bin/cat /sys/class/powercap/intel-rapl\:0/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:1/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:0\:1/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:0\:2/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:1/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0\:1/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0\:2/energy_uj, /usr/bin/journalctl --no-pager -q -o short-unix -t sshd -t sshd-session -t sshd-auth _UID\=0 --since -1d -n 20000, /usr/bin/journalctl --no-pager -q -o short-unix -t CRON -t cron -t crond --since -2d -n 20000, /usr/bin/find /root /home /srv /opt /etc/pve/priv/authorized_keys -maxdepth 3 -name authorized_keys -type f -size -256k -exec grep -H . {} +, /usr/bin/find /etc/sudoers /etc/sudoers.d -type f -exec grep -h . {} +, /usr/bin/find /var/spool/cron -type f -size -256k -exec grep -H . {} +, /usr/bin/passwd -S -a
# Only if flatpak/snap are installed and should be updated:
debcontrol ALL=(root) NOPASSWD: /usr/bin/apt-get, /usr/sbin/shutdown, /usr/sbin/dmidecode, /usr/sbin/smartctl, /usr/bin/apt-mark, /usr/bin/pvesh, /usr/bin/proxmox-backup-debug, /usr/sbin/proxmox-backup-debug, /usr/bin/proxmox-backup-manager, /usr/sbin/proxmox-backup-manager, /usr/bin/pmgsh, /usr/sbin/postqueue, /usr/sbin/lynis, /usr/bin/lynis, /usr/bin/ipmitool sdr list, /usr/bin/ipmitool sel elist last 20, /usr/sbin/nft -j list ruleset, /usr/sbin/ufw status verbose, /usr/bin/fail2ban-client status, /usr/bin/fail2ban-client status *, /usr/bin/fail2ban-client get * banip --with-time, /usr/bin/tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron, /bin/tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron, /usr/bin/cat /sys/class/powercap/intel-rapl\:0/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:1/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:0\:1/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:0\:2/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:1/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0\:1/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0\:2/energy_uj, /usr/bin/journalctl --no-pager -q -o short-unix -t sshd -t sshd-session -t sshd-auth _UID\=0 --since -1d -n 20000, /usr/bin/journalctl --no-pager -q -o short-unix -t CRON -t cron -t crond --since -2d -n 20000, /usr/bin/find /root /home /srv /opt /etc/pve/priv/authorized_keys -maxdepth 3 -name authorized_keys -type f -size -256k -exec grep -H . {} +, /usr/bin/find /etc/sudoers /etc/sudoers.d -type f -exec grep -h . {} +, /usr/bin/find /var/spool/cron -type f -size -256k -exec grep -H . {} +, /usr/bin/passwd -S -a
# Only for Docker monitoring, container actions and logs:
debcontrol ALL=(root) NOPASSWD: /usr/bin/apt-get, /usr/sbin/shutdown, /usr/sbin/dmidecode, /usr/sbin/smartctl, /usr/bin/apt-mark, /usr/bin/pvesh, /usr/bin/proxmox-backup-debug, /usr/sbin/proxmox-backup-debug, /usr/bin/proxmox-backup-manager, /usr/sbin/proxmox-backup-manager, /usr/bin/pmgsh, /usr/sbin/postqueue, /usr/sbin/lynis, /usr/bin/lynis, /usr/bin/ipmitool sdr list, /usr/bin/ipmitool sel elist last 20, /usr/sbin/nft -j list ruleset, /usr/sbin/ufw status verbose, /usr/bin/fail2ban-client status, /usr/bin/fail2ban-client status *, /usr/bin/fail2ban-client get * banip --with-time, /usr/bin/tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron, /bin/tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron, /usr/bin/cat /sys/class/powercap/intel-rapl\:0/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:1/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:0\:1/energy_uj, /usr/bin/cat /sys/class/powercap/intel-rapl\:0\:2/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:1/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0\:1/energy_uj, /bin/cat /sys/class/powercap/intel-rapl\:0\:2/energy_uj, /usr/bin/journalctl --no-pager -q -o short-unix -t sshd -t sshd-session -t sshd-auth _UID\=0 --since -1d -n 20000, /usr/bin/journalctl --no-pager -q -o short-unix -t CRON -t cron -t crond --since -2d -n 20000, /usr/bin/find /root /home /srv /opt /etc/pve/priv/authorized_keys -maxdepth 3 -name authorized_keys -type f -size -256k -exec grep -H . {} +, /usr/bin/find /etc/sudoers /etc/sudoers.d -type f -exec grep -h . {} +, /usr/bin/find /var/spool/cron -type f -size -256k -exec grep -H . {} +, /usr/bin/passwd -S -a
```

| Command | Used for |
|---|---|
| `apt-get`, `shutdown` | updates, reboot/shutdown (required for those features) |
| `dmidecode` | RAM speed |
| `smartctl` | S.M.A.R.T. health and detail (bare metal) |
| `apt-mark` | holding packages back (0.78.0+) |
| `pvesh` | Proxmox VE guests, storage, backups, cluster, guest actions (0.78.0+) |
| `proxmox-backup-debug`, `proxmox-backup-manager` | Proxmox Backup Server data (0.79.0+) |
| `pmgsh`, `postqueue` | Proxmox Mail Gateway statistics and queue (0.79.0+) |
| `lynis` | the [security audit](Security-Audit) as root (0.114.0+); without it Lynis runs unprivileged |
| `ipmitool sdr list`, `ipmitool sel elist last 20` | IPMI sensors and the BMC's event log, bare metal (0.148.0+) |
| `nft -j list ruleset`, `ufw status verbose` | the [firewall](Security-Audit#firewall-and-fail2ban) overview (0.148.0+); without them only which firewall service runs (and ufw's `ENABLED=`) |
| `fail2ban-client status`, `status <jail>`, `get <jail> banip --with-time` | Fail2Ban jails and current bans (0.148.0+) — read commands only, never `set`, `unban` or `reload` |
| `tar -c -f - --ignore-failed-read --warning no-file-changed -C / etc var/spool/cron` (`/usr/bin` and `/bin`) | the [configuration backup](Configuration-Backups) (0.149.0+) — that exact command line only; without it the backup skips what only root can read and shows as *Partial* |
| `cat` of `/sys/class/powercap/intel-rapl:0/energy_uj`, `intel-rapl:1`, `intel-rapl:0:1`, `intel-rapl:0:2` (`/usr/bin` and `/bin`) | CPU power and an Intel iGPU's power, bare metal (0.151.0+) — those exact files only (the `:` is escaped as `\:` in sudoers); since Linux 5.10 the RAPL counters are root-only |
| `docker` | containers — root-equivalent, like `apt-get` (or add the account to the `docker` group instead) |
| `journalctl` for sshd's and cron's own lines, `find` + `grep` of `authorized_keys`, sudoers and crontabs, `passwd -S -a` | [SSH logins, accounts, keys and cron](Access-and-Scheduled-Jobs) (0.167.0+) — those exact command lines, no wildcard, read-only; without them the pages say what could not be read |

Everything uses `sudo -n`, so a missing grant fails fast and only that one
feature is affected. A machine onboarded before a grant existed simply
lacks that reading until the line is updated (re-run onboarding, or the
readiness banner's *Fix it*). On older, non-usrmerged systems
`shutdown` may be `/sbin/shutdown`.

## 🔍 What debcontrol reads — no agent

| Area | Commands | Root? |
|---|---|---|
| Facts | `hostname`, `/etc/os-release`, `uname`, `nproc`, `lscpu`, `/proc/meminfo`, `lsblk`, `df`, `ip`, `ss`, `/etc/passwd`/`/etc/group`, `systemd-detect-virt` | no (RAM speed via `dmidecode`: yes) |
| Packages | `dpkg-query`, `flatpak list`, `snap list`, `apt-mark showhold` | no |
| Services | `systemctl list-units`, `systemctl show` | no |
| Update check | `apt-get update` + `apt list --upgradable`, `apt-get changelog` (CVEs) | `apt-get update`: yes |
| Monitoring | `/proc`, `df`, network/disk counters | no |
| Hardware (bare metal) | `sensors -j` (`lm-sensors`, optional — else hwmon sysfs), `smartctl`, RAPL sysfs, `nvidia-smi` / DRM sysfs and hwmon, Intel GPU debugfs, `lspci` | `smartctl`, RAPL: yes; Intel Arc VRAM: root only |
| Devices (with facts) | `lspci -vmmnnkD` (or PCI sysfs), `/sys/kernel/iommu_groups`, USB sysfs; IPMI `ipmitool sdr list` / `sel elist` on bare metal | IPMI: yes |
| UPS (every sample) | `upsc -l`, `upsc <ups>` (NUT) | no |
| Configuration backup (when started or scheduled) | `tar` of `/etc` and `/var/spool/cron` to standard output; `dpkg --get-selections`, `apt-mark showmanual`, `rpm -qa`, `pacman -Qqe`, `/etc/apk/world`, `snap list`, `flatpak list`, `crontab -l` | the tar: yes |
| Firewall (with facts) | `systemctl is-active` (nftables, ufw, firewalld, pve-firewall), `nft -j list ruleset`, `ufw status verbose`, `pvesh get .../firewall/options`, `fail2ban-client` | yes, except the service states |
| Access and jobs (every 10 min) | `journalctl` (sshd, cron), `/etc/passwd`, `/etc/group`, `passwd -S -a`, `authorized_keys`, sudoers, crontabs, `systemctl show '*.timer'` | for other accounts' files and the journal: yes |
| Disk self-test (by hand, or regularly when turned on) | `smartctl -t short` / `-t long` | yes |
| Security audit (on demand) | `lynis audit system` | through `sudo -n lynis` when granted |
| Docker | `docker ps`, `docker stats`, `docker buildx imagetools inspect`; the [Docker](Docker) tab also `docker compose` and helper containers pulled from Docker Hub (scanners, restic, git) | docker access |
| Proxmox | `pveversion`, `pvesh`, `zpool`, `proxmox-backup-debug`, `pmgsh`, `postqueue` | yes (except `zpool`) |
| Logs | `journalctl` (`adm`/`systemd-journal` group), `tail`/`grep` on allowed paths, `docker logs` | no |

A missing tool leaves that one value empty; it never fails a refresh.
Optional packages worth installing on bare metal: `lm-sensors` (run
`sensors-detect` once) and `smartmontools`.

## ⚡ Updates and power

Updates run `apt-get update` → the chosen upgrade → `autoremove` /
`autoclean` → `flatpak update` / `snap refresh`, keeping existing config
files on conflicts (`--force-confdef --force-confold`). Reboot and
shutdown are confirmed by typing the name. Both can be scheduled.

An update runs detached from the SSH session (`setsid nohup`, both in
every Debian/Ubuntu base system), so it finishes even if debcontrol
restarts meanwhile. It keeps its log in the account's
`~/.local/state/debcontrol/updates/` until debcontrol has read it, so
the account needs a writable home directory. See
[Updates](Updates).

## 🖧 Terminal

Needs nothing beyond SSH access; it can do whatever the account can. For
full 256-color rendering install `ncurses-term` (onboarding does). The
terminal requests `LANG=C.UTF-8` (works with Debian's default
`AcceptEnv`). Clipboard needs HTTPS in the browser.

## 🛡️ Security audit

Nothing to install by hand: every [security audit](Security-Audit)
installs or updates Lynis first with apt (0.118.0+). Onboarding adds
CISOfy's signed Lynis repository (0.115.0+), so that is a current Lynis
instead of the distribution's old one; it is removed again when the
machine cannot reach packages.cisofy.com. Machines without apt need
Lynis installed some other way.

## Self-registration (optional, for future automation)

A machine can announce itself at first boot with `POST /api/inform` and
the shared `INFORM_TOKEN` (or a user's API token). It only creates a
*pending* entry
([why](Access-and-Trust#self-registration-is-not-the-same-as-trust)).
Needs `curl`:

```bash
#!/bin/sh
set -e

DEBCONTROL_URL="https://debcontrol.example.com"
DEBCONTROL_INFORM_TOKEN="paste-the-INFORM_TOKEN-value-here"

RAM_BYTES=$(( $(awk '/MemTotal/ {print $2}' /proc/meminfo) * 1024 ))
OS_VERSION=$(grep -m1 '^PRETTY_NAME=' /etc/os-release | cut -d= -f2- | tr -d '"')

curl -sf -X POST "$DEBCONTROL_URL/api/inform" \
  -H "Authorization: Bearer $DEBCONTROL_INFORM_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"hostname\": \"$(hostname)\",
    \"os_version\": \"$OS_VERSION\",
    \"kernel_version\": \"$(uname -r)\",
    \"cpu_cores\": $(nproc),
    \"ram_bytes\": $RAM_BYTES
  }"
```

Treat the token like a password (it can only create pending entries);
keep it in an image or secret-injected cloud-init, not shell history.

## ✅ Checklist

- [ ] `openssh-server` running and reachable from debcontrol
- [ ] an account with debcontrol's public key (or password auth)
- [ ] the sudoers line above (or connect as `root`)
- [ ] *(optional)* flatpak/snap and Docker grants
- [ ] *(optional, bare metal)* `lm-sensors`, `smartmontools`
- [ ] *(optional)* `ncurses-term`, `curl` for self-registration
- [ ] *(optional)* CISOfy's Lynis repository, for a current Lynis (onboarding adds it)
