# Halo 3 iOS Port (BETA)

A native iOS / iPadOS port of the community Halo 3 decompilation: no emulator. Developed and tested on iPad. The game code is compiled for
arm64 and runs directly on iPadOS, with graphics on Metal (through MoltenVK) and sound through Core Audio.

> **This repository contains the app builds (IPA) and this documentation: no source code and no game files.**
> Playing requires your **own Halo 3 Xbox 360 disc + Shaders pack**. Halo is a trademark of Microsoft. This project is not
> affiliated with Microsoft, 343 Industries or Bungie.

## Status: BETA (v3.0.0, build 150)
Tested on:
- iPad mini 8 (A20 Pro chip, 12 GB, 60 Hz screen, iPadOS 27.2): main test device
- iPhone 17 Pro: steady 30 fps on Sierra 117 at high settings
- iPhone Air (runs; lower frame rates in big levels)

**Works**
- Boot, menus and the campaign; **Sierra 117, Crow's Nest, Outskirts, The Storm, Floodgate and The Ark are playable**
- Shooting, AI, cutscenes, sound and checkpoints
- **Vehicles**: the jittering and jumping Warthogs are fixed
- **Frame rate 30, 40 or 60**:
  - **30** matches the console: the most stable, coolest and best for long sessions
  - **40** (new): smoother than 30 and cooler than 60; a steady 40 on The Ark on iPad. Perfectly even on
    120 Hz screens (every third refresh); on 60 Hz screens frames alternate between one and two refreshes
  - **60**: on iPad an average of **58 fps on The Storm**, about 50-55 in the biggest fights, and the iPad
    **stays cool** in most sessions (it used to turn warm within about a minute)
- **Cutscenes play correctly at every frame rate**: they run at the game's own 30 and the story continues into the
  next mission
- **Play styles** at the top of the launcher: Best look, Balanced, Cool & battery or Custom, with a recommendation
  for your device (chip and memory)
- **Almost no stutter in new areas**: shaders are built side by side in the background, so the game no longer
  freezes while a new area loads its effects
- **Less RAM**: each mission prepares only the shaders it really uses, and the last mission's shaders, textures and
  buffers are freed when you change mission
- A shader backup in the app's folder, and a button to save it elsewhere
- **Checkpoints from another frame rate**: a save made at 30 continues at 60 (or the other way round), and dying
  brings you back to your last checkpoint
- **Loading screens use far less CPU**: the game no longer spins while it waits (main thread 55% -> 7% busy)
- Touch controls: a floating joystick, drag-to-look with adjustable look speed, a D-pad and an editable
  layout; Bluetooth game controllers are supported too
- App switching: graphics and sound pause and resume
- A native launcher with settings, disc and shader-pack checks, and a Metal-style performance HUD

> **Tip:** 1152 x 640 at Frame rate 30 or 40 gives the steadiest play. 1728 x 960 and 2304 x 1280 look sharper but
> dip more in fights.

**Known issues**
- **Small graphical glitches** can sometimes appear on the **Hunter's shooting effect** and on the **Scarab**
  (seen on The Storm).
- At 60 fps the **Hunter's shots** can make the sound glitch a little.
- **iPhones** have less GPU headroom than the iPad: on big levels like Outskirts an iPhone 17 Pro holds 30 fps most of
  the time but dips to about 20 in heavy moments.
- At 30 or 40 the device stays cool longer than at 60. Cool & battery helps too.
- The **first visit** to a mission prepares its shaders while you play: a few short hitches the first time, gone on
  later visits.
- Heavy fights can dip below 30 fps at 1728 x 960 and above.
- Older iPhones (A15 chip and earlier) are too slow for the campaign, even at the lowest settings.
- The ABI 6 ("bindless") shader pack does not run on iPad; the ABI 5 pack is used.

## Performance: The Storm, build by build

