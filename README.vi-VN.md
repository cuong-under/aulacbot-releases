<p align="center">
  <a href="https://aulac.tech">
    <img src="./assets/aulacbot-hero.png" alt="AULACBOT: Giao một công việc cho mỗi bot." width="100%">
  </a>
</p>

<h1 align="center">AULACBOT</h1>

<p align="center">
  <strong>Giao một công việc cho mỗi bot AI.</strong><br>
  Mỗi bot có bộ nhớ, routine, ứng dụng và computer riêng. Chạy trên máy của bạn,
  với mô hình do bạn chọn.
</p>

<p align="center">
  <a href="https://app.aulac.tech"><strong>Mở bản web</strong></a>
  ·
  <a href="https://github.com/cuong-under/aulacbot-releases/releases/latest"><strong>Tải desktop và Android</strong></a>
  ·
  <a href="https://aulac.tech/docs/"><strong>Đọc tài liệu</strong></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · Tiếng Việt
</p>

## Xem AULACBOT hoạt động

[![Xem demo AULACBOT](./assets/demo-preview.gif)](./assets/demo.mp4)

Mỗi bot có một công việc, bộ nhớ, routine, ứng dụng và computer riêng. Bấm vào ảnh xem trước
để xem video demo dài 13 giây.

![Một bot đang dùng computer của riêng nó](./assets/demo-computer.webp)

<details>
<summary>Ảnh chụp thêm</summary>

![Giao diện chat và danh sách bot của AULACBOT](./assets/demo-desktop.webp)

</details>

## Bạn có thể giao cho bot những gì

- Routine
- Bộ nhớ
- Dùng computer và trình duyệt
- Computer riêng hoặc dùng chung cho cả nhóm
- Chat nhóm
- Giao việc và subagent
- Dashboard và tài liệu chia sẻ bằng link
- Chat thoại và gọi điện
- Bất kỳ mô hình nào, với key của bạn
- Hàng nghìn tích hợp ứng dụng, cùng MCP

AULACBOT là lựa chọn tự lưu trữ thay cho Grok Bot. Bạn cũng có thể dùng AULACBOT thay cho
Meta Muse, OpenAI Dots, Instinct, OpenClaw, Hermes Agent và Claude Duet.

## Bắt đầu

### Dùng AULACBOT ngay

- **Web**: [app.aulac.tech](https://app.aulac.tech)
- **Desktop và Android**: [bản phát hành mới nhất](https://github.com/cuong-under/aulacbot-releases/releases/latest)
- **CLI**: [@aulacbot/cli](https://www.npmjs.com/package/@aulacbot/cli)

### Tự chạy máy chủ

AULACBOT chạy bằng Docker. Bạn cần Docker Engine, Compose plugin, curl và OpenSSL.
Không cần clone mã nguồn hay cài Node. Trên Linux, trình cài đặt sẽ cài Docker giúp bạn
khi chạy bằng quyền root.

```bash
mkdir -p aulacbot && cd aulacbot &&
curl -fsSLO https://github.com/cuong-under/aulacbot-releases/releases/latest/download/install-images.sh &&
bash install-images.sh
```

Trình cài đặt tải các tệp Compose, tạo `.env` với secret ngẫu nhiên và khởi động AULACBOT.
Nếu `.env` đã có, trình cài đặt giữ nguyên.

Mở [http://127.0.0.1:5173](http://127.0.0.1:5173), tạo tài khoản và kết nối một mô hình.
Computer Docker cục bộ được bật mặc định. Các nhà cung cấp từ xa tùy chọn như `e2b`,
`novita`, `daytona`, `createos`, `boat`, `boxd`, `instabox`, `digitalocean` và `railway`
dùng API key tương ứng.

Phải có một bản phát hành ổn định; quá trình cài đặt không tự chuyển sang bản main. Bản cài
mới dùng tag `latest`, với image cho `linux/amd64` và `linux/arm64`.

Để chạy trên máy chủ, dùng VPS 2 vCPU và 4 GB RAM, rồi đặt HTTPS trước cổng 5173.
[Hướng dẫn tự lưu trữ](https://aulac.tech/docs/self-host/) có phần chọn nhà cung cấp,
[triển khai production](https://aulac.tech/docs/self-host-production/),
[backup](https://aulac.tech/docs/self-host-backups/) và
[nâng cấp](https://aulac.tech/docs/self-host-upgrading/).

### Desktop và Android

Tải bản phát hành mới nhất cho Windows, Linux, macOS hoặc Android. Trên Linux, AppImage cần
FUSE 2. Bản phân phối chỉ có FUSE 3 có thể chạy bằng:

```bash
chmod +x AULACBOT-*.AppImage
./AULACBOT-*.AppImage --appimage-extract-and-run
```

## Dùng AULACBOT từ agent khác (MCP)

AULACBOT là MCP server từ xa qua Streamable HTTP:

- **Endpoint**: `https://app.aulac.tech/api/mcp`
- **Server card**: `https://aulac.tech/.well-known/mcp/server-card.json`
- **Registry**: `tech.aulac/aulacbot`
- **Hướng dẫn**: [Bot API và MCP](https://aulac.tech/docs/bot-api/#mcp-server)

Đăng nhập bằng OAuth, hoặc gửi API key qua `Authorization: Bearer <key>`. API này cũng có
[OpenAPI description](https://app.aulac.tech/api/v1/openapi.json) và endpoint chat tương thích
OpenAI dưới `/api/v1`.

## Tài liệu

- [Trang tài liệu](https://aulac.tech/docs/)
- [Tự lưu trữ](https://aulac.tech/docs/self-host/)
- [Cấu hình](https://aulac.tech/docs/self-host-configuration/)
- [Mô hình](https://aulac.tech/docs/self-host-models/)
- [Công cụ và tích hợp](https://aulac.tech/docs/self-host-integrations/)
- [Nhà cung cấp computer](https://aulac.tech/docs/self-host-sandbox-providers/)
- [Backup](https://aulac.tech/docs/self-host-backups/)
- [Nâng cấp](https://aulac.tech/docs/self-host-upgrading/)
- [Ứng dụng desktop](https://aulac.tech/docs/desktop-app/)
- [Ứng dụng di động](https://aulac.tech/docs/mobile-app/)

## Tài nguyên phát hành

Mỗi bản phát hành ổn định có:

- `install-images.sh`: trình cài đặt tự lưu trữ một lệnh
- Bộ cài desktop và APK Android
- `releases.json` (danh sách bản ổn định) và `release.json` (con trỏ edge) cho updater
- `backup-drill.sh`: kiểm tra bản backup mã hóa trước khi dựa vào nó

Image máy chủ công khai trên GHCR: `ghcr.io/cuong-under/aulacbot/app`,
`ghcr.io/cuong-under/aulacbot/computer` và `ghcr.io/cuong-under/aulacbot/updater`.

## Mã nguồn và giấy phép

Mã nguồn AULACBOT là riêng tư. Bộ cài, image máy chủ và tài nguyên phát hành được phân phối
theo [Apache License 2.0](https://aulac.tech/license/) và có kèm giấy phép cùng tệp notice.

Báo lỗi và vấn đề cài đặt tới [hello@aulac.tech](mailto:hello@aulac.tech). Báo lỗ hổng bảo mật
tới [security@aulac.tech](mailto:security@aulac.tech), không đăng công khai trong issue.

Tìm hiểu thêm và so sánh AULACBOT với các công cụ khác tại [aulac.tech](https://aulac.tech).
