# Installing IAmXen (Beta)

IAmXen is a web manager for XenServer and XCP-ng. You install it on one computer or VM, and use it from a browser.

**It is a Beta.** It can change, restart, move and delete things on your servers. Try it first on servers you can
afford to rebuild, and keep backups. Read `RELEASE-NOTES.md` for what has and hasn't been tested.

## What you need

- 64-bit Linux with systemd, or 64-bit Windows 10, Windows 11 or Windows Server.
- 1 GB of memory. Searching a host's logs also needs free disk space: the copy can be several hundred MB.
- A network path from this computer to your pool master on port 443.
- Put it somewhere that does not depend on the pool you manage with it, if you can.

Do not expose IAmXen to the internet. Use it on a trusted network, or through a VPN.

## Quick install

On Linux, as a user who can use sudo:

```
curl -fsSL https://iamxen.fungusware.com/install.sh | sudo sh
```

On Windows, in an **administrator** PowerShell window:

```
irm https://iamxen.fungusware.com/install.ps1 | iex
```

Each one downloads the latest Beta, checks it against the published checksum, and runs the installer below.
Run it again to update. The installer asks whether to open the firewall so other computers can reach it. To say yes
without being asked (for unattended installs), use `curl -fsSL https://iamxen.fungusware.com/install.sh | sudo sh -s -- --open-firewall`
or `& ([scriptblock]::Create((irm https://iamxen.fungusware.com/install.ps1))) -OpenFirewall`.

## Linux, from the download

```
tar -xzf iamxen-VERSION-beta-linux-x64.tar.gz
cd iamxen-VERSION-beta-linux-x64
sudo ./install.sh
```

The installer prints the address and a **setup code**. Open the address, enter the code and create your account.

- Settings: `/etc/iamxen.env`. Data: `/var/lib/iamxen`.
- Log: `sudo journalctl -u iamxen`
- If ufw or firewalld is on, the installer asks to open TCP port 5443. With any other firewall, allow that port yourself.

## Windows, from the download

Unzip the download. In an **administrator** PowerShell window, in that folder:

```
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer asks whether to let other computers on private and domain networks reach it, and prints the
address and a **setup code**.

- Program: `C:\Program Files\IAmXen`. Data: `C:\ProgramData\IAmXen`. License: `C:\ProgramData\Fungusware\IAmXen`.
- Errors are in Event Viewer, under Windows Logs, Application.

## First run

1. Your browser warns about the certificate, because IAmXen made it itself.
2. Enter the setup code. It is also in `setup-code.txt` in the data folder.
3. Create the administrator account (at least 10 characters for the password).
4. Open **License** from the account menu, enter your name and email address, and choose **Email my serial number**.
   It is free during the Beta. Paste the serial number from the email into the same page and choose **Activate**.
   Until it has one, IAmXen is read-only.
5. Choose **Add server** and enter your pool master. Credentials are stored encrypted in the data folder.
6. IAmXen remembers each host's certificate the first time and refuses a different one until you accept it.

## Updating

Run the one-line installer again, or unpack the new version and run its installer. Your data is kept. No backup is
made unless you ask: add `--backup` on Linux (`curl -fsSL https://iamxen.fungusware.com/install.sh | sudo sh -s -- --backup`)
or `-Backup` on Windows (`& ([scriptblock]::Create((irm https://iamxen.fungusware.com/install.ps1))) -Backup`), and your
data is copied first to `/var/backups/iamxen` or the `backups` folder in the data folder.

## Removing

- Windows: Settings > Apps > Installed apps > IAmXen > Uninstall. This keeps your data. For everything, run `& "$env:ProgramFiles\IAmXen\uninstall.ps1" -DeleteData` in PowerShell.
- Linux: `sudo /opt/iamxen/uninstall.sh` keeps your data. Add `--delete-data` to remove it too.

Removing IAmXen does not change your servers.

## Keep the data folder safe

It holds the user accounts, the saved server and share credentials, and the key that decrypts them. Anyone who can read
the whole folder, or has administrator rights on that computer, can get those credentials. Protect its backups the same way.
