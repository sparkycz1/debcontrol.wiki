# 💾 Configuration Backups

*Every machine's `/etc` (with `/etc/pve` on Proxmox VE), all crontabs and the list of installed packages, kept as [restic](https://restic.net/) snapshots in one repository. Retention every night, the changes between two backups, and one file back when you need it. New in 0.149.0.*

> [!NOTE]
> This backs up the **machines' configuration**. debcontrol's own database is backed up separately under Backup & restore ([Installation](Installation)), and Docker volumes under each machine's Docker tab ([Docker](Docker)).

## In practice

- **Set it up once**: *Administration → Backup & restore → Machine configuration* (`/backup/machines`). Set a repository password, and either keep the default local repository or enter a remote one. The repository is created when you save.
- **Back up**: *Back up all* or *Back up selected* on that page, *Back up now* on a machine's **Backup** tab, or a scheduled task with the action **Configuration backup** ([Scheduling](Scheduling-and-Power)) for regular backups.
- **What changed?** Open a snapshot on the machine's Backup tab. It lists what was added (+), changed (M) or removed (−) since the previous snapshot, then every file.
- **I need a file back**: *Download* it, or *Restore* it. Restore puts the file into `~/debcontrol-restore/<snapshot>/<path>` of the SSH account on the machine, **never over the original**, so you check it and move it into place yourself. *Download everything (.tar)* gives the whole snapshot.

![Backup & restore → Machine configuration](https://raw.githubusercontent.com/wiki/sparkycz1/debcontrol/images/config-backup-fleet.png)

## What is in a snapshot

| Path | What |
|---|---|
| `/etc/…` | the machine's `/etc`, including `/etc/pve` (cluster configuration, guest configs) on Proxmox VE |
| `/var/spool/cron/…` | every user's crontab |
| `/_debcontrol/packages-*.txt` | installed packages in forms you can feed back: `dpkg --get-selections`, `apt-mark showmanual`, `rpm -qa`, `pacman -Qqe`, Alpine's world file; also `snaps.txt` and `flatpaks.txt` |
| `/_debcontrol/crontab-<user>.txt` | the SSH account's own crontab |
| `/_debcontrol/permissions.tsv` | each entry's original mode, owner and group |
| `/_debcontrol/unreadable.txt` | what could not be read (no root), when anything |
| `/_debcontrol/README.txt` | how to reinstall the packages on each distribution |

![A snapshot: changes and files](https://raw.githubusercontent.com/wiki/sparkycz1/debcontrol/images/config-backup-snapshot.png)

## How it works

```mermaid
flowchart LR
  M["Machine<br/>tar of /etc + crontabs,<br/>package lists"] -- SSH --> W["debcontrol worker<br/>unpack safely<br/>into staging"]
  W -- "restic backup" --> R[("Repository<br/>local or s3/b2/rest/...")]
  R -- "ls / diff / dump" --> UI["Backup tab<br/>files, changes,<br/>download, restore"]
```

- **restic runs in debcontrol**, which ships the binary in its image. It never runs on the machine. The machine only streams `tar` over SSH and prints its package lists, so **nothing has to be installed** on it, and the repository password never leaves debcontrol.
- **Root:** `tar` runs through one sudoers line limited to that exact command line ([Machine Requirements](Machine-Requirements#-root-access-the-sudoers-line)). Without it, or without the root account, files only root can read (`/etc/shadow`, private keys...) are skipped. They are listed in `unreadable.txt` and the backup shows as **Partial**. Machines onboarded before 0.149.0 need the new sudoers line, either by re-running onboarding or by copying it from the machine's Edit page.
- **An untrusted archive:** the tar comes from a machine that could be compromised. debcontrol unpacks it with Python's `data` filter, which blocks absolute or `..` paths, links pointing outside, device files and setuid bits. It caps the archive at 512 MiB and makes every file readable to its own account, keeping the originals in `permissions.tsv`.
- **One repository** for the fleet. Each machine is its own restic *host* (its id), and every snapshot is tagged `debcontrol-config`. The staging folder on the data volume is removed after each backup.

## Repository

| Kind | How to enter it |
|---|---|
| Default local | leave the field empty: `<data volume>/config-backups` |
| Other local path | an absolute path inside the containers (mount a volume, e.g. a NAS share) |
| S3 / MinIO | `s3:https://host/bucket/path` + environment `AWS_ACCESS_KEY_ID=…`, `AWS_SECRET_ACCESS_KEY=…` |
| Backblaze B2 | `b2:bucket:path` + `B2_ACCOUNT_ID=…`, `B2_ACCOUNT_KEY=…` |
| Azure, Google Cloud, Swift | `azure:…`, `gs:…`, `swift:…` with their variables |
| restic REST server | `rest:https://user:pass@host:8000/path` |

> [!WARNING]
> The default local repository sits on the same host as debcontrol and is **not** part of debcontrol's own backup. Copy it elsewhere or use a remote repository, so the backups survive losing that host. **Keep the password safe**: restic cannot recover a lost password.

The address, the password and the environment are stored encrypted. The page shows the address with any credentials replaced by `***`, and never shows the password or the environment again. Changing the password here does not re-key an existing repository; it must be the password the repository was created with.

## Retention

Every night at 04:30 UTC, and on *Run retention and check now*, debcontrol runs `restic forget --group-by host --keep-daily D --keep-weekly W --keep-monthly M --prune` and then `restic check`. The defaults are 7 daily, 4 weekly and 12 monthly snapshots, applied to each machine separately. The page shows the last run and its error, if there was one. Backups left "running" by a lost worker are closed as failed.

## Health and notifications

- [Health](Monitoring#machine-health), *Backups* category: a warning when the last configuration backup failed, or when the last good one is more than 8 days old. This applies only to machines that have been backed up at least once.
- Notification event `machine.config_backup_failed` ([Notifications](Notifications)), with the error in `{details}`.

## Permissions

| Action | Permission |
|---|---|
| See backups, snapshots, file names and changes | `machine.view` |
| Start backups | `machine.manage` |
| Repository, password, retention; run retention now | `settings.manage` |
| Download a file or a whole snapshot, restore a file to the machine | `action.terminal` (`/etc` holds password hashes and private keys) |

Every start, settings change, download and restore is in the [Audit Log](Audit-Log) (`config_backup.*`).

![A machine's Backup tab](https://raw.githubusercontent.com/wiki/sparkycz1/debcontrol/images/config-backup-machine.png)

## REST API

The same through the API ([REST API](REST-API)): `/api/v1/config-backups/settings`, `/api/v1/config-backups/run`, `/api/v1/config-backups/maintenance`, `/api/v1/machines/{id}/config-backups` and its `/snapshots/{snapshot}` with `/file?path=`, `/archive` and `/restore`.