From the game's own logs on the **iPad mini 8 (A20 Pro chip, 12 GB)**, playing **The Storm** from the start (one
of the heaviest missions). Cutscenes (30 fps by design) are left out of the fps numbers.

| Build | Resolution | FPS setting | Graphics | Fight load (effects avg / peak) | Time in big fights | Avg fps | Worst 10% | GPU / frame | CPU (render thread avg / peak) | Hitches | RAM (start / peak) | Heat |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 127 | 1152 x 640 | 60 | high | 60 / 206 | 11% | 52 | 31 | 15.0 ms | 61% / 94% | 3 | 1.9 / 2.5 GB | warm after 0:38 |
| 129 | 1152 x 640 | 30 | high | 106 / 218 | 52% | 29 | 29 | (capped) | 33% / 75% | 18 in 15 min | 2.3 / 3.6 GB | warm after 4:11 |
| 130 | 1152 x 640 | 60 | high | 112 / 204 | 66% | 49 | 42 | 17.0 ms | 61% / 99% | 12 | 2.5 / 3.0 GB | stayed cool |
| 131 | 1152 x 640 | 60 | high | 93 / 212 | 45% | 50 | 42 | 16.9 ms | 73% / 99% | 6 | 2.7 / 3.6 GB | warm after 0:55 |
| 131 | 1152 x 640 | 60 | low | 93 / 214 | 46% | 54 | 45 | 15.2 ms | 66% / 96% | 3 | 2.7 / 3.6 GB | warm after 0:39 |
| 140 | 1152 x 640 | 60 | high | 87 / 174 | 38% | 52 | 45 | 18.8 ms | 40% / 82% | 1 | 2.9 / 3.6 GB | warm after 3:45 |
| **141** | **1152 x 640** | **60** | **high** | 95 / 186 | 47% | **54** | **45** | 18.6 ms | **29% / 76%** | **0** | **2.2 / 2.9 GB** | warm after 0:45 |
| 141 | 1152 x 640 | 30 | high | 85 / 184 | 33% | 29 | 29 | (capped) | 12% / 23% | 0 | 2.2 / 2.9 GB | warm after 1:45 |
| 142 | 1152 x 640 | 60 | high | 85 / 211 | 34% | 53 | 42 | 16.9 ms | 38% / 88% | 1 | 1.7 / 2.6 GB | stayed cool (7:25) |
| 143 | 1152 x 640 | 60 | high | 92 / 193 | 47% | 58 | 51 | 15.3 ms | 38% / 90% | 0 | 1.8 / 2.8 GB | stayed cool (9:45) |
| 144 | 1152 x 640 | 60 | high | 88 / 183 | 39% | 58 | 52 | 15.5 ms | 34% / 85% | 1 | 2.0 / 2.8 GB | stayed cool (8:50) |
| 144 | 1152 x 640 | 60 | high | 87 / 181 | 41% | 58 | 50 | 15.4 ms | 32% / 82% | 0 | 2.2 / 2.8 GB | warm after 1:45 (iPad started warm) |
| 146 | 1152 x 640 | 60 | high | 86 / 197 | 38% | 59 | 55 | 15.1 ms | 32% / 71% | 0 | 2.2 / 2.9 GB | stayed cool (9:05) |
| **149 / 150** | **1152 x 640** | **60** | **high** | 85 / 181 | 40% | **58** | **53** | **15.3 ms** | **29% / 80%** | **0** | **2.2 / 2.8 GB** | **stayed cool (7:45)** |

- **Graphics:** high = draw distance 1x, model detail high, grass on, textures high; low = short, low, off, medium.
- **Fight load:** how much shooting and action was on screen, measured as effect updates per frame (gunfire,
  plasma and needler shots, contrails, explosions, sparks, all updated every frame). Quiet walking is about 15-40;
  a big firefight with many enemies is 100-220. **Time in big fights** is the share of the session spent at 100+.
  Every session played through The Storm's big battles (the peaks of 174-218 are its largest firefights). The logs
  do not count enemies or kills directly.
