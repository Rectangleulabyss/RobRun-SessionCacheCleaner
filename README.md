# 🧹 RobRun-SessionCacheCleaner

<div align="center">

### A C++20 deep session cache, WebView2 token, shader blob, and stale registry trace cleaner with automatic rollback snapshots for Windows 10 & 11.

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/status-active%20development-yellow?style=flat-square" alt="Status">
</p>

<img width="100%" alt="RobRun-SessionCacheCleaner" src="https://i.postimg.cc/vHjH4TGC/banner.png" />

</div>

<p align="center">
  <a href="../../releases/latest/download/RobRun-CacheCleaner.zip">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./button2.svg">
      <img src="./button2.svg" alt="Download RobRun-CacheCleaner" width="340">
    </picture>
  </a>
</p>

<p align="center">
  <a href="../../releases/latest/download/RobRun-CacheCleaner.zip"><b>Direct Download: RobRun-CacheCleaner.zip (Windows x64)</b></a> ·
  <a href="../../releases">All Releases</a> ·
  <a href="../../issues">Report an Issue</a>
</p>

> **Uninstalling a client leaves behind megabytes of hidden AppData caches, WebView2 cookies, crash dumps, and registry tracking IDs.** Sweeps every leftover trace cleanly while creating a `.reg` rollback backup first.

---

## 💻 System requirements

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit (24H2 / 25H2+) |
| **CPU** | 4 cores, x86-64 | 6+ cores, AVX2 |
| **GPU** | DirectX 11 | DirectX 12 |
| **RAM** | 8 GB | 16 GB |
| **Storage** | 50 MB free | NVMe SSD |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> **Close all target launchers and background processes before running.** Locked `.sqlite` or `.ldb` files inside `WebView2` cannot be purged while a background helper process holds a file handle.

## Quick start

1. **Grab** the newest `RobRun-CacheCleaner.zip` from [Releases](../../releases/latest/download/RobRun-CacheCleaner.zip).
2. **Unpack** to a short, clean path — e.g. `C:\Tools\RobRun-CacheCleaner`. Avoid spaces and special characters.
3. **Update your GPU driver** — Windows 10/11 x64 runtime libraries required.
4. **Launch** `RobRun-CacheCleaner.exe`.

The very first run initializes local configuration profiles and diagnostic caches. Subsequent launches load instantaneously from disk.

> [!NOTE]
> **Windows SmartScreen:** Because this is an independent open-source C++20 utility without a commercial EV certificate, Windows SmartScreen may show *"Windows protected your PC"* on first run. Click **More info → Run anyway** after verifying the release archive on [Releases](../../releases).

## Configuration

All config lives in `config/` next to `RobRun-CacheCleaner.exe`.

```text
RobRun-SessionCacheCleaner/
├── RobRun-CacheCleaner.exe
├── config/
│   ├── global.toml          # default runtime settings
│   └── profiles/
│       └── cleanup.toml        # RobRun profile overrides
├── cache/
├── logs/
└── docs/
```

Example `config/profiles/cleanup.toml`:

```toml
[cleanup]
preset            = "deep_session"
purge_appdata     = true
purge_webview2    = true
purge_crashdumps  = true
purge_prefetch    = true

[registry]
clean_stale_keys  = true
backup_before_del = true

[safety]
protect_os_paths  = true

[debug]
log_level         = "info"       # error | warn | info | debug
```

## 🎮 Controls & Shortcuts

| Action | Keyboard | Quick Action |
|---|---|---|
| Toggle telemetry / status | `F1` | Tray Menu -> Status |
| Export diagnostic report | `F12` | Save JSON/LOG Snapshot |
| Refresh hardware / network probe | `F5` | Re-scan Active State |
| Restore stock Windows defaults | `Ctrl + R` | 1-Click Rollback |
| Quit | `Alt + F4` | Tray Menu -> Exit |

## Troubleshooting

<details>
<summary><b>Application won't start / permission prompt</b></summary>

- Extract the entire archive (`RobRun-CacheCleaner.zip`) before running `RobRun-CacheCleaner.exe` — do not launch from inside a temporary ZIP preview.
- Run as **Administrator** when modifying system-wide SMBIOS/WMI, network adapter, or volume serial settings.
- Run with `log_level = "debug"`, then attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Settings reset after a Windows 11 cumulative update</b></summary>

- Major Windows 11 feature updates can reset adapter or telemetry policies back to defaults.
- Re-launch `RobRun-CacheCleaner.exe` and apply your `config/profiles/cleanup.toml` preset again.

</details>

<details>
<summary><b>How to revert all changes back to stock Windows defaults</b></summary>

- Every module creates an automatic `.reg` or `.bin` backup before writing changes.
- Press `Ctrl + R` or click **Restore Stock Defaults** inside `RobRun-CacheCleaner.exe` to revert cleanly.

</details>

## Architecture

```mermaid
flowchart LR
    PROC[Process Handle Guard] --> SCAN[AppData & LocalLow Scanner]
    SCAN --> WEB[WebView2 & Cache Purge]
    SCAN --> SHD[DXCache & CrashDump Cleaner]
    SCAN --> REG[Stale HKCU Key Auditor]
    REG --> BAK[Automatic .REG Snapshot]
    WEB --> RPT[Cleaned Bytes & Keys Summary]
    SHD --> RPT
```

| Module | Responsibility |
|---|---|
| `core/` | C++20 runtime scheduler, backup manager & TOML loader |
| `system/` | WMI, SMBIOS, registry & volume inspection |
| `network/` | Adapter MAC, DNS benchmark & ICMP probe engine |
| `render/` | Low-overhead status UI & telemetry overlay |
| `launcher/` | Profile presets, rollback & diagnostic exporter |

## Roadmap

- [x] C++20 AppData, LocalLow, and WebView2 trace scanner
- [x] RobRun `cleanup.toml` deep session purge rules
- [x] Automatic `.reg` snapshot export before registry cleanup
- [x] CrashDump, WER, and Prefetch leftover cleaner
- [ ] Process handle unlocker for stubborn background helpers
- [ ] Custom user path whitelist/blacklist rules

Track progress in the [issue tracker](../../issues) and [releases page](../../releases).

## Contributing

PRs are welcome — please keep generic system utilities in separate commits from profile presets.

1. Fork the repo and branch off: `git checkout -b feature/my-change`
2. Add or update tests where applicable.
3. Open a PR explaining **what** changed and **how you tested it**.

## Reporting issues

Use the issue tracker and include:

- release version (`robrun-clean-v1.4`),
- CPU, GPU, motherboard, and Windows 10/11 build version,
- your `config/profiles/cleanup.toml` and `logs/latest.log`.

> [!IMPORTANT]
> Do not post private serial keys, personal tokens, or copyrighted files in issues or discussions.

## Credits

- **[Microsoft Win32 Registry & Restart Manager APIs](https://learn.microsoft.com/en-us/windows/win32/)** — Safe file-in-use detection and registry backup

---

**If this project helps you, consider giving it a ⭐**
