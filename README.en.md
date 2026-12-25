<p align="center">
  <a href="https://devlifework.github.io/mypanel-releases/en/"><img src="docs/img/logo.svg" width="72" height="72" alt=""></a>
</p>

<h1 align="center">MyPanel</h1>

<p align="center">
  A self-hosted control panel for Linux servers, written in Rust.<br>
  Websites, databases, containers, firewall, backups and a remote desktop, managed from the browser.
</p>

<p align="center">
  <a href="README.md">Tiếng Việt</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://devlifework.github.io/mypanel-releases/en/">Website</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#features">Features</a> ·
  <a href="#security">Security</a> ·
  <a href="https://github.com/DevLifeWork/mypanel-releases/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/DevLifeWork/mypanel-releases/releases/latest"><img src="https://img.shields.io/github/v/release/DevLifeWork/mypanel-releases?label=release&color=2f6fed" alt="Latest release"></a>
  <a href="#requirements"><img src="https://img.shields.io/badge/Linux-Debian%20%7C%20Ubuntu%20%7C%20RHEL%20%7C%20Fedora%20%7C%20openSUSE%20%7C%20Arch-2f6fed" alt="Debian, Ubuntu, RHEL, Fedora, openSUSE and Arch"></a>
  <img src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-2f6fed" alt="amd64 and arm64">
</p>

![The Websites page of MyPanel](docs/img/websites.webp)

This repository distributes the prebuilt releases of MyPanel. The source code is maintained in a separate repository.

> [!NOTE]
> MyPanel is available in English and Vietnamese. The installer asks which one it should use. The panel follows the language of your browser until you choose one, and keeps that choice for each user.

## Installation

Run as root on a fresh server:

```bash
curl -fsSL https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh | bash
```

If `curl` is not available, as on a minimal Debian system:

```bash
wget -qO- https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh | bash
```

The installer downloads the release for your architecture, verifies its SHA-256 checksum, installs Docker and the required system packages if they are missing, and starts two systemd services: `panel-agent` and `panel-web`.

### Requirements

| | |
|---|---|
| Operating system | Any Linux with systemd 235 or later that installs packages with `apt`, `dnf`, `zypper` or `pacman`, see below |
| Architecture | amd64 or arm64 |
| Init system | systemd (containers and WSL without systemd are not supported) |
| Access | root |
| Ports | 8443 for the panel; 80 and 443 for websites; 445 only if you share folders over SMB |

Each of these was installed on a new virtual machine, and websites, databases, SFTP, file sharing, FTP, firewall, Fail2ban, remote desktop, proxy, backups and deployment from Git were tried on it:

| Family | Tested with |
|---|---|
| Debian | 12, 13, unstable. 10 and 11 with the note below |
| Ubuntu | 18.04, 20.04, 22.04, 24.04, 26.04 |
| Built on them | Kali. Linux Mint 22 and LMDE 7 were installed, not tried in full |
| RHEL | AlmaLinux 8, 9 and 10, Rocky Linux 10, Oracle Linux 9 |
| Fedora | 45 |
| Amazon Linux | 2023 |
| openSUSE | Leap 15.6 and 16, Tumbleweed |
| Arch Linux | rolling |

SELinux and AppArmor stay on. All of this was tested on amd64; the arm64 build comes from the same source.

Limits:

- Debian 10 and 11 are past their end of life and parts of them have left the usual mirrors. If a package cannot be downloaded, point `/etc/apt/sources.list` to `archive.debian.org`.
- On RHEL and its relatives, Podman packages can conflict with Docker. If they do, the installer stops and names the packages to remove.
- When firewalld or ufw is active, the installer opens the ports of the panel and of websites in it. Ports for other apps have to be opened there too, unless you switch to the firewall of MyPanel.

Not supported: systems without systemd (Alpine, Devuan), 32-bit systems, and releases with an older systemd such as RHEL 7, CentOS 7, Debian 9 and Ubuntu 16.04. Image-based systems such as Fedora Silverblue work only if Docker with Compose and the required tools are already installed.

### First sign-in

When it finishes, the installer prints the address of the panel, the `admin` account and a random password.

1. Open the exact address that was printed. It ends in a secret path, for example `/x2g4djg4hu`; without that path the panel answers every request with 404.
2. Sign in, change the password and turn on two-factor authentication.

The installer also asks for a domain. If Let's Encrypt can issue a certificate for it, meaning its DNS record points to the server and ports 80 and 443 are reachable, the panel is served at `https://<domain>/<secret-path>`. Otherwise it is served at `http://<server-ip>:8443/<secret-path>`, and you can add a domain later in the settings.

> [!IMPORTANT]
> Over plain HTTP your password crosses the network unencrypted. Use a domain with HTTPS, or an SSH tunnel or VPN, for any server reached over the Internet.

### Unattended installation

Set these variables to install without questions:

| Variable | Value |
|---|---|
| `MYPANEL_VERSION` | Release to install, for example `v0.1.39`. Default: the latest |
| `MYPANEL_LANG` | Language of the installer: `en` or `vi` |
| `MYPANEL_DOMAIN` | Domain of the panel, or `none` to use the IP address |
| `MYPANEL_AI` | AI assistant: `anthropic`, `openai` (any OpenAI-compatible API), `claude-cli` or `none` |
| `MYPANEL_AI_KEY`, `MYPANEL_AI_BASE_URL`, `MYPANEL_AI_MODEL` | Credentials, endpoint and model of the assistant |