- **Hitches:** frames of 0.25 s or longer during play (not counting the mission's loading or switching away from the
  app); sessions of 3-15 minutes.
- **RAM start:** 30 seconds into the mission. **Heat:** time in the mission until iPadOS reports "warm"; it never went
  above warm.
- **GPU** at 30 fps is capped: the iPad lowers its clock to fill each frame, so that number is not comparable.
- **Worst 10%** for builds 142 and later: the slowest tenth of the seconds in the mission (cutscenes left out); by that
  method build 141 at 60 is 41.
- **CPU** for builds 142 and later: the drawing thread (it records the GPU commands), from the built-in profiler.
- **Resolution:** every run in this table used 1152 x 640, so it does not explain the heat differences; a lower
  resolution (576 x 320) or Frame rate 30 / 40 means less GPU work and a cooler device.

**What builds 142-150 changed** (the "3.0" work: measured first, then changed, one step per build)
- **Effects on the GPU: 6.3 ms -> 1.0 ms per frame.** Explosions, gunfire, contrails and sparks are updated on the
  GPU by many small jobs. Metal ran them strictly one after another; now they run side by side (our MoltenVK).
  The average at 60 rose from **53 to 58 fps** and the worst 10% from **41 to 53 fps**.
- **Heat at 60:** **5 of 6 sessions stayed cool** for the whole 7-10 minutes (before: warm after about a minute).
  The one warm session started on an iPad that was already warm.
- **GPU per frame: 18.6 -> 15.3 ms**, under the 16.7 ms a 60 fps frame allows, so there is headroom now.
- **Less CPU while loading:** the game spun in its loading-screen wait (up to 140 million turns per loading screen,
  its main thread 55% busy); it now rests 1 ms between checks (7% busy), with the same loading time.
- **Less CPU in play:** streamed game data is no longer hash-checked a second time, and touch input is read at the
  game's frame rate instead of the screen's.
- **Measured and left out:** clearing inside open drawing passes (every such clear came with a real switch of
  targets) and skipping depth saves (only 2% are thrown away unread): nothing to gain, so no change.

**What it showed up to build 141**
- **Smoothness:** hitches went from 12 to **0**, and the worst 10% of 60 fps play rose from 31 to 45 fps.
- **CPU:** the render thread dropped from up to 99% to **76%** (average 73% -> **29%**): fights at 60 are no longer
  held back by the CPU.
- **RAM:** build 141 is back to **2.2 GB** at the start (from 2.9 GB) and peaks lower (2.9 instead of 3.6 GB).
- **GPU** is now the limit at 60: 15-19 ms per frame in fights, close to the 16.7 ms a 60 fps frame allows, so big
  fights stay around 45-55.
- **Heat:** at 60 the iPad turns warm within about a minute in most runs; at 30 after 2-5 minutes.
- **30 fps on build 141:** a flat 30 (worst 10% also 29), no hitches, and the render thread at only 12% on average.

### Heat by frame rate

All sessions on the iPad mini 8 (A20 Pro) at 1152 x 640. "Warm" is what iPadOS reports (its first heat step); **no
session ever went above warm**. Times are from starting the game.

