<p align="center">
  <a href="https://devlifework.github.io/mypanel-releases/"><img src="docs/img/logo.svg" width="72" height="72" alt=""></a>
</p>

<h1 align="center">MyPanel</h1>

<p align="center">
  Panel quản trị server Linux tự cài trên máy của bạn, viết bằng Rust.<br>
  Quản lý website, database, container, tường lửa, sao lưu và màn hình làm việc từ xa ngay trên trình duyệt.
</p>

<p align="center">
  <b>Tiếng Việt</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://devlifework.github.io/mypanel-releases/">Trang giới thiệu</a> ·
  <a href="#cài-đặt">Cài đặt</a> ·
  <a href="#tính-năng">Tính năng</a> ·
  <a href="#bảo-mật">Bảo mật</a> ·
  <a href="https://github.com/DevLifeWork/mypanel-releases/releases">Các bản phát hành</a>
</p>

<p align="center">
  <a href="https://github.com/DevLifeWork/mypanel-releases/releases/latest"><img src="https://img.shields.io/github/v/release/DevLifeWork/mypanel-releases?label=release&color=2f6fed" alt="Bản mới nhất"></a>
  <a href="#yêu-cầu"><img src="https://img.shields.io/badge/Linux-Debian%20%7C%20Ubuntu%20%7C%20RHEL%20%7C%20Fedora%20%7C%20openSUSE%20%7C%20Arch-2f6fed" alt="Debian, Ubuntu, RHEL, Fedora, openSUSE và Arch"></a>
  <img src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-2f6fed" alt="amd64 và arm64">
</p>

![Trang Websites của MyPanel](docs/img/websites-vi.webp)

Repo này chứa các bản MyPanel đã build sẵn. Mã nguồn nằm ở một repo riêng.

> [!NOTE]
> MyPanel có tiếng Việt và tiếng Anh. Bộ cài sẽ hỏi bạn muốn dùng tiếng nào. Panel theo ngôn ngữ của trình duyệt cho tới khi bạn tự chọn, và nhớ lựa chọn đó cho từng người dùng.

## Cài đặt

Chạy bằng root trên server mới:

```bash
curl -fsSL https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh | bash
```

Nếu máy chưa có `curl`, ví dụ Debian bản tối giản:

```bash
wget -qO- https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh | bash
```

Bộ cài tải bản dành cho kiến trúc của máy, kiểm tra mã SHA-256, cài Docker và các gói hệ thống còn thiếu, rồi chạy hai service của systemd: `panel-agent` và `panel-web`.

### Yêu cầu

| | |
|---|---|
| Hệ điều hành | Mọi bản Linux có systemd 235 trở lên và cài gói bằng `apt`, `dnf`, `zypper` hoặc `pacman`, xem bảng bên dưới |
| Kiến trúc | amd64 hoặc arm64 |
| Hệ thống khởi động | systemd (không chạy được trong container thường và WSL không bật systemd) |
| Quyền | root |
| Cổng | 8443 cho panel; 80 và 443 cho website; 445 chỉ khi bạn chia sẻ thư mục qua SMB |

Từng bản dưới đây đã được cài trên máy ảo mới, rồi thử website, database, SFTP, chia sẻ file, FTP, tường lửa, Fail2ban, Desktop, proxy, sao lưu và triển khai từ Git:

| Họ | Đã thử với |
|---|---|
| Debian | 12, 13, unstable. Bản 10 và 11 cần xem ghi chú bên dưới |
| Ubuntu | 18.04, 20.04, 22.04, 24.04, 26.04 |
| Dựa trên hai họ trên | Kali. Linux Mint 22 và LMDE 7 mới thử cài, chưa thử hết tính năng |
| RHEL | AlmaLinux 8, 9 và 10, Rocky Linux 10, Oracle Linux 9 |
| Fedora | 45 |
| Amazon Linux | 2023 |
| openSUSE | Leap 15.6 và 16, Tumbleweed |
| Arch Linux | bản cập nhật liên tục |

SELinux và AppArmor vẫn được bật. Tất cả đều thử trên amd64; bản arm64 được build từ cùng mã nguồn.

Giới hạn:

- Debian 10 và 11 đã hết hạn hỗ trợ, một phần gói không còn trên các máy chủ tải thông thường. Nếu có gói không tải được, hãy đổi địa chỉ trong `/etc/apt/sources.list` sang `archive.debian.org`.
- Trên RHEL và các bản cùng họ, các gói của Podman có thể xung đột với Docker. Khi đó bộ cài sẽ dừng và cho biết cần gỡ gói nào.
- Nếu firewalld hoặc ufw đang bật, bộ cài mở sẵn cổng của panel và của website trong đó. Cổng của các app khác bạn phải tự mở thêm, trừ khi chuyển hẳn sang tường lửa của MyPanel.

