<p align="center">
  <a href="https://aulac.tech">
    <img src="./assets/aulacbot-hero.png" alt="AULACBOT — Midnight Observatory & Bầy Lạc Alive: Give each AI bot a job." width="100%">
  </a>
</p>

<h1 align="center">AULACBOT</h1>

<p align="center">
  <strong>Give each AI bot a job.</strong><br>
  Each bot has its own memory, routines, apps, MCP tools, and dedicated computer.<br>
  Run it on the web, desktop, mobile, or your own server — with the model you choose.
</p>

<p align="center">
  <a href="https://app.aulac.tech"><strong>Open Web App</strong></a>
  ·
  <a href="https://github.com/cuong-under/aulacbot-releases/releases/tag/v0.28.0"><strong>Download Desktop v0.28.0</strong></a>
  ·
  <a href="https://github.com/cuong-under/aulacbot-releases/releases/download/android/aulacbot.apk"><strong>Download Android APK</strong></a>
  ·
  <a href="https://aulac.tech/docs/"><strong>Documentation</strong></a>
</p>

<p align="center">
  <a href="./README.vi-VN.md">Tiếng Việt</a> · <strong>English</strong>
</p>

> [!NOTE]
> AULACBOT is in active development. Desktop builds (`v0.28.0`) are unsigned pre-releases
> (Windows displays a SmartScreen warning and auto-updates are unsigned). The Android APK
> (`1.0.28`) is signed via EAS and supports over-the-air updates. Self-hosting uses the `edge`
> channel tracking `main`.

## Downloads (Latest: `v0.28.0`)

