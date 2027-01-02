# wooL

💬 [Join wooL on Discord](https://discord.gg/cNrZR9qhUx) · ☕ [Support on Ko-fi](https://ko-fi.com/lastpool)

**[Download wooL 0.6.2 for Windows x64](https://github.com/lastpool/wooL-releases/releases/tag/v0.6.2)**

wooL is a standalone Windows x64 compatibility layer that runs a console title on a PC, from a copy of the game that you supply. It focuses on steady frame rates, few stutters, and a first start that's ready when you enter the world.

**This release ZIP contains no game files, saves or caches.** You supply your own copy of the game. wooL is independent of the game's developer and publisher.

## Requirements

- Windows 11 x64 is tested. Windows 10 is untested.
- An NVIDIA GeForce RTX card is the tested configuration. AMD and Intel cards are untested.
- About 5 GB of free disk space for the shader cache.

## Quick start

1. Download `wooL-0.6.2.zip` and `wooL-0.6.2.zip.sha256` from the [release](https://github.com/lastpool/wooL-releases/releases/tag/v0.6.2).
2. Check the hash with `Get-FileHash -Algorithm SHA256 .\wooL-0.6.2.zip` in PowerShell, and compare it with the `.sha256` file.
3. Extract the ZIP to a folder of your own, outside the game's folder.
4. Run `wool-launcher.exe`, and choose the folder of your own copy of the game. You're asked once.
5. Press **Play**.

**The first start** reads the shaders from your own game files and prepares all of them in the launcher, before the game opens. It takes about 10 minutes, once. After that the game opens with nothing left to prepare, and later starts are fast.

The first time, Windows asks once for permission to set NVIDIA's shader cache size for `wool.exe`.

**Console profile:** **Auto** plays as the Series S, the lighter profile. If your graphics card has 16 GB or more, pick the Series X (**high**) in the launcher's settings.

**Coming from 0.4.0 or later?** A part of the shaders may be prepared once more at the first start. Your saves, settings and mods stay.

**Coming from 0.1.4 or older?** The engine is new since 0.4.0, so all the shaders are prepared once more. The launcher can remove the old shader files for you. Your saves, settings and mods stay.

## What's in 0.6.2

Everything that changed since 0.6.1.

### Room light
- The light in a room now stays steady while you stand still and turn the camera, even next to a door or a window.
- It changes only once, and smoothly, when you walk in or out.

## What's in 0.6.1

Everything that changed since 0.6.0.

### Room light
- A room with a window no longer turns brighter and darker as you move the camera toward the window.
- The light now changes smoothly when you walk in or out through the door, not when you look around.
- The view through a window is slightly brighter from inside.

### Launcher: Versions page
- Each version now shows what was new in it, in Arabic and English.
- Click a version to open its notes. The notes of your current version are open from the start.

### First start
- The shipped shader list is refreshed with what came up in recent play.

## What's in 0.6.0

Everything that changed since 0.5.0.

### Light and colours (new)
- **Day:** sunlight is white, distant views are clearer, and shadows are more open.
- **Night:** the sky is cleaner, lamps are cooler, and you can see what is in the shade.
- **Rain and fog:** rain is grey instead of green.
- **Water:** the sea, canals and swamps are clearer.
- Each one has its own strength: 100%, 75%, 50% or off. They start at 100%.
- Change them while you play, with no restart. They are in the wooL settings in the game, on the **Light and colours** page, and in the launcher.
- The colours follow the sun, so sunset comes at its right time in every season.
- Missions and cutscenes keep the game's own colours.
- The effect on the frame rate is negligible.

### Controls
- F3 no longer switches the first-person view. It is now a free key that you can assign.
- F1 and a short click of the right stick still switch the view.

## What's in 0.5.0

Everything that changed since 0.4.0.

### Mods page (new in the launcher)
- Drop a mod or a ZIP on the launcher. It shows what would change before anything is added.
- Turn each mod on or off, and drag them to set their order.
- Removing a mod moves it to the `removed` folder, and one click puts it back.
- If the game does not start, one button turns all mods off.
- It takes DLL, ASI, RPF and ZIP files.
- A mod that did not work last time is marked, with the reason.
- A mod runs with your rights on this PC. Only add mods from people you trust.

### Picture
- Power cables are clearer from far away.
- Distant trees and water no longer flicker at dusk.
- Houses and objects fade in instead of appearing all at once.
- Cars and objects change smoothly as you get closer to them.
- Distant trees no longer vanish for a moment while they change.
- Textures are sharper with DLSS and FSR, and ease off by themselves when the card's memory is nearly full.
- Trees keep their shape in reflections from farther away.
- The foam in pools no longer flickers.
- The sun's shadows stay at full resolution, and surfaces seen at an angle are clearer.

### Frame generation
- Fixed a conflict between 3x and 4x frame generation and some mods.

### Stability
- Prevents a crash when you come back from a long pause.
- Prevents a crash when the game looks for the nearest person.

### Turning things off
- Each of the picture changes has its own switch. They are listed in [the source's documentation](https://github.com/lastpool/wooL/blob/main/docs/environment-variables.md).

## What's in 0.4.0

Everything that changed since 0.1.4.

### Core
- The wooL engine is all new: graphics, sound and running the game.
- Shaders are prepared before you play, from a list of 94,296 pipelines.
- If an update brings a bigger list, only the missing ones are prepared. It does not start over.

### Launcher
- New options you can change before you enter the game:
  - Game language, and skipping the intro logos
  - HDR: on or off, brightness, black level and menu brightness
  - Screen tearing prevention
  - A limit on the disk space the shader files use
  - Varied weather, DLSS 5 and Max Ray Tracing
- DLSS 5 is greyed out, with the reason, if your card does not support it.
- It can remove the old shader files for you to free up space.

### Picture
- **Max Ray Tracing:** one option that improves ray tracing and reflections. It turns on by itself with Series X and PS5 Pro.
- **Fog and clouds:** fixes to how they are drawn.
- **Sharpening type:** choose RCAS or CAS.
- **DLSS preset M** is now the default on RTX 40 and 50 cards.
- An option for the darkened screen edges while aiming.

### Frame generation
- Fixed 3x and 4x on RTX 40 cards.
- Better frame pacing at 3x and 4x.
- If frame generation stops, the reason is shown.

### Weather
- Fixed weather that got stuck and never changed.
- **Varied weather** (new, off by default):
  - Calm: changes every 5 to 15 minutes
  - Fast: each weather lasts 10 to 20 seconds
  - Missions keep the weather the game gives them.

### In-game menu (F1)
- Clearer sections and simpler wording.
- If an option needs a restart, it asks you and reopens the game for you.

### Controls
- New buttons you can assign: quick throw, shoulder swap and dive.
- Field of view in first person.
- An option to turn off the DualSense controller's speaker.

### Stability
- Crash reports hold more detail, so causes are found faster.
- More protection against crashes.
- Regular mods now load after the game is ready, not before.

### Small things
- The wooL icon now shows on the game window.
- The pause menu map no longer stretches on wide screens.
- 5.1 sound reaches the speakers even with a headset plugged in.

### Experimental, or not yet tested on real hardware
- DLSS 5: needs an RTX 50 card and a file from NVIDIA that does not come with wooL.
- 5.1 sound on real 5.1 speakers.
- Wide screen on a real wide monitor.
- AMD and Intel cards.

## What's in 0.1.4

- **PS5 Pro profile:** a third console choice, with ray-traced shadows on. It is heavier, so a card with 16 GB is recommended. The Series S stays the default.
- **Frame-rate cap:** 80, 90, 120 and Auto (your display's rate, at most 120). The default is now 60 instead of 30. Above 60 some movement may run fast. Changing the cap while you play now works as it should.
- **Settings menu:**
  - Heavy options wait until you leave the menu. It asks once whether to save them, and applies them together in a couple of seconds.
  - The DLSS preset changes at once.
  - The Quit and Restart rows are gone; **Exit Game** is in the pause menu.
- **DLSS preset L** is the default on GeForce RTX 40 and 50 cards. In our tests it removed small black dots on the ground. Other cards keep K, and a preset you chose stays.
- **New quality options:** crowd AI updates, hair, ambient light, ground and fog detail. The launcher also has a Shadows section.
- **Add-ons page:** switch on the paid add-ons you own in the launcher, and the pause menu's Store row lists what each one holds.
- **Fixes:**
  - Ray-traced shadows of lamps no longer show square edges, and black squares are much rarer.
  - Some makeups no longer turn the whole face dark. If a face already has it, put the makeup on again.
- **First start:** the shipped shader list is refreshed (more than 95,000 pipelines).

**Known issue:** with the PS5 Pro profile a few black squares may still appear now and then.

## What's in 0.1.3

- **A new launcher:** a new look, a **Game Settings** page with the in-game menu's options before you start, a card-memory estimate for your settings with the last session's real figure, and the console profiles named **Xbox Series X** and **Xbox Series S**.
- **wooL in the pause menu:** **wooL Settings** and **Exit Game** sit under the game's Settings; the Store row is hidden. `WOOL_PAUSE_ENTRY=0` turns this off.
- **First person:** F1 or a short click of the right stick switches it. The wooL menu opens with **Ctrl+F1** or **Shift+F1**, the pause menu's row, or View + Menu on a controller.
- **A new performance panel (F2)**, in all three sizes.
- **A cleaner settings menu:** rows that did nothing are gone, and the DLSS preset (K, L or M) can be chosen.

## What's in 0.1.2

- **Faster in crowds:** the threads that record the game's draw lists now run at high priority. In the busiest streets (9,000+ draws a frame) that gave about 8% more frames in our tests. `WOOL_RECORD_PRIORITY=0` turns it off. On a CPU with 6 to 8 cores, try that if the sound crackles or textures load slowly.
- **Fewer stutters:**
  - A helper thread keeps the shaders' buffer views ready between frames, so returning from the map no longer stalls for up to 0.4 s. `WOOL_HEAP_SCAN_AHEAD=0` turns it off.
  - The copies for new textures are spread over frames, at most 6,000 a frame (`WOOL_MIPS_SEND_BUDGET`, `=0` turns it off). Their views are made on up to 4 threads (`WOOL_DRAIN_MIRRORS_PARALLEL=0` turns that off).
  - In our tests, frames over 100 ms went from 6 to 0, and frames over 50 ms went down by about 45%.
- **Ray-traced shadows and reflections for cars and people:** since 0.1.1, ray-tracing structures that had to be rebuilt in full didn't fit the space the game set aside for them and were left out. Hundreds of cars and people a session lost their ray-traced shadows and reflections. They are now built in wooL's own memory. `WOOL_RT_OVERSIZE_BACKING=0` turns it off.
- **Launcher:** the update window is now a large window with readable release notes. **Update later** closes it, and it opens again the next time you start the launcher.
- **First start:** the shipped shader list is refreshed (90,188 pipelines).

## What's in 0.1.1

- **Clearer picture:**
  - DLSS uses preset K by default (`WOOL_DLSS_PRESET` still picks another).
  - DLSS's picture is sharpened with AMD RCAS at 0.2 by default, safe for HDR. Set it, or turn it off, in the settings menu.
  - Textures use the second level-of-detail bias the console sets for them, so distant signs, walls and road lines are sharper. `WOOL_SECONDARY_MIP_BIAS=0` turns it off.
- **Lighter on the CPU:** the release is built as one optimised program, and wool.exe uses the mimalloc allocator. Busy streets keep the graphics card busier.
- **Series S by default:** Auto now plays as the Series S on every card; a choice you made stays.
- **Frame generation on the performance card:** with frame generation on, the big figure is the rate on screen and the game's own rate sits beside it. Frame generation stays off by default.
- **Stability:**
  - Ray-tracing structure updates that don't match their structure are built in full, which avoids a known cause of "device removed".
  - A lock-balance fix for buffers the game writes, and a safe read of shader data.
  - A shader instruction (`v_interp_p2_f16`) now writes the half it is asked to.
- **First start:** the shipped shader list is refreshed (90,170 pipelines).

## What's in 0.1.0

- **The first start is prepared in the launcher.** wooL reads the shader programs from your own game files, without decryption, and builds every pipeline before the game opens. A new player enters the world with no loading wait and no shader stutter.
- **Updates from the launcher.** It checks for a new version when it opens, checks the SHA-256, and keeps a backup. The **Versions** page goes back to an earlier version, or forward again. Your settings, controls, saves, logs and shader cache are never touched by an update.
- **Faster frames:**
  - The shaders' constants are read in one block instead of many small reads.
  - Mesh shaders run in 32-lane groups, about 20% less card time on the heaviest mesh draws.
  - Some ray-tracing shaders are replaced with hand-written ones that run faster.
- **Fewer stutters:**
  - Texture handles are made ahead on their own thread, giving about 3.5× fewer stutters in our tests.
  - Texture uploads are sent in batches, with about 35× fewer barriers.
  - A memory allocator fix gives 0 out-of-memory retries.
- **Mouse and keyboard:** the mouse is captured when the window is activated.
- **Fog fix:** volumetric fog no longer breaks into blocky squares near walls.
- **Safer saves:** wooL keeps the last 5 earlier versions of every save. The game still loads only the newest one, but if a save is overwritten by mistake, an earlier version is still there. Set `WOOL_SAVE_KEEP=0` to turn this off.

## Benchmark

All numbers below were measured on one PC with a 0.1.0 build from before the fog and save fixes: no extra switches, and no watchers on.

| Part | Model |
|---|---|
| Graphics card | ASUS ROG Strix GeForce RTX 4080 SUPER 16GB GDDR6X White OC Edition |
| Driver | NVIDIA 621.40 |
| CPU | AMD Ryzen 9 9950X, 16 cores / 32 threads |
| Memory | 64 GB DDR5-6000 |
| PCIe | Gen 3 x16. The card supports Gen 4, but this board's slot runs at Gen 3. |
| System | Windows 11 Pro |
| Game settings | 2560×1440 output, DLSS Quality (1712×960 render), frame generation off |

**One 7-minute session** (indoors, countryside, the causeway, then downtown). The game logs its frame rate every 5 seconds.

| Scene | Median fps | Average fps | Lowest 5 s average | Highest 5 s average | Draws per frame |
|---|---|---|---|---|---|
| Indoors (house) | 44.8 | 44.3 | 33.3 | 55.3 | ~8,300 |
| Countryside | 46.0 | 45.5 | 40.5 | 52.9 | ~7,700 |
| Causeway toward downtown | 41.5 | 42.1 | 30.4 | 52.7 | ~7,700 |
| Downtown | 40.6 | 41.3 | 36.1 | 47.6 | ~8,200 |
| **Whole session** | **43.5** | **43.1** | **30.4** | **55.3** | **~8,000** |

- **Frame time:** 23.2 ms on average; 95% of frames were under 26.1 ms (the median of each 5-second window's P95).
- **Stutters:** the slowest single frame in the session was 96 ms. 1 of the 80 five-second windows had a frame over 80 ms, and 10 of 80 had one over 50 ms.
- **Card memory:** at most 10.8 GB of 16 GB.
- **First start, new install** (no cache): 10 min 53 s in the launcher. Then about 9 s in the game, where only 20 of 90,133 pipelines were left to build, and no wait at the world's loading screen.
- The card was about 95% busy, so on this PC the frame rate is limited by the card.

### Long session (137 minutes of gameplay)

The same PC: 137 minutes of gameplay (1,645 five-second windows; menus and loading screens left out). Unlike the session above, the frame rate was capped at 60 fps, some mods were running, and NVIDIA screen recording was on for part of it.

| Median fps | Average fps | Min | Max | Lowest 5% | Lowest 1% |
|---|---|---|---|---|---|
| 45.1 | 45.9 | 24.0 | 60.9 | 35.4 | 32.2 |

| Frame time | Average | P95 | P99 | Worst 5 s window |
|---|---|---|---|---|
| ms | 22.3 | 28.2 | 31.0 | 41.7 |

| Windows under 30 fps | Under 35 fps | Under 40 fps | Over 50 ms |
|---|---|---|---|
| 7 of 1,645 (0.4%) | 60 (3.6%) | 338 (20.5%) | 0 |

- **Card:** about 93% busy on average. Card memory at most 10.9 GB (11,161 MB), shared memory at most 1.7 GB.
- **Lowest moments:** the five lowest windows were all in one stretch of about 3 minutes (24.0 to 28.4 fps, at 9,000 to 13,700 draws per frame).

## Community and support

- Chat, help and news: [Discord](https://discord.gg/cNrZR9qhUx).
- When you report a problem, include the version, your graphics card, its driver, and the log from the launcher's **Logs** page. Keep personal details, saves and game files private.

## License

wooL is free software under the GNU General Public License, version 3 or later. The source code is at [lastpool/wooL](https://github.com/lastpool/wooL). Third-party components and their licenses are listed in `THIRD-PARTY-NOTICES.txt` in the ZIP.

**SHA-256 of `wooL-0.6.2.zip`:** `0f3f9c9c57b3728218919d06fc7efaba4aa348523e6d053147f70820b0ddd672`
