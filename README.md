<p align="center">
  <img src="images/cover.png" alt="0RBE" width="640">
</p>

<h3 align="center">An original orbital chain shooter for handhelds</h3>

<p align="center">
  <a href="https://portmaster.games/port/?name=0rbe"><img src="https://img.shields.io/badge/PortMaster-available-1f6feb?style=flat-square" alt="Available on PortMaster"></a>
  <a href="https://github.com/mandresve/0rbe/releases/latest"><img src="https://img.shields.io/github/v/release/mandresve/0rbe?style=flat-square&label=release&color=f0a020" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/arch-aarch64-555?style=flat-square" alt="aarch64">
  <a href="https://discord.com/channels/1122861252088172575/1574802691413254245"><img src="https://img.shields.io/badge/testing-Discord-5865f2?style=flat-square" alt="Testing thread"></a>
  <img src="https://img.shields.io/badge/license-freeware-2ea043?style=flat-square" alt="Freeware">
</p>

<p align="center">
  <a href="https://portmaster.games/port/?name=0rbe"><b>PortMaster</b></a> ·
  <a href="https://github.com/mandresve/0rbe/releases/latest"><b>Download</b></a> ·
  <a href="#install">Install</a> ·
  <a href="#controls">Controls</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://discord.com/channels/1122861252088172575/1574802691413254245">Discord</a>
</p>

---

Shoot orbs from the energy core into a chain spiraling toward a black hole. Match three or more of a color, close the gaps to set off chain reactions, and keep the combo alive.

**0RBE** is a small native program that makes everything as it runs: the orbs, skies, black holes, its own typeface and every sound effect are generated in code, and its thirty-two original songs are tracker modules written as code and built into the program. No images, audio files, fonts or extra libraries are bundled — just one binary and the system's SDL2.

<p align="center">
  <img src="images/fever.jpg" alt="Fever and combos on Twin Rivers" width="49%">
  <img src="images/twin.jpg" alt="Two chains, two black holes" width="49%">
  <img src="images/rail.jpg" alt="Rail core on Orbital Rail" width="49%">
  <img src="images/chain.jpg" alt="Chain reaction on Ember Drift" width="49%">
</p>

## Features

- **Four game modes** — *Journey* across an endless galaxy map of six sectors with a boss every 10 levels, *Endless*, a new *Daily Orbit* every day, and *Time Attack*: two minutes to score all you can.
- **A guided tutorial** — the first level teaches every mechanic step by step, and the chain waits for you; replay it from Settings.
- **Records to beat** — every level keeps your best time, chain and combo; the results screen shows what you're up against and lights up a record broken.
- **19 track layouts** — spirals, star spirals, switchbacks, cascades, loops, tunnels and bridges.
- **Deep chain play** — combos up to ×10, gap shots, chain reactions, comets (strike one for a bonus), the Nova orb and 10 power-ups; a combo of 12 starts **Overdrive**, triple points for eight seconds.
- **Sector mechanics** — twin paths, rail cores, asteroid and frozen orbs, wormholes, and bosses that surge or move the black hole.
- **Board mechanics** — mirrors that bank your shots, portals the chain dives through and EM fields that bend your shots, introduced one at a time.
- **An original soundtrack** — 32 songs, four of them for the bosses, written for the game and played by its own tracker; the music presses on as the chain nears the black hole.
- **Four difficulty curves** — Relaxed, Normal, Hard and Expert.
- **Progression** — 126 achievements drawn as constellations, a goal for every level, win streaks, ace medals, detailed statistics, and a shop with 100 cosmetics (cores, trails, orb skins, skies and black holes) bought with stardust.
- **Journey supplies** — one-use capsules (stop or push back the chain, shield the black hole, double your points…) used with a tap of X, and cores with powers such as Rapid Fire. Wins that use them keep their stars and have a separate best score.
- **Seven languages** — English, Español, Italiano, Français, Deutsch, Português, Nederlands.
- **Any screen shape** — 4:3, 16:9 and 1:1 layouts around the same playfield; other shapes get thin bars.
- **Vibration** on devices with a rumble motor or a controller that supports it.

<p align="center">
  <img src="images/title.jpg" alt="Title screen" width="32%">
  <img src="images/map.jpg" alt="Galaxy map" width="32%">
  <img src="images/shop.jpg" alt="Shop" width="32%">
</p>

## Install

0RBE is released for **PortMaster**, on any supported aarch64 handheld.

