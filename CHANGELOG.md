# Changelog

All notable changes to 0RBE, by version, newest first. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Downloads: [releases](https://github.com/mandresve/0rbe/releases) · [PortMaster](https://portmaster.games/port/?name=0rbe).

## [4.0] — 2026-12-29

Capsules and cores with powers for the Journey, Rapid Fire, Overdrive, Constellations, eleven new songs, clearer orb colors
and a full pass on lighting, menus, physics and performance. Your 3.5 save carries over.

### Added
- Play shows Journey difficulty and keeps today’s winning Daily Orbit code. Daily runs last longer and use the same equipment bonuses for everyone.
- Each difficulty remembers its own Journey and records. Existing progress stays with your saved difficulty.
- **Eleven new songs** (32 in all): ten join the Journey rotation, so a level's song comes back every 24 levels
  instead of every 14, and a fourth boss song takes turns with the other three. Endless plays them too.
- All shop tabs share a larger preview and single-line listings. The selected item shows its full name
  and effect. Capsule stock and collection progress occupy the same strip.
- **Journey capsules**: one-use aids bought with stardust, up to three of each. Stasis stops the chain for
  three seconds (after the tutorial), Reflux pushes it back (level 11), Spectrum makes two shots match the
  group they hit (level 15), Echo makes each of three matching shots stop the chain (level 21), Shield
  repels a chain at the hole (level 31, 70 dust) and Overcharge doubles group points for ten seconds
  (level 41, 80 dust).
- Browse six shop tabs. Press Y to compare cores with powers or X to open Journey capsules.
  Press A to review the cost and balance, left/right to adjust quantity and A again to buy. B cancels.
  Press X on an owned powered core or capsule to equip it.
- **Capsules are quick to use**: tap **X** while playing. Holding X is still the precise crosshair, and
  pressing it while you move the crosshair never spends a capsule. The capsule's icon at the top of the
  screen shows the key, or a lock while it can't be used yet. In pause, X or the capsule panel under the
  menu uses it too.
- Equip a capsule once, with X in the shop's capsule tab or on the level card: it stays equipped for
  retries and later levels while you have that capsule. The level card shows which one you carry.
  Controls lists the new button.
- Glacier slows the chain on a gap match. Pulsar charges Nova on deep cascades. Using either new ability
  or a capsule keeps your stars and tracks a separate best score.
- The six main actions float below the logo with centered labels. Main menu, Settings and Pause share new action symbols and quicker transitions. The mode menu shows
  Endless and Time Attack personal bests.
- The map and level briefing share a planet for each sector. The route keeps your destination in view
  when jumping ten levels. Sector progress stays on the map.
- The galaxy map shows how many stars you have earned in the current sector. Follow the lit path and look for the
  white marker under your selected level.
- Results show a star you moved closer to earning, its requirement and how far you got.
- Twelve steps under the score show how close you are to Fever and Overdrive.
- **Rapid Fire**: equip the TWIN STAR core to fire again while your shots are still flying. Fire two orbs of the same
  color quickly: the first match glows and waits a moment for the second, and they pop together as one bigger group.
  Shop items now start to carry upgrades as well as looks: a gold star marks them.
- **Overdrive**: keep a combo going and the game climbs with you — the music drives harder, the sky glows in your
  core's color, every step is felt in the vibration. Reach a combo of 12 and OVERDRIVE starts: triple points for
  8 seconds (Fever at 6 is still there).
- **Constellations** in RECORDS: your achievements drawn as a sky of 13 constellations (and one more to find). Stars
  light up as you unlock achievements, lines join them, and completing a constellation pays a stardust reward.
- **Records in the pause menu**: pause a level and pick RECORDS to see your best on it — stars, score, time, the
  ace time, chain and combo, laid out like the results screen. It's grayed out on a level you haven't played yet.
- **Comet Strike**: shoot through a shooting star and make a match with that same orb for a big bonus — and if that
  match sets off a chain reaction, the COMET CHAIN pays even more.

### Changed
- **Shots have weight:** a square hit sounds, vibrates and sparks more than a graze, a swap clicks into place (and can be
  taken back midway), and the danger's heartbeat is seen, heard and felt at once.
- The world you pick on the map flies into the level card, the results rise over the board, and a win lights up the sky.
- Reversing the crosshair, or holding X, starts as gently as a fresh tap.
- The orbs roll under a steady reflection. Deeper tracks and thinner highlights help separate the chain from the sky.
- Each Rapid Fire shot leaves its own trail. Swaps, impacts and combos have clearer motion cues.
- The title, galaxy map, menus and HUD share new lighting and sharper focus indicators. Settings switches
  respond immediately, even when you change direction mid-animation.
- **Less heat in the title and menus:** left alone for a few seconds they draw half the frames; any button brings the full
  rate back at once. Playing always stays at 60 frames a second, with a little less work for the processor.
- **Longer battery life and a cooler console in pause:** left alone, the pause menu uses about a quarter of the
  processor time it did. Any button brings it back at once.
- **Smoother play:** the first banners of a level no longer drop frames, and the game saves in the background.
- **Orb colors are easier to tell apart** in both palettes: blue is a real blue (it could pass for green), violet is
  bluer and pink lighter (they could pass for each other). In High contrast the purple is a true purple, the bluish
  green is darker against sky blue, and the dark rim is a thin edge, so the orbs no longer look smaller.
- **Chain Freeze freezes the sky**, not the colors: the orbs wear clear ice, while the stars, the nebula, the black
  hole and the portals stop and frost creeps in from the screen's edges. It all starts again when the chain thaws.
- Releases keep the log quiet: only errors reach `log.txt`, so long sessions don't keep writing to your card. To
  send a full log with a report, add the line `export ORBE_LOG=1` after `cd "$GAMEDIR"` in `0RBE.sh`.
- The Hole Shield (power-up, capsule and SECOND WIND) shoves the chain back about half as far again when it saves you.
- Settings is available from the title only. Pause and results now follow the same retry rules for each mode.
- The mode list has animated emblems and shows where Journey resumes. Menus share a selection light and shorter
  fades. Tabs have their own underline. Button hints follow the actions available on the selected row.
- The shop shows how much stardust you still need and marks all five collection rewards on a progress bar.
- The stardust counter stays in the same place across screens. Active power timers sit together in the center
  and show the seconds or shots left.
- The level card is cleaner: no more section headings. One line each for the objective (with the level's
  colors), the mission, what's new on the board and the replay rule, then your capsule, then Start.
- Settings stays centered whether you open it from the title or from pause.
- A moving sunrise lights the title. The front orb and reticle keep the color A fires, the center previews the next
  orb, and a charged Nova glows behind them. The white rim lights when you can shoot.
- The map reuses the selected layout and retries reuse the track. The laser has a soft edge and a bright center.
- Controller prompts now use dark keys with white lettering and colored rims. Shoulder buttons, direction
  controls and system buttons have distinct shapes. Key groups scale together in translated hints.
- The game reuses letters when drawing new labels as you switch screens.
- **The laser beam** now ends right on the orb it will hit, and rings that orb in red, so you see the exact target.
- **Faster loading**. The game uses spare CPU cores to build skies and orb skins. The sound engine also does less work.

### Fixed
- Score popups spread apart during cascades and stay clear of the level clock. Short timer bars now show their remaining fill.
- A sudden drop in pressure no longer makes the black hole jump backwards.
- Power-up icons and color symbols can be read together on the same orb.
- **Orbs roll like marbles on tight bends:** they no longer pile up or pass through each other at corners or while the
  chain makes room for a shot.
- **The vibration could keep running after quitting** with the exit hotkey (Start + Select) while it vibrated, until
  the console was powered off. The motor now stops however the game ends.
- A power cut or a write error while saving could cost the save, or bring back an older one: the newest good save is kept.
- **A controller that disconnects works again when it comes back**, and the level pauses meanwhile.
- Leaving Endless, the Daily Orbit or Time Attack returns to the game modes, on the one you left.
- Firing the Nova now has its own sound and vibration, even if it misses.
- Turning the console's clock back no longer gives the daily gift again or reopens a Daily Orbit you already won.
- Refilling a cleared track no longer hurries orbs that are already well along it toward the hole, and the refill
  ends as soon as the front orb reaches its usual mark.
- Freeze, Slow and Gravity Reverse act the same on a refilling chain. Slow no longer weakens a Reverse, and a
  Reverse always leaves the front orb in view.
- A Laser shot keeps its straight path through fields even if the Laser runs out while it flies. A Shield that runs
  out on the very frame the chain reaches the hole still saves you.
- Nothing covers the core any more: messages, score popups, the last-seconds countdown, the Nova and power-up
  timers and the tutorial panel all stay off it, and effects pass beneath it. When Nova is ready it shows as a
  small glowing third orb behind the core, clear of the two regular orbs.
- Nova ready has a sound of its own — a rising swell that ignites into shimmering bells — instead of the
  arpeggio it shared with the charge and win sounds.
- The shield now rescues separated orbs pushed past the hole. Path bonus points are consistent across frame rates.
- Completed runs survive a normal exit during the ending. Live stardust follows each mode’s payout rules.
- Holding X or Select through resume cannot trigger a stray tap.
- Daily Orbit wins now show the stars you hear. Results show your saved stardust balance after replay and mode payouts.
- Purchase effects appear in every shop tab. Changing items clears the old trail and any price warning.
- A no-Nova goal reminds you to save the Nova when it charges. Achievement notices leave the result title clear.
- Messages such as NOVA READY no longer cover the core, so you always see the next orb's color.
- A shooting star on screen when the level ends no longer freezes: it flies on and away.
- RECORDS → Achievements: the name under CLOSEST no longer overlaps the percentage.

## [3.5] — 2026-12-09

3.5 is the first full release since 2.0: the 3.0 beta, everything built after it for testing (the 3.1 and 3.2 betas, never released on their own) and a refinement pass.

### Added
- A **guided tutorial** is the first Journey level: twelve steps on one board — aim, match, shoot through a gap, swap, chain reactions, power-ups, comets, the Nova, mirrors, EM fields and portals, then clearing the board. The chain waits for you at every step. Replay it from Settings → Tutorial. It replaces the old first-time tips.
- **The music plays from tracker modules** built into the game, with crisper instruments.
- **Tunnels and bridges**: wormholes became real tunnels — orbs slide in under an arched roof and come out from under
  it — and where a track crosses a tunnel, it passes over it on a bridge.
- **Button badges**: button names in the hints ("A: SELECT"), the controls screen, the tutorial and the NOVA READY plate
  are drawn as buttons — round and colored for A, B, X and Y, pills for L1, R1, START, SELECT and the D-pad.
- **Levels build to a climax**: levels last longer; the chain eases off for two seconds after you clear six orbs or
  more, and a FINAL RUSH speeds it up once the core is nearly charged.
- **Ace medals**: every Journey level has an ACE time (on the level card, the map and counting down beside the level
  number). Pass the level within it for a gold medal and 25 stardust; medals shine on the map.
- **Win streak at stake**: in the Journey, a STREAK badge beside your stardust shows your run of wins (it pulses when
  the chain nears the hole).
- **Daily Orbit share code**: the results show a code with the day and your score (for example
  `D20261208-45210-7K`) to post in the Discord thread and compare.
- **The snap-back**: when a gap closes and the chain slams back together, you hear a heavy magnetic clack and feel it.
  The more orbs and the faster they come, the bigger the hit.
- **The Nova looks like a power**: bright multicolor plasma at the core when it's ready, and in flight.
- **More varied levels** from level 6: tight coils that close in on the core, spirals broken by tunnels, and tracks
  with loop-de-loops whose crossings dive through tunnels. Levels from 6 on may have a new layout.

### Changed
- Clearing the whole track before the core is charged no longer leaves single orbs trickling out to pick off: the chain rolls back in fast, as at the start of the level.
- The music stops while the game is paused and picks up where it left off. It also presses on as the chain nears the red zone — the full band comes in and the tempo starts rising — and inside the red it plays faster still and throbs with the heartbeat.
- **Stardust can't be farmed any more**: replaying a level you've already won pays only for a new star or a first ace medal (the level card and the results say so); Endless and Time Attack pay a tenth of what they did; the Daily Orbit can be won once a day — a new orbit opens tomorrow.
- **Snap-backs build up with distance**: when a gap closes, the two ends start pulling together gently and speed up progressively — the farther apart they were, the harder they hit.
- **Eight more songs, and less repetition** — Journey levels no longer play their sector's song for twenty levels:
  they rotate through fourteen songs, so the next level always sounds different; Endless changes song every three
  minutes. The new ones: Pulsar, Low Tide, Solar Wind, Ice March, Dust Devil, Event Horizon, Crystal Garden and Neon
  Transit.
- **Richer music, and three new songs** — the songs keep their melodies but sound fuller: a chorus on the pads,
  vibrato on the lead and echoes that give them space. New in the boss style: **Eclipse** and **Singularity** (the
  bosses now take turns among three songs) and **Countdown**, Time Attack's own song.
- **A nicer shop** — every item shows a little sample of itself (core ring, trail, sky, hole, orb color), prices come
  with a stardust coin (gold when you can afford it), owned and equipped items wear pills, and the selected item's
  name sits over the preview.
- **Prettier stars and level selector** — the results stars sit in an arc and light up with a bouncy pop and a
  shockwave (three stars earn a burst of rays); on the galaxy map the chosen level is locked on like a target, and the
  info panel shows icons for what's on that level (mirrors, portals, fields, twin tracks…).
- **Pause and Settings, redesigned** — Pause shows the menu beside this run so far (score, time, best combo and
  chain, accuracy, orbs) and your special mission. Settings use switches for on/off, arrows for choices and a
  volume meter, with the options grouped.
- **Achievements, redesigned** — the Achievements tab now opens with four tiles like Statistics (unlocked, complete,
  stardust won, the one you're closest to), and every achievement wears a badge — the tiered ones a medal: bronze,
  silver, gold, platinum and beyond — with an icon for what it's about and a progress bar across the row. Ten new
  ones: **Bank Shot** (matches off a mirror), **Ace Pilot** (ace medals), **Against the Clock** (Time Attack) and more.
- **Better power-ups, and two new ones** — **Gravity Reverse** now kicks the chain back hard and eases out (it
  carries it further); **Chain Freeze** lasts 5 s and the chain thaws gently instead of lurching; **Laser Sight** lasts
  10 s and, being light, isn't bent by EM fields (mirrors still bounce it). New: **Spectrum** — your next 3 shots
  are wild: each takes the color that makes the longer run where it lands; **Overcharge** — double points for 10 s (both from Journey level 15).
- **Sealed save** — progress and statistics are now stored in `save.dat`, a sealed file: hand-edited saves are
  rejected (reset, the old file kept as `save.dat.bak`). Your old `save.txt` is carried over automatically.
- **Mirrors, portals and EM fields** — new things on the board, introduced one at a time and growing more frequent and
  stronger as you go: **mirrors** (from level 12) bounce your shots — bank shots reach orbs hiding behind them;
  **portals** (from level 24) swallow the chain and spit it out across the board; **EM fields** (from level 36) bend
  your shots. The aiming guide and the laser sight follow every bounce and bend.
- **A level card you can read** — every level now waits for **[A]** (**[B]** goes back): the objective, the special
  mission (required or bonus, or none this time), what's new on this level with an icon, and the colors in play.
- **Precision aiming on Hard and Expert** — the crosshair can't roam the whole screen any more: it stays within a
  ring around the core (closer on Expert), drawn faintly and lit where you aim. Relaxed, Normal and the Daily Orbit
  keep the free crosshair.
- **More kinds of level** — three new track layouts from the second sector on (and in the Daily Orbit, Endless and
  Time Attack): the **star spiral** (a spiral swelling into three to five lobes), the **cascade** (columns of
  switchbacks beside the core) and **switchback rings** (round the outside, a hairpin, then back round the inside
  the other way). The first sector keeps its levels.
- **Records, redesigned** — Statistics opens with four headline tiles, then your career (levels won, 3-star levels,
  ace medals, goals, challenges, best win streak, stardust earned…) beside your personal bests (best combo, chain,
  level score, longest Endless run) and feats (gap shots, comets, jackpots, power-ups, Novas, shield saves). A new
  **Modes & Sectors** tab has a table per game mode (Time Attack included) and per sector.
- **About, redesigned** — the game in numbers as tiles, the credits, and the exact build (the commit it was built
  from), so a bug report can say which build it came from.
- **New mode: Time Attack** — two minutes on the clock on an ever-faster board: score all you can. The last ten
  seconds tick down in red; your best score, chain and combo are kept.
- **Records to beat**: every Journey level keeps your fastest win, longest chain and best combo (Endless: your
  longest run, chain and combo), so you can replay a level just to beat yourself.
- **A new end-of-level summary**: the score on one side and "this run" on the other — time, chain, combo, accuracy,
  orbs and how close the chain got — each with the record it's up against; a beaten record glows gold with a fanfare.
- **A sky that reacts**: matches light up the nebula where they happen, chains and Fever streak the stars, the stars
  lean toward where you aim, and as the chain nears the black hole the sky reddens and a red edge beats like a heart.
- **A black hole that hunts**: from the middle of the track it grows, spins faster, reddens, throbs and pulls a stream
  of sparks out of the leading orb; orbs close to it tremble.
- **Livelier orbs**: a match pushes the orbs on both sides of the gap apart, and a shot's impact shoves its neighbours.
- **Level clock**: the HUD shows how long the level has taken (mm:ss), next to the sector name.
- **Swallowed means no stardust**: if the black hole swallows the chain in a Journey level or the Daily Orbit, the
  stardust you collected goes in with it (the results show how much). Endless runs, which always end in the hole,
  still pay.
- **The shooter's colors depend on the level**: the harder the level, the more often it offers a color that isn't
  on the board (never on Relaxed, rarely on Normal, often on Hard and Expert), so you swap (B) or throw an orb away
  until the color you need comes — and the Nova charges more slowly.
- **Livelier physics**: the core recoils when it fires and the next orb rolls out to the muzzle; swapping, the two
  orbs trade places; the chain opens up smoothly for an inserted orb, which slides in from where it hit; a segment
  snapping back knocks the whole chain back a little, with a ripple through the orbs it hits.
- **Level goals depend on the difficulty**: on Relaxed and Normal a missed goal still passes the level, with one star;
  on Hard and Expert the goal must be met.
- The aiming guide (SELECT) is only on Relaxed; from Normal up, aim with the precise crosshair (hold X: a slower
  crosshair, no guide line any more) and the Laser Sight.
- New players start with the music at 5 and the effects at 10 (saved settings are kept).
- **The HUD no longer covers the orbs**: each level places the challenge, Nova and power-up panels where the track
  isn't. The level goal is announced on the level card (highlighted) and reminded in the pause menu instead of staying
  on screen; banners say GOAL MET or GOAL MISSED as it happens.
- **Finer finish everywhere:** glass panels with a lit top bevel and a softer two-layer shadow; softer text shadows;
  menu selections with twinkling glints and a passing light sweep; glassy gradient progress bars with a glowing
  edge; twinkling earned stars and engraved empty ones; stardust in its own capsule; button badges with depth;
  a cinematic vignette on menu backgrounds and behind dialogs; screen fades through deep navy; banners land with
  sparks.

### Fixed
- **Your progress is safe if the save can't be read** (a permissions problem or a card that isn't ready): the game
  now plays without saving instead of starting fresh and overwriting your progress at the first autosave.
- Long texts no longer spill out of their boxes (for example "TRAGADO POR EL AGUJERO NEGRO" on the results): text
  steps down to a smaller size, then shrinks, until it fits; banners too.
- The shop no longer stutters while browsing orb skins: skins are built a little at a time, the last four are kept,
  and the next ones are prepared while you look.
- When the Nova was ready, the orb at the core turned white and hid the color you were about to fire (reported by a
  tester). The Nova is now bright multicolor plasma, and while it's ready the core's center shows the color A fires.

## 3.1 beta (not released on its own; part of 3.5)

### Changed
- **Collection boosts grow with an item's value**: every item still adds to its tab's boost, but pricier items add
  more (from +0.6% for the cheapest to about +2.4% for the dearest), up to about +25% for a full tab. Each item
  not yet bought shows what it adds.
- Gap-shot goals are easier: one gap shot before level 60, two after (it was up to four).

### Added
- **Collection perks** — new effects as your collection grows (items bought in all tabs): golden comets one in two
  (10 items), the Nova meter starts a quarter full (25), challenges last 15 seconds (45), the black hole spits the
  chain back once per level (70), double Jackpot points and stardust (95). The shop shows your collection and the
  next perk.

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

[4.0]: https://github.com/mandresve/0rbe/releases/tag/v4.0
[3.5]: https://github.com/mandresve/0rbe/releases/tag/v3.5
[3.0 beta]: https://github.com/mandresve/0rbe/releases/tag/v3.0-beta
[2.0]: https://github.com/mandresve/0rbe/releases/tag/v2.0
[1.0]: https://github.com/mandresve/0rbe