Không hỗ trợ: hệ thống không có systemd (Alpine, Devuan), hệ thống 32-bit, và các bản có systemd quá cũ như RHEL 7, CentOS 7, Debian 9 và Ubuntu 16.04. Các hệ thống dạng image như Fedora Silverblue chỉ chạy được khi đã có sẵn Docker kèm Compose và các công cụ cần thiết.

### Đăng nhập lần đầu

Cài xong, màn hình hiện địa chỉ của panel, tài khoản `admin` và một mật khẩu ngẫu nhiên.

1. Mở đúng địa chỉ được in ra. Cuối địa chỉ là một đường dẫn bí mật, ví dụ `/x2g4djg4hu`; thiếu nó thì mọi yêu cầu đều nhận về lỗi 404.
2. Đăng nhập, đổi mật khẩu và bật xác thực hai bước.

Bộ cài cũng hỏi tên miền. Nếu xin được chứng chỉ Let's Encrypt cho tên miền đó, tức là bản ghi DNS đã trỏ về server và cổng 80, 443 vào được từ Internet, panel sẽ chạy ở `https://<tên-miền>/<đường-dẫn-bí-mật>`. Nếu không, panel chạy ở `http://<ip-server>:8443/<đường-dẫn-bí-mật>` và bạn có thể thêm tên miền sau trong phần cài đặt.

> [!IMPORTANT]
> Với HTTP, mật khẩu của bạn đi qua mạng mà không được mã hoá. Server nào truy cập qua Internet thì hãy dùng tên miền có HTTPS, hoặc đi qua SSH tunnel hay VPN.

### Cài không cần trả lời câu hỏi

Đặt các biến sau để bộ cài không hỏi gì:

| Biến | Giá trị |
|---|---|
| `MYPANEL_VERSION` | Bản muốn cài, ví dụ `v0.1.39`. Mặc định: bản mới nhất |
| `MYPANEL_LANG` | Ngôn ngữ của bộ cài: `vi` hoặc `en` |
| `MYPANEL_DOMAIN` | Tên miền của panel, hoặc `none` để dùng địa chỉ IP |
| `MYPANEL_AI` | Trợ lý AI: `anthropic`, `openai` (mọi API tương thích OpenAI), `claude-cli` hoặc `none` |
| `MYPANEL_AI_KEY`, `MYPANEL_AI_BASE_URL`, `MYPANEL_AI_MODEL` | Khoá API, địa chỉ API và model của trợ lý |

```bash
curl -fsSL https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh \
  | MYPANEL_LANG=vi MYPANEL_DOMAIN=panel.example.com MYPANEL_AI=none bash
```

### Kiểm tra file tải về

Mỗi file nén đều có kèm mã kiểm tra:

```bash
base=https://github.com/DevLifeWork/mypanel-releases/releases/latest/download
curl -fLO $base/mypanel-linux-amd64.tar.gz -fLO $base/mypanel-linux-amd64.tar.gz.sha256
sha256sum -c mypanel-linux-amd64.tar.gz.sha256
```

## Nâng cấp

Trong panel, bấm vào số phiên bản cạnh logo rồi xác nhận cập nhật. Hoặc chạy lại lệnh cài đặt trong terminal.

Cả hai cách đều thay file chương trình và khởi động lại service. Cấu hình, website và dữ liệu được giữ nguyên. Xem phiên bản đang cài bằng lệnh `cat /opt/panel/VERSION`.

Phiên Desktop đang mở lúc nâng cấp vẫn chạy bản cũ cho tới khi bạn kết thúc phiên đó.

## Tính năng

### Có sẵn

