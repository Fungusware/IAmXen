# IAmXen Beta: release notes

IAmXen is a free web manager for XenServer and XCP-ng, from Fungusware.

## New in this version

- Backup status from Xackup Server: an administrator connects one from the account menu (Xackup Servers), with a token made in Xackup Server under Configuration > Xackup Center. Each VM then shows its backup history and progress. Read-only: jobs are still run and changed in Xackup Server.

## Serial number

IAmXen needs a serial number. It is free during the Beta and lasts a year.

1. In IAmXen, open License from the account menu, enter your name and email address, and choose Email my serial
   number. It is sent to that address.
2. Paste it into the same page and choose Activate. A computer without internet access can use manual activation
   on the same page.

Without a serial number that is in date, IAmXen is read-only. Snapshot schedules on your servers and
backups on Xackup Server carry on. To renew, use the same page and email address in the last 30 days, then reset the
activation and activate again. The same page renews it and links to the reset.

## What it does

- Pools and hosts: add and remove pool members, change the master, maintenance mode, restart and shut down.
- VMs: create, start, stop, suspend, console, live migration, copy, templates, snapshots and snapshot schedules, performance.
  Select several VMs to act on them together.
- VM properties: one tabbed dialog for name, CPU and memory, boot firmware (BIOS, UEFI or UEFI Secure Boot) and boot order, platform options such as nested virtualization, start-up and HA priority, and raw platform and other-config keys. New VMs offer the same options, so firmware is right the first time.
- Console paste: the Paste button or Ctrl+Shift+V types your clipboard into a VM or host. It needs HTTPS, assumes a US
  keyboard layout there, and takes up to 4,000 plain English characters. Each line break presses Enter.
- Disks, networks and storage: disks, NICs, VLANs, bonds, NFS and iSCSI SRs, and NFS and SMB ISO libraries, with ISO
  upload to SMB libraries.
- Storage pages: every disk and what uses it, as a list or grouped by VM with snapshots and base copies, with a filter.
  Administrators can delete unattached disks, and remove an SR no host is linked to.
- Snapshots tab: disk usage of the VM, its snapshots and its base copies.
- Host logs: read and search them in the browser, and open them from a failed task.
- Users with three roles, and an audit log.
- Light and dark themes: the moon or sun button in the top bar switches, and each browser remembers its choice.

## How far it has been tested

Testing has been on a small lab. "Tested" means it worked there, not that it works everywhere.

| Area | Where it was tried |
|---|---|
| Pools, maintenance, host restart and shutdown | XenServer 8.4 |
| VM start, shutdown, reboot, suspend, resume, force reboot and force shutdown | XCP-ng 8.3 |
| Snapshots with and without memory: take, revert, delete | XCP-ng 8.3 |
| Live migration with local disks and snapshots | XCP-ng 8.3, two-host pool |
| Private networks: add, rename, remove | XCP-ng 8.3 |
| Deleting unattached disks, and removing an SR with no host | XCP-ng 8.3 |
| Adding and removing disks and NICs on a running VM | XCP-ng 8.3 |
| The same on a halted VM | XenServer 6.5 |
| NFS storage: add, rescan, remove, reconnect and repair | XenServer 8.4 |
| Host logs | XenServer 8.4 pool member and XCP-ng 8.3 pool master |
| ISO upload to an SMB library | One SMB share |

## Not yet proven

- **High availability:** never successfully turned on in testing. Recent XenServer versions need about 4 GB free on
  the heartbeat storage.
- **iSCSI storage:** adding and reconnecting are untested.
- **Reconnecting storage with data on it:** only tested with empty storage.
- **Network bonds:** creating and removing worked. Traffic and failover are untested.
- **Host logs** on XenServer 6.5 and on a host that is not in a pool. Very large logs may be refused: the download
  limit is 400 MB and 1 GB once unpacked.
- **Installers:** tested on Ubuntu 22.04 (install, update, removal) and Windows Server 2022 (install and removal).
  Other distributions and Windows versions are untried.
- **Console paste:** tried in Chrome at a Linux VM's text login. Enter and Tab, full screen, host consoles, Windows VMs
  and other browsers are untried.
- **Phones and tablets:** not tried on a real touchscreen.
- Large pools.

## Known limits

- No VM export or import.
- No licence management, updates or patching of hosts.
- Live progress and troubleshooting views are limited compared with XenCenter.
- Sign-in attempts are limited by address. Behind a reverse proxy, everyone shares that proxy's address.

## Reporting a problem

Raise a ticket at https://support.fungusware.com/tickets/new?product=IAmXen (you need a free support account).
Include the version (bottom left of the page), your XenServer or XCP-ng version, what you did, and the message shown.
Check logs and screenshots for names, addresses and other private details before you send them.
