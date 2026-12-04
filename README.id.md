<div align="center">

# BotSec TempMail Desktop

**Aplikasi Desktop Portable Receive-Only Temp Mail untuk Windows**

[![Latest Release](https://img.shields.io/github/v/release/aozora-kenzu/BotSec-TempMail-Desktop?style=flat-square&color=3b82f6)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/aozora-kenzu/BotSec-TempMail-Desktop/total?style=flat-square&color=22c55e)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square&logo=windows)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest)
[![Portable](https://img.shields.io/badge/Portable-Zero%20Install-10b981?style=flat-square)](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest)
[![Built With](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-f97316?style=flat-square&logo=tauri)](https://tauri.app/)
[![License](https://img.shields.io/badge/License-Proprietary-64748b?style=flat-square)](./LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-%40AozoraKZ-26A5E4?style=flat-square&logo=telegram)](https://t.me/AozoraKZ)

**Bahasa:** [English](./README.md) | **Bahasa Indonesia**

</div>

---

## Ringkasan

**BotSec TempMail Desktop** adalah aplikasi desktop Windows ringan dalam satu file `.exe` portable yang dirancang khusus untuk menerima email verifikasi, kode OTP, dan pesan sementara melalui infrastruktur **BotSec Receive-Only Mail** (`https://temp.botsec.dev`).

Karena inbox web publik dinonaktifkan, seluruh mailbox hanya dapat dibuat dan diakses melalui aplikasi portable ini menggunakan **License Key** resmi dan penguncian **Windows HWID**.

---

## Fitur Utama

- **Portable Single `.exe` (Tanpa Instalasi):** Cukup unduh dan jalankan langsung di Windows 10 / 11 (64-bit).
- **Antarmuka Frameless Dark Bergaya Zed.dev:** Titlebar custom rapi dengan font `IoskeleyMono`, sidebar *Mailboxes* ringkas yang dapat dilipat, scrollbar tipis bertema gelap, serta pemisah Inbox / Reader yang bisa di-drag.
- **Preset Format Alias + Custom Alias:** Buat alamat email realistis (`firstname + lastname + number`, `firstname + number`, `lastname + number`, `firstname + lastname`) atau isi *Custom Alias* sendiri tanpa bentrok.
- **Inbox Real-Time & Indikator Cooldown Sync:** Notifikasi email masuk instan lewat **Server-Sent Events (SSE)** disertai hitung mundur sinkronisasi 8 detik dan cooldown tombol `Sync`.
- **Ekstraksi OTP Satu Klik & Reader Ter-Sandbox:** Mendeteksi kode verifikasi 4–8 digit secara otomatis, merender HTML di dalam `<iframe sandbox="">` yang ketat, dan memblokir tracking pixel eksternal.
- **Auto-Update Bawaan (`Update & Restart`):** Mengecek rilis GitHub secara otomatis saat aplikasi dibuka (atau manual lewat **About → Check App Update**) dan mengganti aplikasi lama dengan versi terbaru dalam satu klik.

---

## Cara Unduh & Mulai Cepat

1. Unduh rilis terbaru dari halaman [**GitHub Releases**](https://github.com/aozora-kenzu/BotSec-TempMail-Desktop/releases/latest):
   - **File Executable Langsung:** `BotSec-TempMail-v1.0.3-win-x64.exe` *(langsung jalankan)*
   - **Arsip Portable ZIP:** `BotSec-TempMail-v1.0.3-win-x64.zip` *(ekstrak lalu jalankan)*
2. *(Opsional)* Verifikasi integritas file dengan `SHA256SUMS.txt` di PowerShell:
   ```powershell
   Get-FileHash .\BotSec-TempMail-v1.0.3-win-x64.exe -Algorithm SHA256
   ```
3. Buka aplikasi, masukkan **License Key** (`BSEC-XXXX-XXXX-XXXX-XXXX`), lalu klik **Connect & Unlock**.
4. Pilih domain aktif, tentukan format alias (atau isi custom alias), dan klik **+ Generate Temp Mail**.

### Kebutuhan Sistem
- Windows 10 atau Windows 11 (64-bit)
- Microsoft Edge WebView2 Runtime *(sudah terpasang bawaan di Windows 11 dan Windows 10 modern)*
- **License Key BotSec TempMail** yang aktif

---

## Pembaruan Otomatis (`Update & Restart`)

Anda tidak perlu mengunduh ulang rilis baru secara manual:
1. Saat dijalankan, aplikasi otomatis memeriksa rilis terbaru di `GitHub Releases`.
2. Klik tombol **About** di pojok kanan atas (titik hijau menandakan ada pembaruan) atau klik **↻ Check App Update**.
3. Jika versi baru tersedia, klik **Update & Restart** — aplikasi akan mengunduh binary terbaru, memvalidasi header executable, mengganti file lama secara otomatis, lalu membuka ulang aplikasi versi baru.

---

## Keamanan & Model HWID

- **Arsitektur Receive-Only:** Hanya menerima email masuk dengan pembersihan otomatis berbasis TTL; tanpa layanan SMTP keluar.
- **Pengikatan Client & Perangkat:** Seluruh permintaan API berjalan di atas HTTPS (`https://temp.botsec.dev`) dengan validasi signature client, token lisensi aktif, serta penguncian hash SHA-256 `MachineGuid` Windows.
- **Sanitasi HTML & Anti-Tracker:** Tag berbahaya (`<script>`, `<iframe>`, `<form>`, event inline) dibersihkan di server dan gambar eksternal `http(s)` diblokir secara default.

---

## Kontak & Lisensi

Butuh License Key, penambahan kuota mailbox, integrasi domain khusus, atau bantuan teknis?

- **Developer:** AKZ Team
- **Email:** [aozora@botsec.dev](mailto:aozora@botsec.dev)
- **Website:** [https://botsec.dev](https://botsec.dev)
- **Telegram:** [https://t.me/AozoraKZ](https://t.me/AozoraKZ)

---

<sub>Copyright © 2026 AKZ Team. All rights reserved. Lihat [LICENSE](./LICENSE) untuk ketentuan penggunaan.</sub>
