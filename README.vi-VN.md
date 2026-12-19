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
  <a href="https://github.com/cuong-under/aulacbot-releases/releases"><strong>Xem bản phát triển</strong></a>
  ·
  <a href="https://aulac.tech/docs/"><strong>Đọc tài liệu</strong></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · Tiếng Việt
</p>

> [!WARNING]
> AULACBOT đang trong giai đoạn phát triển. Chưa có bản phát hành ổn định. Bản desktop là
> pre-release chưa ký: Windows hiện cảnh báo SmartScreen và tự động cập nhật không được ký.
> Hướng dẫn tự lưu trữ dùng pre-release `edge`, theo dõi nhánh `main`; không dùng cho production.
> APK Android là bản phát triển.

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
- **Desktop (dev, chưa ký)**: [AULACBOT v0.27.1](https://github.com/cuong-under/aulacbot-releases/releases/tag/v0.27.1)
- **Android (dev)**: [aulacbot.apk](https://github.com/cuong-under/aulacbot-releases/releases/tag/android)
- **CLI**: [@aulacbot/cli](https://www.npmjs.com/package/@aulacbot/cli)

### Tự chạy máy chủ

AULACBOT chạy bằng Docker. Bạn cần Docker Engine, Compose plugin, curl và OpenSSL.
Không cần clone mã nguồn hay cài Node. Trên Linux, trình cài đặt sẽ cài Docker giúp bạn
khi chạy bằng quyền root.

```bash
mkdir -p aulacbot && cd aulacbot &&
curl -fsSLO https://github.com/cuong-under/aulacbot-releases/releases/download/edge/install-images.sh &&
AULACBOT_IMAGE_TAG=edge AULACBOT_COMPUTER_IMAGE_TAG=edge AULACBOT_UPDATER_IMAGE_TAG=edge bash install-images.sh
```

Lệnh này tải asset của pre-release `edge` và chạy image edge. Trình cài đặt tạo `.env` với
secret ngẫu nhiên và giữ nguyên `.env` nếu đã có. Đặt cùng ba tag thành `edge` trong `.env` để
các lần khởi động lại và updater dùng image edge. Edge theo dõi nhánh `main`; chỉ dùng để phát
triển và thử nghiệm.

Mở [http://127.0.0.1:5173](http://127.0.0.1:5173), tạo tài khoản và kết nối một mô hình.
Computer Docker cục bộ được bật mặc định. Các nhà cung cấp từ xa tùy chọn như `e2b`,
`novita`, `daytona`, `createos`, `boat`, `boxd`, `instabox`, `digitalocean` và `railway`
dùng API key tương ứng.

Chưa có bản phát hành ổn định. Khi có, trình cài đặt không đặt `AULACBOT_IMAGE_TAG=edge` sẽ
dùng `latest`, tức là chỉ theo bản ổn định. Kênh edge phát hành image cho `linux/amd64` và
`linux/arm64`.

Để chạy trên máy chủ, dùng VPS 2 vCPU và 4 GB RAM, rồi đặt HTTPS trước cổng 5173.
[Hướng dẫn tự lưu trữ](https://aulac.tech/docs/self-host/) có phần chọn nhà cung cấp,
[triển khai production](https://aulac.tech/docs/self-host-production/),
[backup](https://aulac.tech/docs/self-host-backups/) và
[nâng cấp](https://aulac.tech/docs/self-host-upgrading/).

### Desktop và Android

Bản phát triển mới nhất là [AULACBOT v0.27.1](https://github.com/cuong-under/aulacbot-releases/releases/tag/v0.27.1),
với bộ cài Windows và AppImage Linux chưa ký. Windows sẽ hiện cảnh báo SmartScreen và tự động
cập nhật không được ký. APK Android nằm trong release rolling riêng:
[releases/tag/android](https://github.com/cuong-under/aulacbot-releases/releases/tag/android).

Chưa có bản phát hành ổn định. Dùng bản web hoặc kênh self-host edge nếu bạn không muốn bản
chưa ký.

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

Chưa có bản phát hành ổn định. Pre-release `v0.27.1` chứa bộ cài desktop chưa ký, và pre-release
`edge` chứa các tệp self-host. Khi có bản ổn định, mỗi bản phát hành ổn định sẽ có:

- `install-images.sh`: trình cài đặt tự lưu trữ một lệnh
- Bộ cài desktop
- `releases.json` (danh sách bản ổn định) và `release.json` (con trỏ edge) cho updater
- `backup-drill.sh`: kiểm tra bản backup mã hóa trước khi dựa vào nó

APK Android nằm trong release rolling riêng:
[releases/tag/android](https://github.com/cuong-under/aulacbot-releases/releases/tag/android).

Image máy chủ công khai trên GHCR: `ghcr.io/cuong-under/aulacbot/app`,
`ghcr.io/cuong-under/aulacbot/computer` và `ghcr.io/cuong-under/aulacbot/updater`.

## Mã nguồn và giấy phép

Mã nguồn AULACBOT là riêng tư. Bộ cài, image máy chủ và tài nguyên phát hành được phân phối
theo [Apache License 2.0](https://aulac.tech/license/) và có kèm giấy phép cùng tệp notice.

Báo lỗi và vấn đề cài đặt tới [hello@aulac.tech](mailto:hello@aulac.tech). Báo lỗ hổng bảo mật
tới [security@aulac.tech](mailto:security@aulac.tech), không đăng công khai trong issue.

Tìm hiểu thêm và so sánh AULACBOT với các công cụ khác tại [aulac.tech](https://aulac.tech).
