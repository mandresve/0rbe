# Changelog

All notable changes to 0RBE, by version, newest first. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Downloads: [releases](https://github.com/mandresve/0rbe/releases) · [PortMaster](https://portmaster.games/port/?name=0rbe).

## [3.0 beta] — 2026-12-08 (pre-release for testing)

### Changed
- About shows the game's GitHub page instead of an e-mail.
- Released for **PortMaster only**; 2.0 was the last version shipped as a NextUI / MinUI / NX Redux pak, which is no
  longer supported (move your progress: copy `Orbe/save.txt` to `ports/0rbe/conf/save.txt`).
- The exit hotkey uses gptokeyb2 (PortMaster's current standard).

### Fixed
- **Controls on muOS and other firmwares** where PortMaster passes the controller mapping as a file: ABXY did
  nothing and R1 / L2 acted as Start (reported on an RG CubeXX with muOS). Pads are now read through SDL's
  controller mappings whenever SDL knows them.
- A faint vertical line in the drifting sky dust (visible on the title and in play).

### Added
- **Level goals are now required** in the Journey (from level 4): clear the chain *and* meet the goal to pass. A
  time goal or a no-Nova goal ends the level the moment it fails (a Nova that misses the chain is allowed). Comet and
  power-up goals bring comets sooner and more power-ups until they're met.
- **Golden comets**: one comet in three shines gold — hit it to spin the **Jackpot** (points, stardust, Fever or a
  free power-up).
- **Orbit Challenges**: short bonus tasks during play (pop orbs of a color, set off a chain, a gap shot, a combo, a
  big match) with 12 seconds to finish; several in a row pay double and triple.
- **Collection boosts**: every shop item you buy adds +1% to its tab's boost — faster shots (cores), a quicker Nova
  meter (trails), more power-ups (orbs), sooner comets (skies), a slower chain near the black hole (holes).
- **Surprise caches have tiers** — common, rare, epic, legendary — and open more often after a 2- or 3-star win.
- **Daily gift**: stardust the first time you play each day, growing for seven days in a row.
- **Game feel**: big chains, huge matches and Nova hits freeze the action for an instant, and the last orb of a level
  plays in slow motion.
- **L1 + R1 together center the crosshair** — for handhelds without stick clicks (L3 / R3 still work).
- The log (`ports/0rbe/log.txt`) also lists the system, the RAM and each controller's ID and mapping, so a log is
  enough to understand most reports.

## [2.0] — 2026-11-16

### Added
- **Renamed 0RBE** (the zero sorts it first in launchers); progress from Orbe is kept.
- **PortMaster port** ([port page](https://portmaster.games/port/?name=0rbe)).
- **Any screen shape:** 4:3, 16:9 and 1:1 layouts around the same playfield; other shapes get thin bars.
- **Play menu** with Journey, Endless and Daily Orbit; a goal on every Journey level, Fever (double points), win
  streaks, surprise caches, near-miss bonuses and mastery perks.
- **116 achievements** and a **shop with 100 cosmetics** in five tabs: cores, trails, orb skins, skies and black holes.
- **8 power-ups** (Hole Shield, Color Bomb and Chain Freeze are new) and boss mechanics (Surge, Creeping Hole).
- **10 original songs** — title, one per sector, bosses, Endless and Daily Orbit — and new sounds with room reverb.
- **Seven languages:** English, Español, Italiano, Français, Deutsch, Português, Nederlands, picked on first launch.
- **Vibration** with four strengths; first-time tips on levels 1–3; a high-contrast orb palette.
- Records screen with statistics per mode and per sector; three new path shapes (figure-eight, double spiral, S-curve).
- Own typeface (Orbe Sans), new logo, glass panels, rolling orbs, gravitational lensing around black holes.
- Settings: Reset progress and Reset settings.

### Changed
- Achievements unlock at most two at a time; vibration is 30% stronger, Medium by default.
- Long texts shrink to fit their boxes; in-game banners never overlap.

### Fixed
- On 16:9 screens the game was drawn at the left edge instead of centered.
- The PortMaster zip now installs from `autoinstall`.

## [1.0] — 2026-11-15

### Added
- First release, as a tool pak for the Trimui Brick / Brick Pro.
- Orbital chain shooting with magnetic pull-back, chain reactions, combos, gap shots, core charge and the Nova orb.
- 5 power-ups, comets, path and time bonuses.
- Endless Journey across six sectors with a boss every 10 levels; twin paths, rail cores, asteroid and frozen orbs,
  wormholes.
- Endless and Daily Orbit modes; four difficulty curves (Relaxed, Normal, Hard, Expert).
- Crosshair aiming with the D-pad and both sticks; shop with cores and trails bought with stardust.
- Graphics, sound effects and music all generated in code; English and Spanish.

[3.0 beta]: https://github.com/mandresve/0rbe/releases/tag/v3.0-beta
[2.0]: https://github.com/mandresve/0rbe/releases/tag/v2.0
[1.0]: https://github.com/mandresve/0rbe
