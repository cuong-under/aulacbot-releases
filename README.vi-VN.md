<p align="center">
  <a href="https://aulac.tech">
    <img src="./assets/aulacbot-hero.png" alt="AULACBOT — Midnight Observatory & Bầy Lạc Alive: Giao một công việc cho mỗi bot AI." width="100%">
  </a>
</p>

<h1 align="center">AULACBOT</h1>

<p align="center">
  <strong>Giao một công việc thực thụ cho mỗi trợ lý AI.</strong><br>
  Mỗi trợ lý có bộ nhớ, tác vụ định kỳ, ứng dụng, công cụ MCP và máy tính riêng.<br>
  Dùng trên Web, Desktop, Mobile hoặc tự host trên máy chủ của bạn — với bất kỳ mô hình nào.
</p>

<p align="center">
  <a href="https://app.aulac.tech"><strong>Mở Web App</strong></a>
  ·
  <a href="https://github.com/cuong-under/aulacbot-releases/releases/tag/v0.28.0"><strong>Tải Desktop v0.28.0</strong></a>
  ·
  <a href="https://github.com/cuong-under/aulacbot-releases/releases/download/android/aulacbot.apk"><strong>Tải Android APK</strong></a>
  ·
  <a href="https://aulac.tech/vi/docs/"><strong>Tài liệu</strong></a>
</p>

<p align="center">
  <strong>Tiếng Việt</strong> · <a href="./README.md">English</a>
</p>

> [!NOTE]
> AULACBOT đang trong giai đoạn phát triển tích cực. Bản cài Desktop (`v0.28.0`) là pre-release
> chưa ký số (Windows sẽ hiện cảnh báo SmartScreen và tự động cập nhật chưa ký). File Android APK
> (`1.0.28`) đã được ký qua EAS và hỗ trợ cập nhật OTA. Self-host sử dụng kênh `edge` theo dõi `main`.

## Tải về (Mới nhất: `v0.28.0`)

