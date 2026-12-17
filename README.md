# wooL

💬 [Join wooL on Discord](https://discord.gg/cNrZR9qhUx) · ☕ [Support on Ko-fi](https://ko-fi.com/lastpool)

**[Download wooL 0.1.0 for Windows x64](https://github.com/lastpool/wooL-releases/releases/tag/v0.1.0)**

wooL is a standalone Windows x64 compatibility layer that runs a console title on a PC, from a copy of the game that you supply. It focuses on steady frame rates, few stutters, and a first start that's ready when you enter the world.

**This repository and its release ZIP contain no game files, game assets, saves or caches.** You supply your own copy of the game. wooL is independent of the game's developer and publisher.

## Requirements

- Windows 11 x64 is tested. Windows 10 is untested.
- An NVIDIA GeForce RTX card is the tested configuration. AMD and Intel cards are untested.
- About 5 GB of free disk space for the shader cache.

## Quick start

1. Download `wooL-0.1.0.zip` and `wooL-0.1.0.zip.sha256` from the [release](https://github.com/lastpool/wooL-releases/releases/tag/v0.1.0).
2. Check the hash with `Get-FileHash -Algorithm SHA256 .\wooL-0.1.0.zip` in PowerShell, and compare it with the `.sha256` file.
3. Extract the ZIP to a folder of your own, outside the game's folder.
4. Run `wool-launcher.exe`, and choose the folder of your own copy of the game. You're asked once.
5. Press **Play**.

**The first start** reads the shaders from your own game files and prepares all of them in the launcher, before the game opens. It takes about 10 minutes, once. After that the game opens with nothing left to prepare, and later starts are fast.

The first time, Windows asks once for permission to set NVIDIA's shader cache size for `wool.exe`.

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

**SHA-256 of `wooL-0.1.0.zip`:** `f689004366df5dfb32251abc57c4604f500c70b831dafff0c308e1bef7858776`
