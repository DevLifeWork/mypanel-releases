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

Không cần chạy thêm lệnh nào: cuối quá trình cài, script in địa chỉ panel, tài khoản `admin` và mật khẩu
ngẫu nhiên. Script hỏi domain cho panel: Let's Encrypt cấp được chứng chỉ (DNS đã trỏ về server, cổng 80/443
thông) thì dùng `https://domain/<đường-dẫn-bảo-mật>`, không thì `http://IP:8443/<đường-dẫn-bảo-mật>`.
Thiếu đường dẫn bảo mật mọi URL đều trả 404. Sau khi đăng nhập nên đổi mật khẩu và bật 2FA.

Cài không hỏi gì: `... | MYPANEL_DOMAIN=panel.example.com MYPANEL_AI=none bash` (`MYPANEL_DOMAIN=none`: dùng IP).

## Nâng cấp

Chạy lại lệnh cài: binary được thay, service khởi động lại, cấu hình và dữ liệu giữ nguyên.
Phiên bản đang chạy: `cat /opt/panel/VERSION`.
