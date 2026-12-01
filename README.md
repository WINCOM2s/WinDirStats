<div align="center">

```text
╔══════════════════════════════════════════════════════════════╗
║  🟥🟥🟥🟥🟥🟦🟦🟦🟦  W I N D I R S T A T                     ║
║  🟥🟥🟥🟥🟥🟦🟦🟦🟦  Windows Directory Statistics            ║
║  🟨🟨🟨🟩🟩🟩🟪🟪🟪  Disk Usage Analyzer & Cleanup Utility   ║
╚══════════════════════════════════════════════════════════════╝
```

> **🔍 Visualize your storage. 🧹 Reclaim your disk space. ⚡ Fast & Open Source.**

`⚖️ License: GPL-2.0` • `🪟 Platform: Windows 7 / 8 / 10 / 11` • `💻 Architecture: x64 / arm64 / x86` • `❤️ Open Source`

</div>

---

## ✨ Overview

**WinDirStat** is a lightweight, open-source disk usage statistics viewer and cleanup utility for Microsoft Windows. It scans your drives and turns cluttered folders into clear, interactive visual maps so you can spot space hogs in seconds.

---

## 🎨 Visual Layout Preview

```text
┌─────────────────────────────────────┬────────────────────────┐
│ 📂 Directory Tree                   │ 📊 Extension List      │
│ ├─ 💾 C:\ (256.0 GB) [██████████]   │ ├─ 🎬 .mp4   42.5% 🟥  │
│ │  ├─ 📁 Users       [██████░░░░]   │ ├─ 📦 .iso   21.0% 🟦  │
│ │  ├─ 📁 Windows     [██░░░░░░░░]   │ ├─ 🎮 .pak   15.3% 🟩  │
│ │  └─ 📁 Games       [██░░░░░░░░]   │ └─ 📄 .dll    8.1% 🟨  │
├─────────────────────────────────────┴────────────────────────┤
│ 🗺️ Interactive Treemap                                       │
│ ┌───────────────────────┬───────────────┬──────────────────┐ │
│ │ 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 │ 🟦🟦🟦🟦🟦🟦🟦 │ 🟩🟩🟩🟩🟩🟩🟩🟩 │ │
│ │ 🟥🟥🟥 .mp4 🟥🟥🟥🟥🟥 │ 🟦🟦 .iso 🟦🟦 │ 🟩🟩🟩 .pak 🟩🟩🟩 │ │
│ │ 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 │ 🟦🟦🟦🟦🟦🟦🟦 │ 🟨🟨🟨🟨┬🟪🟪🟪🟪 │ │
│ └───────────────────────┴───────────────┴───────┴──────────┘ │
└──────────────────────────────────────────────────────────────┘
```

---

## 🚀 Key Features

* 🔍 **Multi-Source Scanning** — Analyze local drives, custom folders, network shares, MTP devices, S3-compatible buckets, Azure Blob Storage, and WebDAV.
* 🎨 **Interactive Visuals** — Inspect storage through color-coded **Treemaps**, **Sunburst Charts**, and **Flame Graphs**.
* 📁 **Extension & File Breakdown** — Group storage usage by file type or jump straight to your largest files.
* 👯 **Duplicate Finder & Search** — Detect exact or probable duplicates with fast hashing and filter files by regex, size, owner, or date.
* 🧹 **Built-In Cleanup & Recovery** — Delete, recycle, compress, deduplicate via hardlinks, run custom cleanup scripts, or recover deleted files on NTFS, exFAT, and FAT.
* 📈 **Snapshots & Live Monitoring** — Save or load scan reports (`CSV` / `JSON`), audit permissions, and watch file-system changes in real time.

---

## 💾 Installation

1. 🏪 **Microsoft Store** — Search for **WinDirStat** in the Store for automatic updates.
2. 📦 **Installer (`.msi`)** — Run the installer for `x64`, `arm64`, or `x86` architectures.
3. 🎒 **Portable Mode (`.zip` / `.7z`)** — Extract anywhere and launch directly. Rename the executable to `WinDirStat-portable.exe` to save settings in a local `.ini` file.

---

## ⚡ Quick Start

1. 🛡️ **Launch WinDirStat** *(run as Administrator for ultra-fast NTFS Master File Table scanning)*.
2. 🎯 **Pick a Target** — Choose **All Local Drives**, **Individual Drives**, or a specific **Folder**.
3. 🖱️ **Click to Cross-Highlight** — Select any block in the **Treemap** or folder in the **Directory List** to pinpoint its location.
4. 🗑️ **Clean Up** — Right-click any item to open it in Explorer, inspect properties, compress, or delete it.

---

## ⌨️ Useful Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + O` | 📂 Open drive or folder selection |
| `F5` | 🔄 Refresh selected item |
| `Del` | ♻️ Send selected item to Recycle Bin |
| `Shift + Del` | 🔥 Permanently delete selected item |
| `F9` | 🔍 Show / hide Treemap |

---

## 📜 License

Released under the **GNU General Public License v2.0 (`GPL-2.0`)** ⚖️