The easiest way: open PortMaster on your device and install **0RBE** from the list ([port page](https://portmaster.games/port/?name=0rbe)).

> PortMaster's list installs 3.5 until its 4.0 update is out; for 4.0 now, install the zip by hand (below).

To install by hand, download [`0rbe.zip`](https://github.com/mandresve/0rbe/releases/latest/download/0rbe.zip) from the [latest release](https://github.com/mandresve/0rbe/releases/latest) and copy it **as downloaded** (don't unzip and re-zip it) into PortMaster's `autoinstall` folder and open PortMaster. Then launch 0RBE from Ports.

You can also copy the port by hand: [`0RBE.sh`](0RBE.sh) and the [`0rbe/`](0rbe) folder in this repository are the latest release's zip, unzipped. Copy both into your firmware's ports folder (for example `ports/` or `Roms/PORTS/`, next to the other ports) and launch 0RBE from Ports.

<details>
<summary><b>NextUI / MinUI / NX Redux pak (2.0 only)</b></summary>

Version 2.0 was also released as a tool pak for the Trimui Brick / Brick Pro. The pak is no longer supported: later versions are PortMaster only (to keep your progress, copy `Orbe/save.txt` to `ports/0rbe/conf/save.txt`). Download [`0rbe.pak.zip`](https://github.com/mandresve/0rbe/releases/download/v2.0/0rbe.pak.zip), extract it and copy the whole `0rbe.pak` folder to the SD card:

```
/Tools/tg5040/0rbe.pak/launch.sh
/Tools/tg5040/0rbe.pak/orbe
/Tools/tg5040/0rbe.pak/LICENSE.txt
```

Launch 0RBE from **Tools**. On PortMaster-capable firmware, prefer the PortMaster version.

</details>

## Controls

| Button | Action |
|---|---|
| D-pad / sticks | Move the crosshair · navigate menus |
| L1 / R1 (hold) | Move the crosshair faster |
| X (hold) | Precise aim |
| X (tap) | Use the equipped capsule (Journey) |
| A / R2 | Shoot · confirm |
| B / L2 | Swap the next orb · back |
| Y | Fire the Nova orb (when ready) |
| Select | Aim guide on / off (Relaxed difficulty) |
| L1 + R1 · L3 / R3 | Center the crosshair |
| Start / Menu | Pause |
| Start + Select (hold 1 s) | Quit |

Everything can be played with the D-pad alone. Under PortMaster, your device's usual exit hotkey also works.

## Saves and logs

Progress and settings save automatically. The save is sealed: a damaged or hand-edited save is reset, and the old file is kept as `save.dat.bak`.

| Package | Save | Log |
|---|---|---|
| PortMaster | `ports/0rbe/conf/save.dat` (`save.txt` up to 3.0 beta; carried over automatically) | `ports/0rbe/log.txt` |
| Pak (2.0) | `Orbe/save.txt` in the frontend's shared user-data folder (the log's `save:` line shows the path) | `/Tools/tg5040/0rbe.pak/orbe-log.txt` |

## Compatibility

Developed and played on the **Trimui Brick Pro**. 0RBE reads controllers through PortMaster's mappings and adapts to the screen, so it is meant for every aarch64 device PortMaster supports.

### Tested platforms

Only what has actually run is listed; "not listed" means nobody has reported it yet, not that it fails.

| Device | Firmware | Screen | Result |
|---|---|---|---|
| Trimui Brick Pro | NextUI, MinUI, NX Redux | 1024×768 (4:3) | ✅ developer's device — 3.5: everything that worked in 2.0 works; 4.0 starts, reports welcome |
| RG CubeXX | muOS Andromeda | 720×720 (1:1) | ✅ 3.0 beta: all checks passed (on 2.0, ABXY did nothing — fixed) |
| Retroid Pocket 5 | ROCKNIX | 1920×1080 (16:9) | ✅ works (3.x beta; an early build wasn't fullscreen — fixed) |
| XF40H | ROCKNIX (Aurknix) | 720×720 (1:1) | ✅ works (3.x beta) |
| Trimui Brick Hammer | MinUI, NextUI | 1024×768 (4:3) | ✅ works (3.x beta) |
| muOS device | muOS | — | ✅ works (3.x beta) |
| 640×480 device | — | 640×480 (4:3) | ✅ works (3.x beta) |
| 480×320 device | — | 480×320 (3:2) | ✅ all checks passed (3.x) |
| muOS device | muOS | — | ✅ all checks passed (3.x) |

Tried it on another device? Please report it (see *Feedback*). What to test and what is still missing: [`docs/TEST-MATRIX.md`](docs/TEST-MATRIX.md).

| | |
|---|---|
| Architecture | aarch64 |
| Libraries | SDL2 ≥ 2.0.18, libm, glibc ≥ 2.17 — nothing else |
| Canvas | 1024 × 768 (4:3), 1366 × 768 (16:9) or 1024 × 1024 (1:1), scaled to the display |
| Graphics and sound | generated in real time; the music is played from tracker modules built into the binary |
| Source | closed; built with the `ghcr.io/loveretro/tg5040-toolchain` image (GCC 8.3) |

## Feedback

Bug reports, compatibility results and ideas are welcome in the **[0RBE testing thread on the PortMaster Discord](https://discord.com/channels/1122861252088172575/1574802691413254245)** (join the [PortMaster Discord](https://discord.gg/eqjK6yNQS4) first if the link doesn't open) or as a [GitHub issue](https://github.com/mandresve/0rbe/issues).

A useful report, after about 10 minutes of play:

```
Device / firmware + version / screen:  (e.g. RG35XX H / muOS 2508.1 / 640x480)
Version:                               (shown on the About screen, e.g. 4.0)
1 Does it start?  2 Can you read it?  3 Do the controls respond?
4 Smooth / playable / too slow?  5 Does it stay up?  6 Sound and saves?
Problems:                              (what you did, what happened; a photo helps)
```

Please attach `ports/0rbe/log.txt` after adding the line `export ORBE_LOG=1` below `cd "$GAMEDIR"` in `0RBE.sh`
(releases log only errors otherwise): it lists your screen, renderer and controller.

## License

0RBE is **freeware**: you may download, use, copy and redistribute unmodified copies free of charge, with the licence included. The PortMaster project may package and distribute it. Full terms: [`LICENSE.txt`](LICENSE.txt).

---

<p align="center">
  Made by <b>M.A. Vélez-Guerrero</b> (<a href="https://github.com/mandresve">@mandresve</a>)<br>
  Thanks to the PortMaster team and testers for their tools and support.
</p>