| Frame rate | Build | Mission (graphics, length) | When it turned warm |
|---|---|---|---|
| **30** | 129 | The Storm (high, 5 min) | after 4:40 |
| **30** | 129 | The Storm (high, 16 min) | after 4:40; cooled down in the menu, warm again after 10:55 |
| **40** | 134 | Floodgate + The Ark (high, 17 min) | **never** |
| **40** | 138 | The Ark (low, 5 min) | after 3:05 |
| **60** | 127 | The Storm (high, 3 min) | after 1:00 |
| **60** | 130 | The Storm (high, 8 min) | **never** |
| **60** | 131 | The Storm (high, 10 min) | after 1:25 |
| **60** | 131 | The Storm (high, heaps off, 9 min) | after 1:10 |
| **60** | 131 | The Storm (low, 7 min) | after 1:00 |
| **60** | 140 | The Storm (high, 9 min) | after 4:45 |
| **60** | 141 | The Storm (high, 9 min) | after 1:20 |
| **30** | 141 | The Storm + Floodgate (high, 7 min) | after 2:20 |
| **60** | 142 | The Storm + Floodgate (high, 7 min) | **never** |
| **60** | 143 | The Storm + Floodgate (high, 10 min) | **never** |
| **60** | 144 | The Storm + Floodgate (high, 9 min) | **never** |
| **60** | 144 | The Storm + Floodgate (high, 9 min, iPad already warm at the start) | after 1:45 |
| **60** | 146 | The Storm + Floodgate (high, 9 min) | **never** |
| **60** | 149 | The Storm + Floodgate (high, 8 min) | **never** |

**In short:** up to build 141, 60 fps made the iPad warm after **1-1.5 min**. Since builds 142-143, **60 fps stays
cool** in 5 of 6 sessions of 7-10 minutes. 30 and 40 remain the coolest choice for very long sessions.

### Record: highest resolution, longest cool session

Build 149 (same game code as 150) on the iPad mini 8 (A20 Pro): **The Ark at 1728 x 960**, Frame rate 60, high
graphics, Best look, **21 minutes** of play.

| Resolution | Avg fps | Worst 10% | GPU / frame | CPU (drawing thread avg / peak) | Effects avg / peak | Time in big fights | Hitches | RAM (start / peak) | Heat |
|---|---|---|---|---|---|---|---|---|---|
| **1728 x 960** | **33** | **26** | 28.7 ms | 21% / 37% | 71 / 236 | 18% | 15 | 1.6 / 3.1 GB | **never warm (21 min)** |

- **The longest session yet without the iPad turning warm**, at 2.25 times the pixels of 1152 x 640.
- Each 2-minute stretch averaged between 27 and 42 fps; the GPU is the limit here (28.7 ms a frame, a 30 fps frame
  has 33.3 ms), so at this resolution the game plays at about 30, whatever the Frame rate setting.
- Hitches: pauses of a quarter second or more, 15 in 21 minutes; the drawing thread is far from busy (21%).

## Changelog

**Build 150: version 3.0** (latest, `Halo3-3.0.0-150.ipa`)
- **Effects side by side on the GPU**: 6.3 -> 1.0 ms per frame; The Storm at 60 from 53 to 58 fps average, worst 10%
  from 41 to 53 fps, and the iPad stays cool at 60
- **Checkpoints from another frame rate**: no more endless reloading of a level (Outskirts at 60 fps on iPhone), the
  checkpoint continues at the frame rate you picked, and dying brings you back to your last checkpoint
- **Loading screens**: the game rests between checks instead of spinning (CPU 55% -> 7%), in every play style
- **App icon on iPhone** (it was missing; iPads already had it)
- Play-style options follow the last style you picked, also after you change a setting (like 60 fps)
- Less CPU: streamed data is no longer hash-checked twice; touch is read at the game's frame rate
- New measurements in the log: effect time per frame, why drawing passes end, depth saves, loading waits, repeated
  level loads

**Build 141** (`Halo3-2.0.0-141.ipa`)
- Less CPU work in fights: MoltenVK no longer walks thousands of buffers for every pass
- Less RAM: missions prepare only the shaders they really use (at most 8,000), on every device

**Build 140**
- "GPU memory heaps: off" now really turns heaps off, and MoltenVK registers far fewer resources per pass: the
  busiest CPU thread at 60 fps dropped from up to 99% to 82%

**Build 139**
- Resolution 576 x 320 (for older iPhones; experimental)

**Builds 133-135**
- New: **Frame rate 40**, and new launcher descriptions
- Fixed: most **freezes in new areas** (shaders are now built side by side instead of one after another)
- Fixed: a checkpoint made at another frame rate no longer changes the game speed

