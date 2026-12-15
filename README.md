# Aurelia Download Manager

**Hyper-Speed Multi-Stream Download Accelerator & All-in-One Media Studio for Windows**

Developed by **[AditSoft Technologies Ltd](https://aditsoftcare.com)** • **v1.0.0** • **Windows 10 / Windows 11 (64-bit)**

---

## Overview

**Aurelia Download Manager** is a native Windows desktop download accelerator and universal media converter engineered to maximize your full internet bandwidth and streamline daily file management. Built with a clean, responsive SaaS Live-Metric Dashboard that adapts smoothly from compact laptops to 4K monitors, Aurelia captures, accelerates, organizes, and converts videos, music, images, documents, and software packages in seconds.

---

## Key Features

### ⚡ Hyper-Speed Download Engine
* **32-Stream Adaptive Acceleration:** Splits files into up to 32 parallel byte-range connections with dynamic work-stealing, large kernel receive buffers, and instant sparse file pre-allocation.
* **Simultaneous Batch Downloading:** Download multiple files concurrently without waiting in a single-file queue, complete with Pause, Resume, and automatic network drop recovery.
* **Instant `100%` Completion:** Uses direct byte-offset file writing and hardware-fast `-c copy` FFmpeg muxing so completed downloads finalize immediately without stalling at `100%`.

### 🌐 Smart Web & Playlist Capture (`Aurelia Download Capture`)
* **2-Step IDM-Style Video Capture:** Click **Download with Aurelia** on web video players to view clean, deduplicated video resolutions (`4K`, `2K`, `1080p`, `720p`, `480p`, `360p` MP4) and audio options (`320 kbps` / `192 kbps` MP3) with combined file sizes, then confirm in the pop-up dialog.
* **Selective Playlist Song Picker:** Automatically detects playlist URLs and lets you choose individual tracks or full albums instead of downloading unwanted videos.
* **Universal Floating Drop Zone:** Drag and drop video links, audio streams, high-resolution images, PDFs, or software archives directly onto the desktop Drop Zone for instant categorization.

### 🎬 Built-In Media Studio (40+ Format Batch Converter)
* **Parallel Multi-File Conversion:** Batch-convert multiple audio, video, and image files simultaneously across **40+ formats**:
  * **Audio:** `MP3`, `WAV`, `AAC`, `M4A`, `FLAC`, `OGG`, `OPUS`, `AMR`
  * **Video:** `MP4`, `MKV`, `3GP`, `AVI`, `MOV`, `WEBM`, `WMV`, `GIF`
  * **Images:** `PNG`, `JPG`, `WEBP`, `BMP`, `ICO`, `TIFF`
* **Speaker & Car-Stereo Ready MP3 Engine:** Encodes universal `44.1 kHz` Stereo `.mp3` files with ID3v2.3 tags and optional volume normalization for car stereos, woofers, and mobile devices.

### 📊 Live SaaS Dashboard & Automatic File Organization
* **Real-Time Telemetry:** Displays live `MB/s` and `Mbps` transfer rates, active parallel stream counts, session/lifetime transfer totals, and a live 60-second throughput sparkline chart.
* **Automatic Category Folders:** Sorts completed downloads straight into dedicated folders under `Downloads\Aurelia Download Manager\`:
  * `Video` • `Music` • `Documents` • `Programs` • `Compressed` • `Images` • `General`
* **Duplicate Protection & Silent System Tray Mode:** Alerts you before re-downloading existing files and runs quietly in the Windows System Tray with optional Windows startup launch.

---

## Installation (Windows 10 / 11 — 64-Bit)

1. Download **`AureliaDownloadManager_Setup.exe`** from [https://aditsoftcare.com](https://aditsoftcare.com) or the [Releases](../../releases) page.
2. Double-click **`AureliaDownloadManager_Setup.exe`** *(if Windows SmartScreen appears on a new release, click **More info** → **Run anyway**)* and follow the setup wizard.
3. *(Optional)* **Connect the Chrome / Edge Browser Extension:**
   * Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode** in the top-right corner.
   * Click **Load unpacked** and select `C:\Program Files\Aurelia Download Manager\browser_extension`.
   * Pin **Aurelia Download Capture** to your browser toolbar.

---

## Building From Source (Developers)

### Prerequisites
* Windows 10/11 (64-bit)
* Python 3.11+
* Inno Setup 6 (`ISCC.exe`) for building the Windows installer

### Setup & Run
```powershell
# 1. Create and activate virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Aurelia Download Manager
python -m download_manager
```

### Run Tests & Build Windows Installer
```powershell
# Run automated test suite
pytest

# Build standalone executable and Inno Setup installer (Output\AureliaDownloadManager_Setup.exe)
.\build.ps1
```

---

## System Requirements
* **OS:** Windows 10 or Windows 11 (64-bit)
* **RAM:** 4 GB minimum (8 GB recommended for parallel 4K conversions)
* **Disk Space:** 250 MB free for installation

---

## License & Support
* **License:** Proprietary — see [`LICENSE.txt`](LICENSE.txt) and [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).
* **Publisher:** AditSoft Technologies Ltd (Kampala, Uganda)
* **Website:** [https://aditsoftcare.com](https://aditsoftcare.com)
* **Support:** `support@Aditsoftcare.com`
