<h1 align="center">Lumen Companion</h1>

<p align="center">A self-hosted AI companion with long-term memory, voice interaction, camera vision, and smart home integration.</p>

![Stars](https://img.shields.io/github/stars/MaKiMe1/lumen-companion?style=social) ![Last commit](https://img.shields.io/github/last-commit/MaKiMe1/lumen-companion) ![Issues](https://img.shields.io/github/issues/MaKiMe1/lumen-companion) ![Top language](https://img.shields.io/github/languages/top/MaKiMe1/lumen-companion)

Lumen Companion is a mirror of the Aion project, a self-hosted AI chat program with a Python FastAPI backend, a set of native-JavaScript web pages, and an Android WebView shell. It runs on your own computer, keeps its data locally, and can be reached from PC and phone browsers over a LAN or over Tailscale. The upstream documentation is written in Chinese; this README summarizes it in English.

## Table of Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

Aion is an AI companion you host yourself. You talk to it in a chat page that works in desktop and mobile browsers at the same time. Conversations, memories, and most settings are stored in a local SQLite database on your computer.

The project combines several subsystems:

- **Chat** with multiple AI backends, including OpenAI-compatible APIs, Google Gemini, and local CLI tools.
- **Long-term memory** built from vector embeddings and periodic summaries.
- **Voice** interaction with wake-word style listening, half-duplex calls, and speech synthesis.
- **Camera vision** from a PC webcam, an ESP32-CAM, or the Android phone camera.
- **Context awareness** from device activity logs and GPS-based location.
- **Extras** such as music playback, EPUB reading, fund monitoring, a chat room, and a text-based role-playing game.

## Features

| Area | Capability |
| --- | --- |
| Access | Shared LAN and Tailscale access; PC and phone browsers at the same time; installable as a PWA |
| Data | Local storage in SQLite; data stays on the host machine |
| Chat | Streaming replies from Hard Flow (SiliconFlow), Google Gemini, AiPro relay, Gemini CLI, and Codex CLI |
| Memory | Embeddings via `gemini-embedding-001` (3072 dimensions) with cosine-similarity retrieval; manual and automatic summaries; anchors and source tracing |
| Voice | WebRTC VAD detection, ASR with SenseVoiceSmall, TTS with CosyVoice2, push-to-talk voice messages |
| Camera | OpenCV background capture, ESP32-CAM remote frame grabbing with dual-camera switching, Android app camera bridge |
| Images | AI image generation through Gemini `gemini-3.1-flash-image-preview` |
| Location | Amap (高德) positioning with a home/outside state machine and POI search |
| Music | Netease Cloud Music search, details, and streaming proxy through `pyncm` |
| Reading | EPUB import, chapter splitting, paragraph annotation, and AI comments |
| Finance | Fund holdings monitoring with `akshare` and a daily scheduled analysis |
| Tools | MCP client for external servers over Streamable HTTP or stdio |
| Chat room | Three-party group chat (user, Aion, and Connor-Codex) with unified timeline and memory |
| Games | "Ghost Forest" TRPG engine with D20 checks, character attributes, and an AI game master |
| Android | WebView shell, foreground push service, native audio, camera, and video recording bridges |

The upstream description also lists smart home integration. The upstream README documents a BLE toy controller in `LittleToy/` as a standalone demo.

## Quick start / Installation

### Prerequisites

- Python 3 on Windows. Several dependencies (`pywin32`, `psutil`) target Windows, and the camera code uses the DirectShow backend.
- Optional: Android Studio, to build the Android shell in `AionApp/`.
- API keys for the AI providers you want to use (see [Configuration](#configuration)).

### Install the Python dependencies

The upstream README lists the following dependencies. No requirements file is included in the tracked files, so install them directly:

```bash
pip install fastapi uvicorn httpx aiosqlite opencv-python Pillow sounddevice numpy webrtcvad-wheels pyncm pywin32 psutil ebooklib beautifulsoup4 lxml akshare chinese-calendar mcp
```

### Get the code

```bash
git clone https://github.com/MaKiMe1/lumen-companion.git
cd lumen-companion
```

### Start the server

On Windows, double-click the launcher in the repository root:

```powershell
.\一键启动.bat
```

The launcher contains an absolute path. If you move the project, edit that path first. A second launcher, `启动壁纸.bat`, opens the animated wallpaper page in Chrome App mode.

### Build the Android shell (optional)

1. Open the `AionApp/` folder in Android Studio.
2. Let Gradle sync. The upstream build targets `compileSdk 34` and `minSdk 24`, with Gradle 8.5, AGP 8.2.2, and OkHttp 4.12.0.
3. Build and run the `app` module on a device.

## Usage

With the server running, open the pages below in a browser on the host or on another device on the same network. Remote access through Tailscale is supported by the upstream project.

| Route | Page | Purpose |
| --- | --- | --- |
| `/` | Home | App icon grid and dock |
| `/chat` | Chat | Main chat page with voice, TTS, music, and debug panel |
| `/settings` | Settings | API key management |
| `/worldbook` | World book | AI and user persona editing |
| `/memory` | Memory | Search, summaries, anchors, and source tracing |
| `/schedule` | Schedule | Reminders and alarms |
| `/camera` | Camera | Preview, zoom, monitoring switch, and settings |
| `/monitor-logs` | Monitor logs | Daily logs with live WebSocket updates |
| `/location` | Location | Status, POI search, and configuration |
| `/activity-logs` | Activity logs | Device activity, filters, and 10-minute summaries |
| `/reading` | Reading | Bookshelf, reader, and AI annotations |
| `/theater` | Theater | Standalone chat with multiple characters |
| `/ghost-forest` | Ghost Forest | TRPG game with D20 dice and an AI game master |

Chat commands that the upstream README documents include `[MUSIC:xxx]`, `[ALARM:...]`, `[REMINDER:...]`, `[Monitor:...]`, `[TOY:x]`, `[查看动态:n]`, and `[视频电话]`. These markers are detected in the model's replies.

## Configuration

- **API keys and models:** managed on the `/settings` page. The model list reference is in `模型预设.txt`.
- **Persona and world setting:** edited on the `/worldbook` page.
- **Paths:** `一键启动.bat` and `启动壁纸.bat` contain absolute paths that must be updated after moving the project.
- **Camera:** settings are read and written on the `/camera` page.
- **Data:** conversations, memories, and

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/MaKiMe1/lumen-companion"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="MaKiMe1/lumen-companion star, fork and clone history" src="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/MaKiMe1/lumen-companion"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="MaKiMe1/lumen-companion sponsor" src="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/MaKiMe1/lumen-companion/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