- **Website.** Web tĩnh, PHP 7.4 đến 8.5, Node.js 20 đến 24, image Docker bất kỳ hoặc file Compose của bạn. Mỗi website có file, log, thống kê truy cập, tài khoản SFTP và cài đặt HTTPS riêng.
- **HTTPS.** Caddy tự xin và gia hạn chứng chỉ Let's Encrypt. Bạn cũng có thể dùng CA nội bộ hoặc chứng chỉ của mình.
- **Triển khai từ Git.** Repo công khai hoặc riêng tư, lệnh build chạy trong container, tự triển khai khi push, và quay lại bản cũ. Build lỗi thì website vẫn giữ mã đang chạy.
- **Database.** MySQL, MariaDB, PostgreSQL và MongoDB, chạy song song nhiều phiên bản, có hướng dẫn chuyển giữa các phiên bản của cùng một loại.
- **Container.** Mọi container, image và volume trên server, kèm log trực tiếp và mức dùng tài nguyên.
- **Dịch vụ cài sẵn.** WordPress, Ghost, Nextcloud, Immich, Paperless-ngx, Jellyfin, Vaultwarden, n8n, Uptime Kuma, Umami, Gitea, NocoDB, Open WebUI, Stirling PDF và Adminer, mỗi dịch vụ được cài cùng database và tên miền của nó.
- **Tường lửa.** Luật nftables tự hoàn tác sau 60 giây nếu bạn không xác nhận, nên cấu hình nhầm cũng không bị khoá ngoài.
- **Người dùng.** Quản trị viên, và thành viên chỉ thấy những website được giao, với quyền xem hoặc quản lý.
- **Trợ lý AI.** Dùng được với Anthropic, mọi API tương thích OpenAI hoặc model chạy trên máy. Trợ lý không có shell, và bạn quyết định từng công cụ được chạy luôn, phải hỏi trước hay bị cấm.

### App cài thêm

App được cài ngay trong panel. App nào chưa cài thì không chạy gì cả.

| App | Để làm gì |
|---|---|
| Desktop | Màn hình làm việc Linux trên trình duyệt: terminal, file, trình soạn thảo và ứng dụng đồ hoạ như Firefox hay VS Code |
| Sao lưu | Sao lưu mã hoá, chỉ gửi phần thay đổi, sang ổ khác, SFTP hoặc S3; khôi phục một file, một website hoặc cả server |
| WAF | Coraza với bộ luật OWASP Core Rule Set, chọn ghi nhận hay chặn cho từng website |
| Fail2ban | Chặn địa chỉ đăng nhập sai nhiều lần qua SSH, FTP hoặc vào panel |
| Cảnh báo | Gửi email khi website sập, ổ sắp đầy, chứng chỉ sắp hết hạn hoặc sao lưu lỗi |
| NAS | Chia sẻ thư mục qua SMB với tài khoản riêng, xem sức khoẻ ổ đĩa, gắn và định dạng ổ |
| Media server | Phim, nhạc, ảnh của server trên TV, điện thoại trong cùng mạng (DLNA/UPnP), có phụ đề, ảnh bìa, tua; chặn được từng thiết bị. File gửi nguyên bản, không chuyển mã |
| FTP | FTP qua TLS cho tài khoản của website, không cài thêm gói nào; xem ai đang kết nối, giới hạn tốc độ, nhật ký theo website |
| Cloudflare Tunnel | Đưa website ra Internet mà không cần IP tĩnh hay mở cổng |
| Cloudflare DNS | Tự cập nhật bản ghi DNS theo IP công khai hiện tại của server |
| Proxy | Proxy HTTP và SOCKS5 có tài khoản, giới hạn tốc độ và dung lượng |
| qBittorrent | Tải về thư mục bạn chọn, app NAS có thể chia sẻ thư mục đó |
| Harness | Cho trợ lý AI làm những việc dài trong một container cách ly |

## Bảo mật

- Web server chạy bằng user không có đặc quyền. Chỉ `panel-agent` chạy bằng root. Nó nghe trên một socket nội bộ, kiểm tra user nào đang gọi, và chỉ nhận một tập thao tác định sẵn. Không có thao tác nào chạy lệnh tuỳ ý.
- Mật khẩu được băm bằng Argon2. Có thể bắt buộc xác thực hai bước (TOTP) với từng người dùng.
- Panel nằm sau một đường dẫn bí mật, giới hạn số lần đăng nhập và ghi mọi thay đổi vào nhật ký.
- Bí mật đã biết, địa chỉ IP, tên miền và email được che đi trước khi trợ lý AI gửi bất cứ gì cho model.

## Dữ liệu nằm ở đâu

| Đường dẫn | Nội dung |
|---|---|
| `/opt/panel` | File chương trình và `VERSION` |
| `/etc/panel/config.toml` | Cấu hình |
| `/srv/panel` | Website và database |
| `/var/lib/panel`, `/var/lib/panel-agent` | Trạng thái của panel |

## Xử lý sự cố

```bash
systemctl status panel-agent panel-web     # hai service có đang chạy không?
journalctl -u panel-web -n 50              # thông báo gần đây của web server
journalctl -u panel-agent -n 50            # thông báo gần đây của agent
```

Nếu quên mật khẩu hoặc đường dẫn bí mật:

```bash
panel() { runuser -u mypanel -- env HOME=/var/lib/panel PANEL_CONFIG=/etc/panel/config.toml /opt/panel/bin/panel-web "$@"; }
panel entrance show
panel admin passwd admin
```
