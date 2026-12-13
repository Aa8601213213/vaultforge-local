# VaultForge Local — Destiny 2 Companion Utility

[![Browse & Download Free (Name Your Own Price) on itch.io](https://img.shields.io/badge/Download_on_itch.io-Free_%2F_Name_Your_Own_Price-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://yjynkiaw.itch.io/)

> **Official Download (Free / Name Your Own Price on itch.io):** [https://yjynkiaw.itch.io/](https://yjynkiaw.itch.io/)  
> Portable Windows build is hosted exclusively on **itch.io** ($0 or optional donation to support development). No GitHub binary attachments.

![VaultForge Local Banner](./banner.png)

> **100% offline Destiny 2 Triple-100 Armor Build Solver (DIM CSV), Meta God Roll Reference, and Weekly Reset & Xur countdown utility.**

![Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=for-the-badge)
![Zero Memory Read](https://img.shields.io/badge/Architecture-Zero%20Memory%20%7C%20Zero%20Hooks-2ea44f?style=for-the-badge)

---

## Official Download (One-Time License)

Get the standalone portable Windows `.exe` (9.04 MB, no installer, no subscription, no Overwolf) directly from the official itch.io store page:

**👉 [https://yjynkiaw.itch.io/](https://yjynkiaw.itch.io/)**

---

## Key Features

- **Offline Triple-100 Armor Solver**: Import your `destinyArmor.csv` exported from DIM and solve optimal Mobility / Resilience / Recovery / Discipline / Intellect / Strength combinations locally in milliseconds — zero Bungie API rate-limits or cloud lag.
- **Curated Meta God Roll Reference**: Quick offline lookup for PvE & PvP perk combinations across top seasonal and raid weapons.
- **Weekly Reset & Xur Tracker**: Always-accurate UTC countdowns for Weekly Reset, Daily Reset, Trials of Osiris, and Xur availability.
- **Zero-Bloat Portable Utility**: Standalone ~9 MB native Windows `.exe` with 4K 0-idle-redraw UI and built-in sample CSV exporter.

---

## Quick Hotkeys

| Hotkey | Action |
| :--- | :--- |
| `F5` | Re-run armor solver with current priority stat weights |
| `F6` | Switch between Triple-100 Solver, Meta God Rolls, and Reset Tracker |
| `F8` | Toggle Always-on-Top window pin |

---

## Architecture & Anti-Cheat Compliance

100% offline local CSV processor. Zero Bungie OAuth token required, zero process memory reading, zero BattlEye interaction, zero telemetry.

- **4K 0-Idle-Redraw Engine**: Built with a native Win32/Tkinter dirty-flag loop (`4k_idle_redraws=0`) so your GPU and CPU stay dedicated to frame rates.
- **Portable Single-File Build**: Runs directly from any folder with zero registry pollution and zero background updater services.
- **100% Privacy-First**: No account registration, no analytics beacons, no adware.

---

## System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Display**: Borderless Windowed mode recommended for Always-on-Top HUD overlays (1080p / 1440p / 4K DPI-aware)
- **Footprint**: ~9.04 MB portable executable, < 35 MB RAM

---

## Support & Releases

All official releases, changelogs, and launch devlogs are published exclusively on itch.io:

- **Store Page & Releases**: [https://yjynkiaw.itch.io/](https://yjynkiaw.itch.io/)
- **Bug Reports / Feature Requests**: Open an issue in this repository.