| Platform | Version | Download | Notes |
| --- | --- | --- | --- |
| **Web App** | Live | [app.aulac.tech](https://app.aulac.tech) | Midnight Observatory + Bầy Lạc Alive |
| **Windows Desktop** | `v0.28.0` | [AULACBOT-Setup-0.28.0.exe](https://github.com/cuong-under/aulacbot-releases/releases/download/v0.28.0/AULACBOT-Setup-0.28.0.exe) | Unsigned installer (`SHA256SUMS` included) |
| **Linux Desktop** | `v0.28.0` | [AULACBOT-0.28.0.AppImage](https://github.com/cuong-under/aulacbot-releases/releases/download/v0.28.0/AULACBOT-0.28.0.AppImage) | Unsigned AppImage (`SHA256SUMS` included) |
| **Android APK** | `1.0.28 (12)` | [aulacbot.apk](https://github.com/cuong-under/aulacbot-releases/releases/download/android/aulacbot.apk) | Signed EAS rolling build with OTA updates |
| **CLI** | npm | [@aulacbot/cli](https://www.npmjs.com/package/@aulacbot/cli) | `npx @aulacbot/cli` |

Browse all releases and checksums on the [Releases page](https://github.com/cuong-under/aulacbot-releases/releases).

## Midnight Observatory & Bầy Lạc Alive

AULACBOT `v0.28.0` introduces the **Midnight Observatory** design system across Web, Desktop,
Mobile, and Docs — pairing high-contrast dark obsidian and crisp light boards with **9 Vietnamese
material palettes** (*Đông Sơn, Sơn mài, Gốm chàm, Đất nung, Vải chàm, Lụa sen, Trăng, Rơm, Mực*).

Every bot is represented by one of the **8 living Bầy Lạc pixel mascots** (*Lạc, Quy, Cóc, Trâu,
Chép, Nhện, Bướm, Nghê*): each species breathes out of phase, blinks naturally, tracks your pointer
on web and desktop, performs species-specific animations, reflects live status (`idle`, `working`,
`thinking`, `attention`, `muted`), and reacts playfully when clicked or tapped.

![AULACBOT Web & Desktop — Midnight Observatory Sign-In & 8 Bầy Lạc Alive](./assets/preview-web.png)

![AULACBOT Mobile — Midnight Observatory & Bầy Lạc Alive on Android](./assets/preview-mobile.png)

## What you can hand to a bot

- **Routines & schedules**: recurring jobs with quiet activity receipts and 5-minute undo on internal edits
- **Memory with consolidation**: per-bot memory that deduplicates, refines, and flags contradictions
- **Computer & browser use**: private or shared team computers in Docker or cloud sandboxes
- **Apps, MCP & read-only Postgres**: thousands of integrations, pinned MCP tool definitions with owner approval on schema changes, and read-only PostgreSQL queries from chat or pages
- **Shareable pages & previews**: interactive dashboards, docs, and read-only inline Word (`.docx`) and Excel (`.xlsx`) attachment previews
- **Group chats & subagents**: multi-bot collaboration, delegation, and external-action repeat warnings
- **Voice chat & calls**: live voice conversations alongside text
- **Any model, your own keys**: bring OpenAI, Anthropic, Google, DeepSeek, local models, or any OpenAI-compatible provider

AULACBOT is a self-hosted alternative to Grok Bot, Meta Muse, OpenAI Dots, Instinct, OpenClaw,
Hermes Agent, and Claude Duet.

## Run your own server (Self-host)

AULACBOT runs on Docker (PostgreSQL 18). You need Docker Engine, the Compose plugin, `curl`, and
`openssl` — no source clone or Node install required. On Linux, the installer sets up Docker for
you when run as root.

```bash
mkdir -p aulacbot && cd aulacbot &&
curl -fsSLO https://github.com/cuong-under/aulacbot-releases/releases/download/edge/install-images.sh &&
AULACBOT_IMAGE_TAG=edge AULACBOT_COMPUTER_IMAGE_TAG=edge AULACBOT_UPDATER_IMAGE_TAG=edge bash install-images.sh
```

This downloads the `edge` self-host assets and starts the published GHCR images (`linux/amd64` and
`linux/arm64`). The installer generates random secrets in `.env` on first run and preserves an
existing `.env` on reruns. Keep the three image tags set to `edge` in `.env` so restarts and the
updater track the `edge` channel.

Open [http://127.0.0.1:5173](http://127.0.0.1:5173), create an account, and connect a model.
Local Docker computers are enabled by default; optional remote sandbox providers (`e2b`, `novita`,
`daytona`, `createos`, `boat`, `boxd`, `instabox`, `digitalocean`, `railway`) activate when you
supply their API keys.

For a VPS deployment, start with at least **2 vCPUs and 4 GB RAM** and terminate HTTPS in front of
port `5173`. See the [self-hosting guide](https://aulac.tech/docs/self-host/),
[production deployment](https://aulac.tech/docs/self-host-production/),
[backups](https://aulac.tech/docs/self-host-backups/), and
[upgrades](https://aulac.tech/docs/self-host-upgrading/).

> [!IMPORTANT]
> If you are upgrading a development stack created **before `v0.28.0`**, the internal rebrand
> updated the Postgres private schema (`aulacbot_private`), encryption prefixes (`aul1:`), and API
> key prefixes (`aul_`). Export any accounts or bots you wish to keep before resetting your old
> development volumes.

## Use AULACBOT from another agent (MCP & API)

AULACBOT exposes a remote MCP server over Streamable HTTP:

- **MCP Endpoint**: `https://app.aulac.tech/api/mcp`
- **Server Card**: `https://aulac.tech/.well-known/mcp/server-card.json`
- **Registry ID**: `tech.aulac/aulacbot`
- **Guide**: [Bot API & MCP](https://aulac.tech/docs/bot-api/#mcp-server)

Authenticate via OAuth or `Authorization: Bearer <key>` (`aul_...`). The same API also serves an
[OpenAPI spec](https://app.aulac.tech/api/v1/openapi.json) and an OpenAI-compatible chat endpoint
under `/api/v1`.

## Documentation

- [Documentation home](https://aulac.tech/docs/)
- [Self-hosting](https://aulac.tech/docs/self-host/)
- [Configuration](https://aulac.tech/docs/self-host-configuration/)
- [Models](https://aulac.tech/docs/self-host-models/)
- [Tools and integrations](https://aulac.tech/docs/self-host-integrations/)
- [Computer providers](https://aulac.tech/docs/self-host-sandbox-providers/)
- [Backups](https://aulac.tech/docs/self-host-backups/)
- [Upgrading](https://aulac.tech/docs/self-host-upgrading/)
- [Desktop app](https://aulac.tech/docs/desktop-app/)
- [Mobile app](https://aulac.tech/docs/mobile-app/)

## Release assets & container images

- **Desktop pre-release (`v0.28.0`)**: `AULACBOT-Setup-0.28.0.exe`, `AULACBOT-0.28.0.AppImage`, `latest.yml`, `latest-linux.yml`, `SHA256SUMS`
- **Android rolling release (`android`)**: `aulacbot.apk` (`1.0.28`, build 12)
- **Self-host assets (`edge`)**: `install-images.sh`, `docker-compose.images.yml`, `docker-compose.standalone.yml`, `upgrade-postgres.sh`, `backup-drill.sh`, `release.json`, `LICENSE`, `NOTICE`
- **Public GHCR images**: `ghcr.io/cuong-under/aulacbot/app`, `ghcr.io/cuong-under/aulacbot/computer`, `ghcr.io/cuong-under/aulacbot/updater`

## Source and license

AULACBOT's source repository is private. Published installers, server images, and release assets
are distributed under the [Apache License 2.0](./LICENSE) (see also [NOTICE](./NOTICE) and
[aulac.tech/license](https://aulac.tech/license/)).

Report bugs or installation issues to [admin@aulac.tech](mailto:admin@aulac.tech). Report security
vulnerabilities privately to [security@aulac.tech](mailto:security@aulac.tech).

Learn more at [aulac.tech](https://aulac.tech).
