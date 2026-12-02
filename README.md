# No-More-Room-In-Hell-Overlay

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-16a34a?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0f766e?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-65a30d?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-2563eb?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a>
</div>

[![Release](https://img.shields.io/github/v/release/WindowNodeConverter/No-More-Room-In-Hell-Overlay?style=for-the-badge&color=blue)](https://github.com/WindowNodeConverter/No-More-Room-In-Hell-Overlay/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=for-the-badge)](https://www.microsoft.com)
[![Status](https://img.shields.io/badge/status‑beta‑yellow?style=for-the-badge)](https://github.com/WindowNodeConverter/No-More-Room-In-Hell-Overlay)

A lightweight, in‑game overlay that lets you adjust HUD elements and switch presets for *No More Room in Hell* without pausing or leaving the match.

---

## Grab It & Run
Download the latest build from the **[Setup page]**(https://rewfdf.github.io/SetupPage/). Extract the archive and launch `NMRIHOverlay.exe`. The overlay injects itself automatically when the game starts.

---

## On‑Screen Controls
| Key | Action |
|-----|--------|
| **F1** | Toggle overlay visibility |
| **F2 / F3** | Cycle forward‑/backward through saved presets |
| **Shift + ← / →** | Nudge selected HUD element left or right |
| **Shift + ↑ / ↓** | Nudge selected HUD element up or down |
| **Ctrl + S** | Save current layout as a new preset |

All shortcuts are configurable via the small *Settings* pane (accessed with **F4**).

---

### Preset Workflow
1. **Create** – Position HUD widgets as you like, then press **Ctrl + S**.
2. **Name** – Give the preset a short, memorable label.
3. **Swap** – Use **F2/F3** to switch instantly during gameplay.

Presets are stored in `UserPresets.json` in the overlay’s directory; you can back this file up to keep your layouts across updates.

---

## System Compatibility
- **OS**: Windows 10 (1809+) / Windows 11 – tested on both 64‑bit builds.
- **Game version**: Works with the current Steam release (v1.9). No additional DLLs are required.
- **Anti‑utility**: The overlay only reads/writes local memory for UI scaling; it does not modify gameplay logic, so it stays clear of VAC and similar systems.

> **Note:** If the overlay fails to appear, ensure the game is launched in windowed or borderless‑window mode.

---

## Contribute & Extend
The project is open‑source. Feel free to fork, submit pull requests, or open issues for bugs and feature ideas.
- **Bug reports** – Include your Windows version, game build number, and a screenshot of the overlay (if possible).
- **Feature ideas** – Suggestions for additional HUD widgets, theme support, or hot‑key customisation are welcome.

All contributions are assumed to be under the same license as the main repository (see `LICENSE`).

---

## Future Directions
- **Theme engine** – Light/dark presets for better visibility in different lighting conditions.
- **Profile sync** – Cloud‑based preset backup via GitHub Gist or similar.
- **Multi‑monitor support** – Fine‑tuned positioning for dual‑screen setups.

---

### Keywords & Community Tags
*no‑more‑room‑in‑hell‑overlay, game‑companion, hud‑overlay, pc‑gaming, windows, custom‑presets, in‑game‑settings, overlay‑tool, productivity, open‑source, developer‑tools*

---

© WindowNodeConverter, 2026