<p align="center">
  <a href="https://devlifework.github.io/mypanel-releases/"><img src="docs/img/logo.svg" width="72" height="72" alt=""></a>
</p>

<h1 align="center">MyPanel</h1>

<p align="center">
  A self-hosted control panel for Linux servers, written in Rust.<br>
  Websites, databases, containers, firewall, backups and a remote desktop, managed from the browser.
</p>

<p align="center">
  <a href="https://devlifework.github.io/mypanel-releases/">Website</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#features">Features</a> ·
  <a href="#security">Security</a> ·
  <a href="https://github.com/DevLifeWork/mypanel-releases/releases">Releases</a>
</p>

<p align="center">
  <a href="https://github.com/DevLifeWork/mypanel-releases/releases/latest"><img src="https://img.shields.io/github/v/release/DevLifeWork/mypanel-releases?label=release&color=2f6fed" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Debian-12%20%7C%2013-2f6fed" alt="Debian 12 and 13">
  <img src="https://img.shields.io/badge/Ubuntu-22.04%20%7C%2024.04%20%7C%2026.04-2f6fed" alt="Ubuntu 22.04, 24.04 and 26.04">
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
| Operating system | Debian 12 or 13, Ubuntu 22.04, 24.04 or 26.04. Linux Mint 22 and LMDE 7 work as well |
| Architecture | amd64 or arm64 |
| Init system | systemd (containers and WSL without systemd are not supported) |
| Access | root |
| Ports | 8443 for the panel; 80 and 443 for websites; 445 only if you share folders over SMB |

Not supported:

- Debian 11, Ubuntu 20.04 and older: MyPanel needs glibc 2.35 or later.
- Fedora, RHEL, AlmaLinux, Rocky Linux, openSUSE, Arch and Alpine: the installer and several apps rely on `apt`.
- Kali and Debian testing: Docker has no package repository for them.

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
| `MYPANEL_VERSION` | Release to install, for example `v0.1.37`. Default: the latest |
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
| FTP | FTP over TLS for website accounts |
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