| Nền tảng | Phiên bản | Link tải trực tiếp | Ghi chú |
| --- | --- | --- | --- |
| **Web App** | Live | [app.aulac.tech](https://app.aulac.tech) | Midnight Observatory + Bầy Lạc Alive |
| **Windows Desktop** | `v0.28.0` | [AULACBOT-Setup-0.28.0.exe](https://github.com/cuong-under/aulacbot-releases/releases/download/v0.28.0/AULACBOT-Setup-0.28.0.exe) | Bộ cài chưa ký số (kèm `SHA256SUMS`) |
| **Linux Desktop** | `v0.28.0` | [AULACBOT-0.28.0.AppImage](https://github.com/cuong-under/aulacbot-releases/releases/download/v0.28.0/AULACBOT-0.28.0.AppImage) | AppImage chưa ký số (kèm `SHA256SUMS`) |
| **Android APK** | `1.0.28 (12)` | [aulacbot.apk](https://github.com/cuong-under/aulacbot-releases/releases/download/android/aulacbot.apk) | Bản ký EAS ổn định, hỗ trợ cập nhật OTA |
| **CLI** | npm | [@aulacbot/cli](https://www.npmjs.com/package/@aulacbot/cli) | `npx @aulacbot/cli` |

Xem toàn bộ danh sách phiên bản và mã kiểm tra tại [trang Releases](https://github.com/cuong-under/aulacbot-releases/releases).

## Midnight Observatory & Bầy Lạc Alive

AULACBOT `v0.28.0` mang hệ thống giao diện **Midnight Observatory** đồng nhất trên Web, Desktop,
Mobile và Tài liệu — kết hợp nền tối obsidian sâu và nền sáng sắc nét cùng **9 bảng màu chất liệu
Việt Nam** (*Đông Sơn, Sơn mài, Gốm chàm, Đất nung, Vải chàm, Lụa sen, Trăng, Rơm, Mực*).

Mỗi trợ lý đại diện bởi một trong **8 linh vật pixel Bầy Lạc sống động** (*Lạc, Quy, Cóc, Trâu,
Chép, Nhện, Bướm, Nghê*): thở lệch pha tự nhiên, chớp mắt, liếc theo trỏ chuột trên Web/Desktop,
có cử động giải phẫu riêng cho từng loài, thể hiện rõ trạng thái (`idle`, `working`, `thinking`,
`attention`, `muted`) và phản ứng vui nhộn khi bấm hoặc chạm chọc.

![AULACBOT Web & Desktop — Midnight Observatory & 8 linh vật Bầy Lạc Alive](./assets/preview-web.png)

![AULACBOT Mobile — Midnight Observatory & Bầy Lạc Alive trên Android](./assets/preview-mobile.png)

## Bạn có thể giao cho trợ lý những gì

- **Tác vụ định kỳ & lịch chạy**: chạy tự động với thẻ biên nhận gọn gàng và nút **Hoàn tác (Undo)** trong 5 phút cho chỉnh sửa nội bộ
- **Bộ nhớ thông minh**: tự gộp ghi chú trùng, tinh chỉnh phiên bản và cảnh báo mâu thuẫn
- **Máy tính & trình duyệt riêng**: máy tính cá nhân hoặc dùng chung cho cả nhóm qua Docker hoặc sandbox đám mây
- **Ứng dụng, MCP & Postgres chỉ đọc**: hàng nghìn tích hợp, ghim định nghĩa công cụ MCP (chờ chủ sở hữu duyệt nếu schema thay đổi) và truy vấn PostgreSQL chỉ đọc ngay từ chat hoặc trang
- **Trang chia sẻ & xem trước tài liệu**: tạo dashboard/tài liệu chia sẻ bằng link và xem trước file Word (`.docx`), Excel (`.xlsx`) ngay trong khung chat
- **Chat nhóm & subagent**: nhiều trợ lý phối hợp, ủy quyền công việc và cảnh báo trước khi lặp lại hành động ra ngoài
- **Trò chuyện thoại & gọi điện**: tương tác bằng giọng nói song song với văn bản
- **Mọi mô hình AI với key của bạn**: OpenAI, Anthropic, Google, DeepSeek, mô hình cục bộ hoặc máy chủ tương thích OpenAI

AULACBOT là giải pháp tự lưu trữ thay thế cho Grok Bot, Meta Muse, OpenAI Dots, Instinct, OpenClaw,
Hermes Agent và Claude Duet.

## Tự chạy máy chủ (Self-host)

AULACBOT chạy bằng Docker (PostgreSQL 18). Bạn chỉ cần Docker Engine, Compose plugin, `curl` và
`openssl` — không cần clone mã nguồn hay cài Node. Trên Linux, trình cài đặt có thể tự cài Docker
khi chạy bằng quyền root.

```bash
mkdir -p aulacbot && cd aulacbot &&
curl -fsSLO https://github.com/cuong-under/aulacbot-releases/releases/download/edge/install-images.sh &&
AULACBOT_IMAGE_TAG=edge AULACBOT_COMPUTER_IMAGE_TAG=edge AULACBOT_UPDATER_IMAGE_TAG=edge bash install-images.sh
```

Lệnh này tải bộ tệp self-host của kênh `edge` và chạy image công khai trên GHCR (`linux/amd64` và
`linux/arm64`). Trình cài đặt tự sinh secret ngẫu nhiên trong `.env` ở lần đầu và giữ nguyên `.env`
khi chạy lại. Giữ cả ba tag ở giá trị `edge` trong `.env` để lần khởi động sau và updater bám đúng
kênh `edge`.

Mở [http://127.0.0.1:5173](http://127.0.0.1:5173), tạo tài khoản và kết nối mô hình AI. Máy tính
Docker cục bộ được bật sẵn; các nhà cung cấp sandbox từ xa (`e2b`, `novita`, `daytona`, `createos`,
`boat`, `boxd`, `instabox`, `digitalocean`, `railway`) sẽ kích hoạt khi bạn cấu hình API key.

Khi triển khai lên VPS, nên dùng tối thiểu **2 vCPU và 4 GB RAM**, đặt HTTPS trước cổng `5173`.
Tham khảo [hướng dẫn tự lưu trữ](https://aulac.tech/vi/docs/self-host/),
[triển khai production](https://aulac.tech/vi/docs/self-host-production/),
[sao lưu](https://aulac.tech/vi/docs/self-host-backups/) và
[nâng cấp](https://aulac.tech/vi/docs/self-host-upgrading/).

> [!IMPORTANT]
> Nếu bạn nâng cấp từ stack phát triển tạo **trước `v0.28.0`**, đợt đồng bộ nội bộ đã đổi schema
> riêng Postgres (`aulacbot_private`), tiền tố mã hóa (`aul1:`) và tiền tố API key (`aul_`). Hãy
> xuất (Export) các tài khoản/bot cần giữ trước khi xóa volume dữ liệu cũ để khởi tạo lại sạch.

## Dùng AULACBOT từ agent khác (MCP & API)

AULACBOT cung cấp MCP server từ xa qua Streamable HTTP:

- **Endpoint MCP**: `https://app.aulac.tech/api/mcp`
- **Server card**: `https://aulac.tech/.well-known/mcp/server-card.json`
- **Registry ID**: `tech.aulac/aulacbot`
- **Hướng dẫn**: [Bot API và MCP](https://aulac.tech/vi/docs/bot-api/#mcp-server)

Xác thực bằng OAuth hoặc header `Authorization: Bearer <key>` (`aul_...`). Cùng API này cũng cung
cấp [tài liệu OpenAPI](https://app.aulac.tech/api/v1/openapi.json) và endpoint chat tương thích
OpenAI dưới `/api/v1`.

## Tài liệu

- [Trang chủ tài liệu](https://aulac.tech/vi/docs/)
- [Tự lưu trữ](https://aulac.tech/vi/docs/self-host/)
- [Cấu hình](https://aulac.tech/vi/docs/self-host-configuration/)
- [Mô hình AI](https://aulac.tech/vi/docs/self-host-models/)
- [Công cụ và tích hợp](https://aulac.tech/vi/docs/self-host-integrations/)
- [Nhà cung cấp máy tính](https://aulac.tech/vi/docs/self-host-sandbox-providers/)
- [Sao lưu](https://aulac.tech/vi/docs/self-host-backups/)
- [Nâng cấp](https://aulac.tech/vi/docs/self-host-upgrading/)
- [Ứng dụng Desktop](https://aulac.tech/vi/docs/desktop-app/)
- [Ứng dụng Di động](https://aulac.tech/vi/docs/mobile-app/)

## Tài nguyên phát hành & Container Images

- **Desktop pre-release (`v0.28.0`)**: `AULACBOT-Setup-0.28.0.exe`, `AULACBOT-0.28.0.AppImage`, `latest.yml`, `latest-linux.yml`, `SHA256SUMS`
- **Android rolling release (`android`)**: `aulacbot.apk` (`1.0.28`, build 12)
- **Bộ tệp self-host (`edge`)**: `install-images.sh`, `docker-compose.images.yml`, `docker-compose.standalone.yml`, `upgrade-postgres.sh`, `backup-drill.sh`, `release.json`, `LICENSE`, `NOTICE`
- **Image máy chủ công khai trên GHCR**: `ghcr.io/cuong-under/aulacbot/app`, `ghcr.io/cuong-under/aulacbot/computer`, `ghcr.io/cuong-under/aulacbot/updater`

## Mã nguồn và giấy phép

Mã nguồn AULACBOT là riêng tư. Bộ cài đặt, image máy chủ và tài nguyên phát hành được phân phối
theo [Apache License 2.0](./LICENSE) (xem thêm [NOTICE](./NOTICE) và
[aulac.tech/license](https://aulac.tech/license/)).

Báo lỗi hoặc sự cố cài đặt tới [admin@aulac.tech](mailto:admin@aulac.tech). Báo cáo lỗ hổng bảo
mật riêng tư qua [security@aulac.tech](mailto:security@aulac.tech).

Tìm hiểu thêm tại [aulac.tech](https://aulac.tech).
