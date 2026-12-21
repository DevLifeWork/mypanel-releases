# MyPanel – bản cài sẵn

Bản đã build của MyPanel, panel quản lý server Linux viết bằng Rust: website qua Docker + Caddy (SSL tự động),
database, container, file manager, FTP/SFTP, NAS (SMB), tường lửa nftables, chống dò mật khẩu, trợ lý AI.
Repo này chỉ chứa các bản phát hành; mã nguồn nằm ở repo riêng.

## Cài đặt

Debian 12/13 (amd64 hoặc arm64), chạy bằng root:

```bash
curl -fsSL https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh | bash
```

Debian minimal chưa có `curl`:

```bash
wget -qO- https://github.com/DevLifeWork/mypanel-releases/releases/latest/download/install.sh | bash
```

Script tải `mypanel-linux-<arch>.tar.gz` của bản mới nhất, kiểm tra SHA-256, cài Docker và các gói cần thiết,
rồi chạy `panel-agent` (root) và `panel-web` (www-data). Chọn một phiên bản cụ thể:
`... | MYPANEL_VERSION=v0.1.0 bash`.

## Sau khi cài

```bash
sudo -u www-data PANEL_CONFIG=/etc/panel/config.toml /opt/panel/bin/panel-web admin create admin
ssh -L 8443:127.0.0.1:8443 root@<server>   # rồi mở http://localhost:8443
```

Panel chỉ lắng nghe trên `127.0.0.1:8443`. Muốn vào bằng domain: trang **Cài đặt** → Domain & SSL.

## Nâng cấp

Chạy lại lệnh cài: binary được thay, service khởi động lại, cấu hình và dữ liệu giữ nguyên.
Phiên bản đang chạy: `cat /opt/panel/VERSION`.
