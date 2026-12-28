# IAmXen (Beta)

A free web manager for XenServer and XCP-ng. Install it on one Linux or Windows computer and manage your pools from a browser.

- Pools, hosts and VMs: power, console, live migration, snapshots and schedules, templates, maintenance mode
- Disks, NICs, networks and storage, including ISO upload to SMB libraries
- Performance graphs, host logs, three user roles and an audit log
- Backup history and progress for each VM from Xackup Server (read-only)
- Pages update live from the server's event feed

**Product page:** https://iamxen.fungusware.com

**It is a Beta.** It can change, restart, move and delete things on your servers. Try it first on servers you can afford to rebuild, and keep backups. [Release notes](RELEASE-NOTES.md) say what has and hasn't been tested.

## Quick install

One line downloads the latest Beta, checks it against the published checksum and installs it. Run it again to update. It asks whether to open the firewall so other computers can reach IAmXen; see the [install guide](INSTALL.md) for unattended installs.

Linux:

```sh
curl -fsSL https://iamxen.fungusware.com/install.sh | sudo sh
```

Windows, in PowerShell as administrator:

```powershell
irm https://iamxen.fungusware.com/install.ps1 | iex
```

## Download

Get the latest files from the [Releases page](https://github.com/Fungusware/IAmXen/releases/latest):

| File | What it is |
|---|---|
| `iamxen-<version>-beta-linux-x64.tar.gz` | 64-bit Linux with systemd |
| `iamxen-<version>-beta-win-x64.zip` | 64-bit Windows 10, Windows 11 or Windows Server |
| `SHA256SUMS.txt` | Checksums of both files |

## Install from the download

Linux:

```sh
tar -xzf iamxen-<version>-beta-linux-x64.tar.gz
cd iamxen-<version>-beta-linux-x64
sudo ./install.sh
```

Windows: unzip, open PowerShell as administrator in the folder, then:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer prints the address and a setup code. Run a newer version's installer to update: your data is kept. See the [install guide](INSTALL.md) for firewall, backup and removal.

IAmXen needs a serial number, free during the Beta. Without one it is read-only. Request it on the License page in IAmXen.

## Licence and help

[Licence](LICENSE.txt). This repository only carries the releases. Help: https://support.fungusware.com

IAmXen is not made or endorsed by Cloud Software Group or the XCP-ng project. XenServer, Xen and XCP-ng are the names or trademarks of their owners.
