<p align="center">
  <a href="#overview">Overview</a> · <a href="#modules">Modules</a> · <a href="#setup">Setup</a> · <a href="#faq">FAQ</a> · <a href="#notes">Release notes</a>
</p>

<h1 align="center">VANTA</h1>
<p align="center"><sub><b>CS2 CHEAT</b> · v2.6.1 · BUILD 20.12.2026</sub></p>

<p align="center">
  <img src="https://img.shields.io/badge/build-2.6.1-C0FF48?style=flat-square" alt="build: 2.6.1">
  <img src="https://img.shields.io/badge/game-CS2-f59e0b?style=flat-square" alt="game: CS2">
  <img src="https://img.shields.io/badge/anti--cheat-VAC_bypass-22c55e?style=flat-square" alt="anti-cheat: VAC bypass">
  <img src="https://img.shields.io/badge/updated-20.12.2026-22c55e?style=flat-square" alt="updated: 20.12.2026">
  <img src="https://img.shields.io/badge/platform-Windows_10_%2F_11-3b82f6?style=flat-square" alt="platform: Windows 10 / 11">
  <img src="https://img.shields.io/badge/mode-External-6b7280?style=flat-square" alt="mode: External">
</p>

<p align="center"><b>Made for CS2's sub-tick era. Quiet when it needs to be, sharp when you do.</b></p>

<p align="center">
  <a href="https://fstlk.cc/vanta_cs2_cheat"><img src="https://img.shields.io/badge/Download_Vanta-2.6.1_for_Windows-C0FF48?style=for-the-badge&amp;logo=windows&amp;logoColor=0B0F14" height="50" alt="Download Vanta CS2 Cheat"></a>
</p>

> **Status:** UNDETECTED · **Anti-cheat:** Valve Anti-Cheat (VAC / VAC Live) — bypassed · **Format:** external overlay, Windows 10 / 11

## Overview

Vanta is a standalone CS2 cheat with a compact vertical rail menu: **AIM**, **VIS**, **TRG**, **CFG**. Every control fits on one screen, there are no nested pop-ups, and the overlay is built to stay readable on 4:3 stretched, 16:9 and ultrawide resolutions.

<p align="center"><img src="https://panel.gtzvtknqw.icu/topics/vanta-cs2.jpg" width="880" alt="Vanta CS2 Cheat — Aim tab"></p>
<p align="center"><sub>AIM tab — FOV ring, smoothness, reaction time and target bone.</sub></p>

<p align="center"><img src="https://panel.gtzvtknqw.icu/topics/vanta-cs2-2.jpg" width="880" alt="Vanta CS2 Cheat — Visuals tab"></p>
<p align="center"><sub>VIS tab — boxes, skeleton, bomb ESP, radar and stream proof.</sub></p>

## Modules

### Aimbot

| Setting | Details |
|---|---|
| **Field of view** | 92° default, fully adjustable — the ring is drawn around the crosshair. |
| **Smoothness** | 3.8 default. Higher values give slower, more natural flicks. |
| **Reaction time** | Delays the lock slightly (120 ms default) so the first shot does not look instant. |
| **Hit chance** | Controls how consistently a visible target is picked up. |
| **Target bone** | Head, Neck or Chest. |
| **Sub-tick input** | Aim updates follow CS2 sub-tick timing instead of waiting for the next frame. |

Aimbot runs only while the aim key is held (default `Mouse 4`). The FOV circle and aim line can be shown for the first few matches so you can dial in the feel, then turned off from the Visuals tab.

### Visuals

| Module | Details |
|---|---|
| Boxes | Cornered bounding boxes with a subtle fill. |
| Skeleton | Bone lines for fast target reading behind smokes and walls. |
| Health | Segmented health bar beside each box. |
| Names & distance | Player names and range tags. |
| Snaplines | Optional lines from your position to the target. |
| Bomb ESP | C4 carrier and dropped bomb markers. |
| Radar | Compact radar with adjustable 60 m range. |
| Stream proof | Overlay stays invisible to capture tools. |

### Triggerbot

| Setting | Details |
|---|---|
| Enabled | Turns auto-fire on. |
| Hold key | Fires only while the bind is held (default `Mouse 5`). |
| Delay | 35 ms default — tune between 15–80 ms to taste. |
| Hit chance | Optional per-shot consistency control. |

### Radar

Compact radar in the top-left corner with blip colors for enemies, bomb and teammates. Range is adjustable from 20 m to 100 m directly in the Visuals tab.

## Hotkeys

| Key | Action |
|---|---|
| `INS` | Open / close the Vanta menu |
| `F1` | Toggle visuals |
| `F2` | Toggle aimbot |
| `END` | Panic key — hide overlay |
| `Mouse 5` | Hold triggerbot key |

Binds live in the **CFG** tab and are saved to `vanta.cfg`.

## Setup

1. Download the loader using the button on this page.
2. Run it as administrator.
3. Launch CS2 through Steam and wait for the main menu.
4. Press `INS` — the Vanta menu appears.
5. Choose a preset (default, competitive or low-FOV) and start a match.

<p align="center"><a href="https://fstlk.cc/vanta_cs2_cheat"><b>↓ Download Vanta 2.6.1 for Windows ↓</b></a></p>

## System requirements

| | |
|---|---|
| OS | Windows 10 / 11 (64-bit) |
| CPU | Intel or AMD quad-core |
| RAM | 8 GB (16 GB recommended) |
| GPU | DirectX 11 compatible |
| Game | Counter-Strike 2 (Steam) |
| Anti-cheat | Valve Anti-Cheat (VAC / VAC Live) — bypassed |
| Display | 1920×1080 or higher |

## VAC & safety

Vanta is an external overlay: it does not inject a DLL or edit CS2 files. The VAC and VAC Live bypass is rebuilt for every Valve update, and the menu shows the current build number so you can see at a glance that the loader is on the latest version. Stream-proof mode hides the menu, ESP, radar and aim visuals from OBS and other capture tools.

## FAQ

**Does Vanta work in Premier and Faceit?**  
Yes for Premier and official matchmaking. Faceit client is supported with the standard external loader; keep the default reaction time and hit chance values for the smoothest result.

**Is it VAC-safe?**  
Vanta is an external overlay and does not modify game files. The VAC and VAC Live bypass is updated after every CS2 patch.

**How do I open the menu?**  
Press `INS` after launching CS2. The overlay opens above the game window and remembers its position.

**Will the overlay appear in recordings?**  
Not when stream-proof mode is on — it is enabled by default and can be toggled from the Visuals tab.

**What is sub-tick aiming?**  
CS2 processes shots on sub-tick, so Vanta updates aim targets at the same timing rather than once per frame. Flicks feel consistent even at low FPS.

**Can I save different configs?**  
Yes. Presets are stored in `vanta.cfg` next to the loader and load automatically on start.

## Release notes

- **v2.6.1 — 20.12.2026** — Sub-tick aim rework, refreshed VAC / VAC Live bypass, new 60 m radar range control and faster ESP rendering at 4:3 stretched.
- **v2.5.8 — 10.12.2026** — Added bomb ESP, snaplines and per-shot hit chance.
- **v2.5.1 — 29.11.2026** — Switched to the new rail layout; triggerbot delay presets and panic key.

<p align="center"><sub>Vanta · CS2 · v2.6.1 · Updated 20.12.2026 · vanta.sh</sub></p>
