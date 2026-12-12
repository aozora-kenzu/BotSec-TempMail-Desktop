<div align="center">

<h1>BotSec TempMail Desktop (v1.0.4)</h1>

<p><strong>Portable, Frameless, Receive-Only Temporary Email Client for Windows</strong><br />
Built with <strong>Rust</strong> + <strong>Tauri v2</strong> &middot; Zed-Inspired Frameless Dark UI &middot; IoskeleyMono</p>

<p>
  <a href="https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases"><img src="https://badges.botsec.dev/github/v/release/aozora-kenzu/BotSec-TempMail-Desktop?logo=github&logoColor=white" alt="Release" /></a>
  <a href="https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/commits/main"><img src="https://badges.botsec.dev/github/last-commit/aozora-kenzu/BotSec-TempMail-Desktop?logo=github&logoColor=white" alt="Last commit" /></a>
</p>

<p>
  <a href="./LICENSE"><img src="https://badges.botsec.dev/badge/License-Proprietary-64748b?logo=github&logoColor=white" alt="License: Proprietary" /></a>
  <a href="https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases"><img src="https://badges.botsec.dev/github/downloads/aozora-kenzu/BotSec-TempMail-Desktop/total?logo=github&logoColor=white" alt="Total downloads" /></a>
  <img src="https://badges.botsec.dev/badge/Windows-10%2F11-0078D4" alt="Windows 10/11" />
  <a href="https://tauri.app/"><img src="https://badges.botsec.dev/badge/Tauri-v2%20%2B%20Rust-F59E0B?logo=tauri&logoColor=white" alt="Tauri v2 + Rust" /></a>
</p>

<p>
  <a href="https://t.me/AozoraKZ"><img src="https://badges.botsec.dev/badge/Telegram-2CA5E0?logo=telegram&logoColor=white" alt="Telegram" /></a>
  <a href="mailto:aozora@botsec.dev"><img src="https://badges.botsec.dev/badge/Email-D14836?logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://botsec.dev"><img src="https://badges.botsec.dev/badge/Website-58a6ff?logo=googlechrome&logoColor=white" alt="Website" /></a>
</p>

**Language:** **English** | [Bahasa Indonesia](./README.id.md)

</div>

---

## Overview

**BotSec TempMail Desktop** is a lightweight, single-executable Windows client designed exclusively for receiving verification emails, OTP codes, and temporary messages through the **BotSec Receive-Only Mail Infrastructure** (`https://temp.botsec.dev`).

Because public web inboxes are intentionally disabled, mailboxes can only be created and read inside this portable application using an authorized **License Key** and **Windows HWID lock**.

---

## Highlights

- **Portable Single `.exe` (Zero Install):** No installer required — copy and run directly on Windows 10 / 11 (x64).
- **Zed-Inspired Frameless Dark UI:** Crisp custom titlebar, `IoskeleyMono` typography, compact collapsible Mailboxes sidebar, thin dark scrollbars, and draggable Inbox / Reader splitter.
- **Smart Alias Presets + Custom Alias:** Generate realistic addresses (`firstname + lastname + number`, `firstname + number`, `lastname + number`, `firstname + lastname`) or define your own custom alias without conflicts.
- **Real-Time Delivery & Auto-Sync Countdown:** Instant incoming mail notifications via **Server-Sent Events (SSE)** with an 8-second fallback sync countdown and manual `Sync` cooldown indicator.
- **One-Click OTP Extraction & Sandboxed Reader:** Automatically detects 4–8 digit verification/OTP codes with a 1-click copy button, renders sanitized HTML inside a strict `<iframe sandbox="">`, and blocks remote tracking pixels.
- **Built-In Auto-Updater (`Update & Restart`):** Checks GitHub Releases automatically on startup (or manually via **About → Check App Update**) and replaces the running executable cleanly in one click.

---

## Security & HWID Model

- **Receive-Only Architecture:** Inbound-only mail reception with automatic server-side TTL cleanup; no outbound SMTP surface.
- **Client & Hardware Binding:** API requests enforce verified client signatures over TLS (`https://temp.botsec.dev`), active license tokens, and optional Windows `MachineGuid` SHA-256 HWID locking.
- **HTML & Tracking Protection:** Dangerous tags (`<script>`, `<iframe>`, `<form>`, inline event handlers) are stripped on the server, and external `http(s)` images are blocked by default.

---

## Portable Setup & Directory Layout

1. Download the latest release from [**GitHub Releases**](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest):
   - **Standalone Executable:** `BotSec-TempMail-v1.0.4-win-x64.exe` *(run directly)*
   - **Portable Archive:** `BotSec-TempMail-v1.0.4-win-x64.zip` *(extract anywhere and run)*
2. *(Optional)* Verify file integrity with `SHA256SUMS.txt` in PowerShell:
   ```powershell
   Get-FileHash .\BotSec-TempMail-v1.0.4-win-x64.exe -Algorithm SHA256
   ```
3. Launch the application, verify your **License Key** (`BSEC-XXXX-XXXX-XXXX-XXXX`), and click **Connect & Unlock**.
4. Select an active domain, choose an alias format (or enter a custom alias), and click **+ Generate Temp Mail**.

### System Requirements
- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 Runtime *(pre-installed on Windows 11 and modern Windows 10)*
- Active **BotSec TempMail License Key**

```text
BotSec-TempMail-Desktop/
├── BotSec-TempMail-v1.0.4-win-x64.exe   # Standalone portable executable (no installer)
└── BotSec-TempMail-v1.0.4-win-x64.zip   # Portable archive (extract anywhere and run)
```

---

## Build, Test & Publish from Source

This repository contains documentation only (`README.md`, `README.id.md`, `LICENSE`) — no application source code or build tooling lives here, so there are no build-from-source commands to run. New versions are distributed as a portable `.exe` / `.zip` via [GitHub Releases](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases).

### CI & Automated Releases
This repository has no CI workflows — releases are published manually.

---

## Solution Architecture

```text
BotSec-TempMail-Desktop/
├── README.md             # English documentation (this file)
├── README.id.md          # Dokumentasi Bahasa Indonesia
└── LICENSE               # Proprietary Software License
```

---

## Support & Links

Need a License Key, additional mailbox quota, custom domain routing, or technical support?

- **Developer:** AKZ Team
- **Email:** [aozora@botsec.dev](mailto:aozora@botsec.dev)
- **Website:** [https://botsec.dev](https://botsec.dev)
- **Telegram:** [https://t.me/AozoraKZ](https://t.me/AozoraKZ)
- **Repository:** [https://github.com/aozora-kenzu/BotSec-TempMail-Desktop](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop)

---

## License

Copyright © 2026 AKZ Team. All rights reserved. See [LICENSE](./LICENSE) for details. This software is proprietary — it is licensed only to authorized license holders.
