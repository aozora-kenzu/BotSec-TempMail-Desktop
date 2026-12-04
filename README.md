<div align="center">

# BotSec TempMail Desktop

**Portable, Frameless, Receive-Only Temporary Email Client for Windows**

[![Latest Release](https://img.shields.io/github/v/release/aozora-kenzu/BotSec-TempMail-Desktop?style=flat-square&color=3b82f6)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/aozora-kenzu/BotSec-TempMail-Desktop/total?style=flat-square&color=22c55e)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest)
[![Portable](https://img.shields.io/badge/Portable-Zero%20Install-10b981?style=flat-square)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest)
[![Built With](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-f97316?style=flat-square&logo=tauri)](https://tauri.app/)
[![License](https://img.shields.io/badge/License-Proprietary-64748b?style=flat-square)](./LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-%40AozoraKZ-26A5E4?style=flat-square&logo=telegram)](https://t.me/AozoraKZ)

**Language:** **English** | [Bahasa Indonesia](./README.id.md)

</div>

---

## Overview

**BotSec TempMail Desktop** is a lightweight, single-executable Windows client designed exclusively for receiving verification emails, OTP codes, and temporary messages through the **BotSec Receive-Only Mail Infrastructure** (`https://temp.botsec.dev`).

Because public web inboxes are intentionally disabled, mailboxes can only be created and read inside this portable application using an authorized **License Key** and **Windows HWID lock**.

---

## Key Features

- **Portable Single `.exe` (Zero Install):** No installer required — copy and run directly on Windows 10 / 11 (x64).
- **Zed-Inspired Frameless Dark UI:** Crisp custom titlebar, `IoskeleyMono` typography, compact collapsible Mailboxes sidebar, thin dark scrollbars, and draggable Inbox / Reader splitter.
- **Smart Alias Presets + Custom Alias:** Generate realistic addresses (`firstname + lastname + number`, `firstname + number`, `lastname + number`, `firstname + lastname`) or define your own custom alias without conflicts.
- **Real-Time Delivery & Auto-Sync Countdown:** Instant incoming mail notifications via **Server-Sent Events (SSE)** with an 8-second fallback sync countdown and manual `Sync` cooldown indicator.
- **One-Click OTP Extraction & Sandboxed Reader:** Automatically detects 4–8 digit verification/OTP codes with a 1-click copy button, renders sanitized HTML inside a strict `<iframe sandbox="">`, and blocks remote tracking pixels.
- **Built-In Auto-Updater (`Update & Restart`):** Checks GitHub Releases automatically on startup (or manually via **About → Check App Update**) and replaces the running executable cleanly in one click.

---

## Download & Quick Start

1. Download the latest release from [**GitHub Releases**](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest):
   - **Standalone Executable:** `BotSec-TempMail-v1.0.2-win-x64.exe` *(run directly)*
   - **Portable Archive:** `BotSec-TempMail-v1.0.2-win-x64.zip` *(extract anywhere and run)*
2. *(Optional)* Verify file integrity with `SHA256SUMS.txt` in PowerShell:
   ```powershell
   Get-FileHash .\BotSec-TempMail-v1.0.2-win-x64.exe -Algorithm SHA256
   ```
3. Launch the application, verify your **License Key** (`BSEC-XXXX-XXXX-XXXX-XXXX`), and click **Connect & Unlock**.
4. Select an active domain, choose an alias format (or enter a custom alias), and click **+ Generate Temp Mail**.

### System Requirements
- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 Runtime *(pre-installed on Windows 11 and modern Windows 10)*
- Active **BotSec TempMail License Key**

---

## Built-In Auto-Update (`Update & Restart`)

You never need to manually re-download new releases:
1. On startup, the app silently checks `GitHub Releases` for newer versions.
2. Click **About** in the top-right titlebar (a green dot indicates when a new release is available) or click **↻ Check App Update**.
3. When a new version is found, click **Update & Restart** — the app downloads the signed release binary, verifies its executable header, swaps the binary seamlessly, and relaunches automatically.

---

## Security & HWID Model

- **Receive-Only Architecture:** Inbound-only mail reception with automatic server-side TTL cleanup; no outbound SMTP surface.
- **Client & Hardware Binding:** API requests enforce verified client signatures over TLS (`https://temp.botsec.dev`), active license tokens, and optional Windows `MachineGuid` SHA-256 HWID locking.
- **HTML & Tracking Protection:** Dangerous tags (`<script>`, `<iframe>`, `<form>`, inline event handlers) are stripped on the server, and external `http(s)` images are blocked by default.

---

## Contact & Licensing

Need a License Key, additional mailbox quota, custom domain routing, or technical support?

- **Developer:** AKZ Team
- **Email:** [aozora@botsec.dev](mailto:aozora@botsec.dev)
- **Website:** [https://botsec.dev](https://botsec.dev)
- **Telegram:** [https://t.me/AozoraKZ](https://t.me/AozoraKZ)

---

<sub>Copyright © 2026 AKZ Team. All rights reserved. See [LICENSE](./LICENSE) for details.</sub>