**Build 132**
- Fixed: **cutscenes replaying** at higher frame rates: cutscenes now run at the game's own 30

**Builds 126-131**
- Fixed: **jittering and jumping vehicles** (Warthogs)
- Improved: first visits to a mission prepare fewer shaders; empty effect updates are skipped

**Build 125**
- New: play styles in the launcher, Texture quality (High / Medium), Motion blur switch, a cleaner launcher
- Improved: much less RAM (about 1.3-1.9 GB in the menu after a mission instead of 2.4 GB+), less heat, less
  stutter on repeat visits, pipeline cache off by default, mission data preloading fixed

**Build 112**
- iPhone support: installs on iPhone and iPad; touch buttons scaled for iPhone screens

**Build 111**
- New: Preparing shaders screen after Play, much faster shader preparation, 1728 x 960 resolution, shader backup,
  background shader compiling, mission data in memory
- Improved: Sierra 117 and Crow's Nest at a steady 30 fps (1152 x 640); fights from 12-15 fps to ~25-30 fps

Full notes: see [Releases](../../releases).

## Plan

1. **GPU, dynamic resolution** (Cool & battery): when a frame gets heavy, draw it slightly smaller for a moment so the
   frame rate holds; mainly for iPhones, which have the least headroom.
2. **GPU, particles and decals:** the drawing pass with smoke, fire and decals is the most expensive one (about
   3.6 ms on iPad, far more on iPhone); drawing particles at a lower resolution would cut that.
3. **CPU, shader constants:** packing the game's shader constants is the drawing thread's biggest job; making it
   cheaper lowers CPU heat and helps the busiest fights.
4. **Faster first visits:** fewer short hitches while a mission learns its shaders.
5. **Hunter and Scarab effect glitches**, and the Hunter's sound at 60 fps.

## How it works

1. **Game code.** The decompiled C/C++ is compiled with clang for arm64 and linked into the app. A runtime
   layer keeps the game's 32-bit Xbox pointers inside a 4 GB guest memory block and repairs the rest at
   runtime.
2. **Graphics.** The decompilation's Vulkan 1.3 renderer runs on Metal through MoltenVK (our own build of
   MoltenVK, with a faster shader cache lookup and much less work per draw).
3. **Shaders.** The Xbox 360 GPU programs (8,341 of them) are translated ahead of time from Xenos microcode
   to SPIR-V into a **shader pack** that each player builds from their own disc. MoltenVK turns them into
   Metal shaders; each mission learns which ones it needs.
4. **App.** A native launcher (settings, disc and shader-pack status), touch controls, an in-game settings
   menu and a performance HUD.

## Instructions
1. **Install the IPA** with your sideloading tool.
   - To update later, install *over* the existing app. **Never delete the app**:
     that also deletes your disc files, shader pack and saves.
2. **Open the app once**, so its folder appears in
   **Files › On My iPad › Halo 3** (on iPhone: **On My iPhone**).
3. **Put in that Halo 3 folder:**
   - your own original **Halo 3 (Xbox 360) disc image** (`.iso`)
   - the **shader pack** `halo3_shaders.pack`, built from that same disc (Do this with Claude on your PC)

4. **Open the app.** It finds the ISO by itself; tap **Extract to a folder**
   (needs about 7 GB free). This happens only once.
5. **Check the Shader pack section** in the launcher: it must say
   ✅ *ready*. If it says ❌ *incomplete*, the copy didn't finish:
   delete the file and copy it again (a USB copy via the Apple Devices app or
   iTunes is the most reliable).
6. Pick a **Play style** at the top of the launcher (the recommended one is selected the first time).
7. Press **Play**.

## Credits

- The Halo 3 decompilation project (summers-aaron/halo-3), which this port builds on
- MoltenVK and SPIRV-Tools (Khronos Group)
- iPad port and app: IGVartolu/IGGhost
- Everything is done with Claude. I have 0 programming knowledge.
