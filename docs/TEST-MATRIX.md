# Testing matrix — what to test, and what has been reported

Legend: ✅ yes · ◐ partly answered (e.g. "works", without going through the questions) · ⚠️ with problems · ❌ no ·
⬜ not reported.

## Submission Requirements

### CFW Tests
Ensure your game has been tested on all major CFWs:

- [ ] AmberELEC
- [ ] dArkOS
- [x] muOS
- [ ] Knulli
- [x] ROCKNIX (Retroid Pocket 5; XF40H on Aurknix)
-> [ ] Libmali
-> [ ] Panfrost
-> [x] Adreno (Optional) (Retroid Pocket 5)
- [x] NXRedux (TrimUI Brick Pro)
- [x] MinUI, NextUI (TrimUI Brick Hammer)

### Resolution Tests
Test all major resolutions:
- [x] 480x320 (Optional)
- [x] 640x480
- [x] 720x720 (Optional)
- [x] Higher resolutions (e.g., 1280x720) — 1920x1080 (Retroid Pocket 5)
- [x] 1024x768 (TrimUI Brick Pro)

## 1. What to test (any device)

**Thanks for testing!** Play for about 10 minutes and answer what you can in the
[Discord testing thread](https://discord.com/channels/1122861252088172575/1574802691413254245). Any answer helps,
even "it doesn't start".

| # | Question | Look at |
|---|---|---|
| 1 | **Does it start?** | installs from the zip, asks for the language, the title fills the screen |
| 2 | **Can you read it?** | text readable, nothing cut off (title, map, shop, results, settings) |
| 3 | **Do the controls respond?** | A confirms / shoots, B goes back / swaps, D-pad and sticks aim, Start pauses, the exit hotkey |
| 4 | **How does it play?** | **smooth**, **playable** or **too slow** |
| 5 | **Does it stay up?** | it never closes by itself |
| 6 | **Sound and saves?** | music and effects play; progress is still there after quitting and relaunching |

**How to report** (copy, fill in, paste in the thread):

```
Device / firmware + version / screen:  (e.g. RG35XX H / muOS 2508.1 / 640x480)
Version:                               (shown on the About screen, e.g. 4.0)
1-6:                                   (short answers; for 4: smooth / playable / too slow)
Problems:                              (what you did, what happened; a photo helps)
```

Please attach **`ports/0rbe/log.txt`**: it lists your screen, renderer, memory and controller.

## 2. Reports

| Device | Firmware | Screen | Build | 1 Starts | 2 Read | 3 Controls | 4 Plays | 5 Stays up | 6 Sound, saves | Source |
|---|---|---|---|---|---|---|---|---|---|---|
| Trimui Brick Pro | NextUI (pak) | 1024×768 | 1.0 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | owner, 2026-11-15; `docs/logs/2026-11-15-brick-pro-orbe-log.txt` |
| Trimui Brick Pro | NextUI, MinUI, NX Redux (pak) | 1024×768 | 2.0 | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | owner, 2026-11-16 |
| Trimui Brick Pro | NXRedux (PortMaster 2026.11.17) | 1024×768 | 3.0 test | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | owner, 2026-12-08 |
| Trimui Brick Pro | NXRedux (PortMaster) | 1024×768 | 3.5 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | owner, 2026-12-09: everything that worked in 2.0 works in 3.5; `docs/logs/brick-3.5-log.txt` |
| Trimui Brick Pro | NXRedux | 1024×768 | 4.0 | ✅ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | scripted start, 2026-12-29 |
| RG CubeXX | muOS Andromeda | 720×720 | 2.0 | ✅ | ⬜ | ❌ | ✅ | ✅ | ⬜ | tester, 2026-12-06; `docs/logs/testers/2026-12-06-rg-cubexx-muos.txt` |
| RG CubeXX | muOS Andromeda | 720×720 | 3.0 beta | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | tester, 2026-12-08 ("all tests passed") |
| Retroid Pocket 5 | ROCKNIX | 1920×1080 | 2.0 (pre-fix) | ⚠️ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | tester, 2026-11-16 |
| Retroid Pocket 5 | ROCKNIX | 1920×1080 | 3.x beta | ✅ | ◐ | ◐ | ◐ | ◐ | ◐ | owner's summary, 2026-12-09 ("tested")|
| XF40H | ROCKNIX (Aurknix) | 720×720 | 3.x beta | ✅ | ◐ | ◐ | ◐ | ◐ | ◐ | owner's summary, 2026-12-09 ("OK")|
| Trimui Brick Hammer | MinUI, NextUI | 1024×768 | 3.x beta | ✅ | ◐ | ◐ | ◐ | ◐ | ◐ | owner's summary, 2026-12-09 ("OK")|
| (muOS device) | muOS | — | 3.x beta | ✅ | ◐ | ◐ | ◐ | ◐ | ◐ | owner's summary, 2026-12-09 ("tested")|
| (640×480 device) | — | 640×480 | 3.x beta | ✅ | ◐ | ◐ | ◐ | ◐ | ◐ | owner's summary, 2026-12-09 ("OK")|
| (480×320 device) | — | 480×320 | 3.x | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | owner's summary, 2026-12-10 ("all tests passed") |
| (muOS device) | muOS | — | 3.x | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | owner's summary, 2026-12-10 ("all tests passed") |

## 3. Screen sizes

| Screen | 480×320 | 640×480 | 720×720 | 1024×768 | 1280×720 | 1920×1080 |
|---|---|---|---|---|---|---|
| Title | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
| Galaxy map | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
| Play (HUD, banners) | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
| Pause, results | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
| Shop | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
| Records | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
| Settings, controls, about | ✅ | ◐ | ✅ | ✅ | ⬜ | ◐ |
