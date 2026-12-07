<div align="center">

<img src="assets/logo.png" alt="Logo Classic Portal Desktop" width="128" height="128" />

# Classic Portal Desktop

**Hub Emulasi Multi-Konsol Pure-Rust Bergaya PlayStation 5 untuk Windows**
*Dari NES hingga PlayStation 4 — 44 sistem dalam satu antarmuka konsol siap pakai.*

[![Rilis Terbaru](https://img.shields.io/github/v/release/examinis-heaven/Classic-Portal-Desktop-Releases?include_prereleases&style=for-the-badge&color=0070D1&label=Rilis)](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases)
[![Total Unduhan](https://img.shields.io/github/downloads/examinis-heaven/Classic-Portal-Desktop-Releases/total?style=for-the-badge&color=0A84FF&label=Unduhan)](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=for-the-badge&logo=windows)](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases)
[![Engine](https://img.shields.io/badge/Engine-Pure%20Rust-DEA584?style=for-the-badge&logo=rust)](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases)

**[Unduh v0.1.0-alpha.1 (.exe)](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases/download/v0.1.0-alpha.1/Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.exe)** · **[ZIP Portabel](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases/download/v0.1.0-alpha.1/Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.zip)** · **[Semua Rilis](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases)** · **[Lapor Bug](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/issues)**

[English](README.md) | Bahasa Indonesia

</div>

---

> [!NOTE]
> Repositori publik ini khusus untuk **rilis resmi siap pakai (`.exe` / `.zip`), catatan rilis, dan pelaporan bug** Classic Portal Desktop. Source code dikelola di repositori privat.

## Unduh

| Paket | Ukuran | Keterangan |
|---|---:|---|
| **[Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.exe](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases/download/v0.1.0-alpha.1/Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.exe)** | 19,1 MB | **Disarankan** — File `.exe` tunggal siap klik & langsung jalan tanpa jendela CMD. |
| **[Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.zip](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases/download/v0.1.0-alpha.1/Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.zip)** | 8,8 MB | Arsip portabel berisi `classic-portal.exe` dan dokumentasi. |
| **[SHA256SUMS.txt](https://github.com/examinis-heaven/Classic-Portal-Desktop-Releases/releases/download/v0.1.0-alpha.1/SHA256SUMS.txt)** | — | Checksum SHA-256 untuk verifikasi keaslian file. |

### Mulai Cepat
1. **Unduh & Jalankan** `Classic-Portal-Desktop-v0.1.0-alpha.1-windows-x64.exe` (tanpa instalasi).
2. **Tambahkan Folder ROM** di `Settings → Library` (misal `D:\Games` atau drive berisi folder `ps4`, `ps3`, `ps2`, `psp`, `psx`, `snes`, `nes`, dll.).
3. **Langsung Main** — Classic Portal otomatis memindai game, mengunduh cover `.avif` resmi, memasang core & emulator di background, dan mengatur kontroler Anda.

---

## Fitur Utama

- **Tampilan Konsol Fullscreen Bergaya PS5** — Latar partikel aurora hidup, hero artwork full-bleed halus, dock cover animasi, dan ikon vektor Phosphor.
- **All-in-One Otomatis** — Otomatis mengunduh & mengatur core Libretro serta emulator desktop portabel (`shadPS4`, `RPCS3`, `PCSX2`, `PPSSPP`, `RMG`, `Flycast`, `Azahar`, `Cemu`) dan firmware resmi Sony `PS3UPDAT.PUP` di satu folder terpusat.
- **Dukungan Kontroler Universal** — Driver raw-HID bawaan untuk **DualShock 4** (termasuk Bluetooth Enhanced `0x11`) & **DualSense**, **Xbox / XInput**, **PS2/PS3 USB**, serta sinkronisasi otomatis profil stik di RPCS3 & PCSX2.
- **Kombinasi Keluar Game Universal** — Tahan **`Share (Select) + Options (Start)`** selama `0,6 detik` di game mana pun untuk menutup game dengan aman dan kembali ke Menu Utama.
- **Pencarian Cover 4-Tahap Terverifikasi** — Cek koneksi internet terlebih dahulu, lalu mengambil Box Art asli (Libretro Thumbnails → LaunchBox `Box - Front` → Wikipedia → pencarian web ketat) dan mengompresi ke `.avif` ringan.

---

## Kontrol

| PlayStation | Xbox | Keyboard | Fungsi |
|---|---|---|---|
| **D-Pad / Analog Kiri** | **D-Pad / Analog Kiri** | **Tombol Panah** | Navigasi game & menu |
| **L1 / R1** | **LB / RB** | **Tab** | Ganti filter konsol |
| **Cross (`×`)** | **A** | **Enter** | Mainkan / Pilih |
| **Circle (`○`)** | **B** | **Backspace / Esc** | Kembali |
| **Triangle (`△`)** | **Y** | **I** | Detail Game & Save |
| **Square (`□`)** | **X** | **F** | Favorit |
| **Tahan `Share + Options` (0,6d)** | **Tahan `View + Menu` (0,6d)** | **Shift + Esc / Alt + Q** | **Keluar game & kembali ke Menu Utama** |
| — | — | **`F11` / `F12`** | Toggle Fullscreen / Diagnostics HUD |

---

## Catatan Legal
Classic Portal Desktop **tidak** menyertakan ROM game berhak cipta maupun file BIOS/firmware proprietary milik pabrikan konsol. Pengguna wajib menyediakan ROM dan file BIOS hasil dump legal milik sendiri.

---

<div align="center">
<sub>Dikembangkan oleh <strong>Classic Project</strong> · Dibangun dengan Rust & egui</sub>
</div>
