<p align="center">
  <a href="https://aulac.tech">
    <img src="./assets/aulacbot-hero.png" alt="AULACBOT: Give each bot a job." width="100%">
  </a>
</p>

<h1 align="center">AULACBOT</h1>

<p align="center">
  <strong>Give each AI bot a job.</strong><br>
  Each bot has its own memory, routines, apps, and computer. Run it on your own machine,
  with the model you choose.
</p>

<p align="center">
  <a href="https://app.aulac.tech"><strong>Open the web app</strong></a>
  ·
  <a href="https://github.com/cuong-under/aulacbot-releases/releases"><strong>Browse development builds</strong></a>
  ·
  <a href="https://aulac.tech/docs/"><strong>Read the documentation</strong></a>
</p>

<p align="center">
  <a href="./README.vi-VN.md">Tiếng Việt</a> · English
</p>

> [!WARNING]
> AULACBOT is in active development. There is no stable release yet. The desktop build is an
> unsigned pre-release: Windows shows a SmartScreen warning, and automatic updates are not signed.
> Self-host uses the `edge` pre-release, which tracks `main`; do not use it for production. The
> Android APK is a development build.

## See it in action

[![Watch the AULACBOT demo](./assets/demo-preview.gif)](./assets/demo.mp4)

A bot with a job, its own memory, routines, apps, and a computer it can use. Click the preview
to watch the 13-second demo.

![A bot using its own computer](./assets/demo-computer.webp)

<details>
<summary>More screenshots</summary>

![AULACBOT chat and bot list](./assets/demo-desktop.webp)

</details>

## What you can hand to a bot

- Routines
- Memory
- Computer and browser use
- Private or shared team computers
- Group chats
- Delegation and subagents
- Dashboards and docs you can share by link
- Voice chat and calls
- Any model, with your own keys
- Thousands of app integrations, plus MCP

AULACBOT is a self-hosted alternative to Grok Bot. It is also an alternative to Meta Muse,
OpenAI Dots, Instinct, OpenClaw, Hermes Agent, and Claude Duet.

## Get started

### Use AULACBOT now

- **Web**: [app.aulac.tech](https://app.aulac.tech)
- **Desktop (unsigned dev)**: [AULACBOT v0.27.1](https://github.com/cuong-under/aulacbot-releases/releases/tag/v0.27.1)
- **Android (dev)**: [aulacbot.apk](https://github.com/cuong-under/aulacbot-releases/releases/tag/android)
- **CLI**: [@aulacbot/cli](https://www.npmjs.com/package/@aulacbot/cli)

### Run your own server

AULACBOT runs on Docker. You need Docker Engine, the Compose plugin, curl, and OpenSSL. No
clone or Node install is needed. On Linux, the installer installs Docker for you when run as
root.

```bash
mkdir -p aulacbot && cd aulacbot &&
curl -fsSLO https://github.com/cuong-under/aulacbot-releases/releases/download/edge/install-images.sh &&
AULACBOT_IMAGE_TAG=edge AULACBOT_COMPUTER_IMAGE_TAG=edge AULACBOT_UPDATER_IMAGE_TAG=edge bash install-images.sh
```

This downloads the `edge` pre-release assets and starts the edge images. The installer creates
`.env` with random secrets and preserves an existing `.env` when rerun. Set the same three tags to
`edge` in `.env` so later restarts and the updater use the edge images. Edge tracks `main`; use it
for development and testing only.

Open [http://127.0.0.1:5173](http://127.0.0.1:5173), create an account, and connect a model.
Local Docker computers are on by default. Optional remote providers such as `e2b`, `novita`,
`daytona`, `createos`, `boat`, `boxd`, `instabox`, `digitalocean`, and `railway` use the matching
API key.

There is no stable release yet. Once one exists, the same installer without
`AULACBOT_IMAGE_TAG=edge` will use `latest`, which follows stable releases only. The edge channel
publishes `linux/amd64` and `linux/arm64` images.

For a server, use a VPS with 2 vCPUs and 4 GB of RAM, then put HTTPS in front of port 5173.
The [self-hosting guide](https://aulac.tech/docs/self-host/) covers provider selection,
[production deployment](https://aulac.tech/docs/self-host-production/),
[backups](https://aulac.tech/docs/self-host-backups/), and
[upgrades](https://aulac.tech/docs/self-host-upgrading/).

### Desktop and Android

The latest development build is [AULACBOT v0.27.1](https://github.com/cuong-under/aulacbot-releases/releases/tag/v0.27.1),
with an unsigned Windows installer and Linux AppImage. Windows shows a SmartScreen warning, and
automatic updates are not signed. The Android APK is in its own rolling release:
[releases/tag/android](https://github.com/cuong-under/aulacbot-releases/releases/tag/android).

There is no stable release yet. Use the web app or the self-hosted edge channel if you do not want
an unsigned build.

## Use AULACBOT from another agent (MCP)

AULACBOT is a remote MCP server over Streamable HTTP:

- **Endpoint**: `https://app.aulac.tech/api/mcp`
- **Server card**: `https://aulac.tech/.well-known/mcp/server-card.json`
- **Registry**: `tech.aulac/aulacbot`
- **Guide**: [Bot API and MCP](https://aulac.tech/docs/bot-api/#mcp-server)

Sign in with OAuth, or send an API key as `Authorization: Bearer <key>`. The same API also
serves an [OpenAPI description](https://app.aulac.tech/api/v1/openapi.json) and an
OpenAI-compatible chat endpoint under `/api/v1`.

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

## Release assets

Stable releases are not published yet. The `v0.27.1` pre-release carries the unsigned desktop
installers, and the `edge` pre-release carries the self-host files. When a stable release exists,
each stable release publishes:

- `install-images.sh`: the one-command self-host installer
- Desktop installers
- `releases.json` (stable release index) and `release.json` (edge pointer) for the updater
- `backup-drill.sh`: test an encrypted backup before you rely on it

The Android APK lives in a separate rolling release:
[releases/tag/android](https://github.com/cuong-under/aulacbot-releases/releases/tag/android).

Server images are public on GHCR: `ghcr.io/cuong-under/aulacbot/app`,
`ghcr.io/cuong-under/aulacbot/computer`, and `ghcr.io/cuong-under/aulacbot/updater`.

## Source and license

AULACBOT's source code is private. Published installers, server images, and release assets are
distributed under the [Apache License 2.0](https://aulac.tech/license/) and include the license
and notice files.

Report bugs and installation problems to [hello@aulac.tech](mailto:hello@aulac.tech). Report
security vulnerabilities to [security@aulac.tech](mailto:security@aulac.tech), not in a public
issue.

Learn more and compare AULACBOT with other tools at [aulac.tech](https://aulac.tech).
