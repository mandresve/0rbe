<p align="center">
  <img src="images/cover.png" alt="0RBE" width="640">
</p>

<h3 align="center">An original orbital chain shooter for handhelds</h3>

<p align="center">
  <a href="https://portmaster.games/port/?name=0rbe"><img src="https://img.shields.io/badge/PortMaster-available-1f6feb?style=flat-square" alt="Available on PortMaster"></a>
  <a href="https://github.com/mandresve/0rbe/releases/latest"><img src="https://img.shields.io/github/v/release/mandresve/0rbe?style=flat-square&label=release&color=f0a020" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/arch-aarch64-555?style=flat-square" alt="aarch64">
  <img src="https://img.shields.io/badge/license-freeware-2ea043?style=flat-square" alt="Freeware">
</p>

<p align="center">
  <a href="https://portmaster.games/port/?name=0rbe"><b>PortMaster</b></a> ·
  <a href="https://github.com/mandresve/0rbe/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#controls">Controls</a> ·
  <a href="https://discord.com/channels/1122861252088172575/1574802691413254245">Discord</a>
</p>

---

Shoot orbs from the energy core into a chain spiraling toward a black hole. Match three or more of a color, close the gaps to set off chain reactions, and keep the combo alive.

**0RBE** is a small native program that makes everything as it runs: the orbs, skies, black holes, its own typeface, every sound effect and ten original songs are generated in code. No images, audio, fonts or extra libraries are bundled — just one binary and the system's SDL2.

<p align="center">
  <img src="images/fever.jpg" alt="Fever and combos on Twin Rivers" width="49%">
  <img src="images/twin.jpg" alt="Two chains, two black holes" width="49%">
  <img src="images/rail.jpg" alt="Rail core on Orbital Rail" width="49%">
  <img src="images/chain.jpg" alt="Chain reaction on Ember Drift" width="49%">
</p>

## Features

- **Three modes** — *Journey* across an endless galaxy map of six sectors with a boss every 10 levels, *Endless*, and a new *Daily Orbit* every day.
- **Deep chain play** — combos up to ×10, gap shots, chain reactions, comets, the Nova orb and 8 power-ups.
- **Sector mechanics** — twin paths, rail cores, asteroid and frozen orbs, wormholes, and bosses that surge or move the black hole.
- **Four difficulty curves** — Relaxed, Normal, Hard and Expert.
- **Progression** — 116 achievements, a goal for every level, win streaks, statistics, and a shop with 100 cosmetics (cores, trails, orb skins, skies and black holes) bought with stardust.
- **Seven languages** — English, Español, Italiano, Français, Deutsch, Português, Nederlands.
- **Any screen shape** — 4:3, 16:9 and 1:1 layouts around the same playfield; other shapes get thin bars.
- **Vibration** on devices with a rumble motor or a controller that supports it.

<p align="center">
  <img src="images/title.jpg" alt="Title screen" width="32%">
  <img src="images/map.jpg" alt="Galaxy map" width="32%">
  <img src="images/shop.jpg" alt="Shop" width="32%">
</p>

## Install

0RBE comes in two packages with the same game inside. Get them from the **[latest release](https://github.com/mandresve/0rbe/releases/latest)**.

| You use | Download | Where it goes |
|---|---|---|
| **PortMaster** (any supported aarch64 handheld) | [`0rbe.zip`](https://github.com/mandresve/0rbe/releases/latest/download/0rbe.zip) | PortMaster's `autoinstall` folder |
| **NextUI, MinUI, NX Redux** on Trimui Brick / Brick Pro | [`0rbe.pak.zip`](https://github.com/mandresve/0rbe/releases/latest/download/0rbe.pak.zip) | `/Tools/tg5040/` on the SD card |

### PortMaster

The easiest way: open PortMaster on your device and install **0RBE** from the list ([port page](https://portmaster.games/port/?name=0rbe)).

To install by hand, copy `0rbe.zip` **as downloaded** (don't unzip and re-zip it) into PortMaster's `autoinstall` folder and open PortMaster. Then launch 0RBE from Ports.

### NextUI / MinUI / NX Redux pak

Extract `0rbe.pak.zip` and copy the whole `0rbe.pak` folder to the SD card so it looks like this:

```
/Tools/tg5040/0rbe.pak/launch.sh
/Tools/tg5040/0rbe.pak/orbe
/Tools/tg5040/0rbe.pak/LICENSE.txt
```

Launch 0RBE from **Tools**.

## Controls

| Button | Action |
|---|---|
| D-pad / sticks | Move the crosshair · navigate menus |
| L1 / R1 (hold) | Move the crosshair faster |
| X (hold) | Precise aim |
| A / R2 | Shoot · confirm |
| B / L2 | Swap the next orb · back |
| Y | Fire the Nova orb (when ready) |
| Select | Aim guide on / off |
| L3 / R3 | Center the crosshair |
| Start / Menu | Pause |
| Start + Select (hold 1 s) | Quit |

Everything can be played with the D-pad alone. Under PortMaster, your device's usual exit hotkey also works.

## Saves and logs

Progress and settings save automatically. A damaged save is reset, and the old file is kept as `save.txt.bak`.

| Package | Save | Log |
|---|---|---|
| PortMaster | `ports/0rbe/conf/save.txt` | `ports/0rbe/log.txt` |
| Pak | `Orbe/save.txt` in the frontend's shared user-data folder (the log's `save:` line shows the path) | `/Tools/tg5040/0rbe.pak/orbe-log.txt` |

## Compatibility

Developed and played on the **Trimui Brick Pro**; the pak is tested on NextUI, MinUI and NX Redux. The PortMaster package reads controllers through PortMaster's mappings and adapts to the screen, so it runs on other aarch64 devices.

| | |
|---|---|
| Architecture | aarch64 |
| Libraries | SDL2 ≥ 2.0.18, libm, glibc ≥ 2.17 — nothing else |
| Canvas | 1024 × 768 (4:3), 1366 × 768 (16:9) or 1024 × 1024 (1:1), scaled to the display |
| Graphics and audio | generated in real time |
| Source | closed; built with the `ghcr.io/loveretro/tg5040-toolchain` image (GCC 8.3) |

## Feedback

Bug reports, compatibility results and ideas are welcome in the **[0RBE thread on the PortMaster Discord](https://discord.com/channels/1122861252088172575/1574802691413254245)** or as a [GitHub issue](https://github.com/mandresve/0rbe/issues). Please include your device, firmware and the log file.

## License

0RBE is **freeware**: you may download, use, copy and redistribute unmodified copies free of charge, with the licence included. The PortMaster project may package and distribute it. Full terms: [`LICENSE.txt`](LICENSE.txt).

---

<p align="center">
  Made by <b>M.A. Vélez-Guerrero</b> (<a href="https://github.com/mandresve">@mandresve</a>)<br>
  Thanks to the PortMaster team and testers for their tools and support.
</p>