```bash
curl -fsSL https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh \
  | MYPANEL_LANG=en MYPANEL_DOMAIN=panel.example.com MYPANEL_AI=none bash
```

### Verifying a download

Every archive is published with its checksum:

```bash
base=https://github.com/DevLifeWork/mypanel-releases/releases/latest/download
curl -fLO $base/mypanel-linux-amd64.tar.gz -fLO $base/mypanel-linux-amd64.tar.gz.sha256
sha256sum -c mypanel-linux-amd64.tar.gz.sha256
```

## Upgrading

In the panel, click the version number next to the logo and confirm the update. From a shell, run the installation command again.

Both replace the binaries and restart the services. Your configuration, websites and data are kept. To see the installed version, run `cat /opt/panel/VERSION`.

A Desktop session that is open during an upgrade keeps running the previous version until you end it.

## Features

### Core

- **Websites.** Static, PHP 7.4 to 8.5, Node.js 20 to 24, any Docker image, or your own Compose file. Each site has its own files, logs, traffic statistics, SFTP accounts and HTTPS settings.
- **HTTPS.** Certificates from Let's Encrypt are issued and renewed by Caddy. You can also use an internal CA or your own certificate.
- **Deployment from Git.** Public or private repositories, a build command run in a container, deployment on push, and rollback. If a build fails, the site keeps its current code.
- **Databases.** MySQL, MariaDB, PostgreSQL and MongoDB, several versions side by side, with guided moves between versions of the same engine.
- **Containers.** Every container, image and volume on the server, with live logs and resource usage.
- **Ready-made services.** WordPress, Ghost, Nextcloud, Immich, Paperless-ngx, Jellyfin, Vaultwarden, n8n, Uptime Kuma, Umami, Gitea, NocoDB, Open WebUI, Stirling PDF and Adminer, each installed with its database and domain.
- **Firewall.** nftables rules that revert by themselves after 60 seconds unless you confirm them, so a mistake does not lock you out.
- **Users.** Administrators, and members who see only the websites assigned to them, with read or manage rights.
- **AI assistant.** Works with Anthropic, any OpenAI-compatible API or a local model. It has no shell, and you decide for each tool whether it runs, asks first or is forbidden.

### Optional apps

Apps are installed from the panel. Nothing runs for an app you have not installed.

| App | Purpose |
|---|---|
| Desktop | A Linux desktop in the browser: terminal, files, editor, and graphical programs such as Firefox or VS Code |
| Backup | Encrypted, incremental backups to another disk, SFTP or S3; restores a file, a website or a whole server |
| WAF | Coraza with the OWASP Core Rule Set, set per website to log or block |
| Fail2ban | Bans addresses that repeatedly fail to sign in over SSH, FTP or to the panel |
| Alerts | Email when a site goes down, a disk fills up, a certificate is about to expire or a backup fails |
| NAS | SMB shares with their own accounts, disk health, mounting and formatting |
| Media server | The server's movies, music and photos on TVs and phones in the same network (DLNA/UPnP), with subtitles, covers and seeking; single devices can be blocked. Files are sent as they are, without conversion |
| FTP | FTP over TLS for website accounts, with no extra package; shows who is connected, speed limits, a log per website |
| Cloudflare Tunnel | Publishes websites without a static IP address or open ports |
| Cloudflare DNS | Keeps DNS records on the server's current public address |
| Proxy | HTTP and SOCKS5 proxy with accounts, speed limits and quotas |
| qBittorrent | Downloads to a folder of your choice, which the NAS app can share |
| Harness | Lets the AI assistant carry out long tasks in an isolated container |

## Security

- The web server runs as an unprivileged user. Only `panel-agent` runs as root. It listens on a local socket, checks which user is calling, and accepts a fixed set of typed operations. There is no operation that runs an arbitrary command.
- Passwords are hashed with Argon2. Two-factor authentication (TOTP) can be required for each user.
- The panel is hidden behind a secret path, limits sign-in attempts, and records changes in an audit log.
- Known secrets, IP addresses, domains and email addresses are masked before the AI assistant sends anything to a model.

## Where things are stored

| Path | Content |
|---|---|
| `/opt/panel` | Program files and `VERSION` |
| `/etc/panel/config.toml` | Configuration |
| `/srv/panel` | Websites and databases |
| `/var/lib/panel`, `/var/lib/panel-agent` | State of the panel |

## Troubleshooting

```bash
systemctl status panel-agent panel-web     # are both services running?
journalctl -u panel-web -n 50              # recent messages of the web server
journalctl -u panel-agent -n 50            # recent messages of the agent
```

If you have forgotten the password or the secret path:

```bash
panel() { runuser -u mypanel -- env HOME=/var/lib/panel PANEL_CONFIG=/etc/panel/config.toml /opt/panel/bin/panel-web "$@"; }
panel entrance show
panel admin passwd admin
```
