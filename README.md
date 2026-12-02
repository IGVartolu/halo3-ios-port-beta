# Halo 3 iOS Port (BETA)

A native iOS / iPadOS port of the community Halo 3 decompilation: no emulator. Developed and tested on iPad. The game code is compiled for
arm64 and runs directly on iPadOS, with graphics on Metal (through MoltenVK) and sound through Core Audio.

> **This repository contains the app builds (IPA) and this documentation: no source code and no game files.**
> Playing requires your **own Halo 3 Xbox 360 disc + Shaders pack**. Halo is a trademark of Microsoft. This project is not
> affiliated with Microsoft, 343 Industries or Bungie.

## Status: BETA (v2.0.0, build 141)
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
  - **60** (experimental): 60 in quiet parts, about 45-55 in big fights, more heat
- **Cutscenes play correctly at every frame rate**: they run at the game's own 30 and the story continues into the
  next mission
- **Play styles** at the top of the launcher: Best look, Balanced, Cool & battery or Custom, with a recommendation
  for your device (chip and memory)
- **Almost no stutter in new areas**: shaders are built side by side in the background, so the game no longer
  freezes while a new area loads its effects
- **Less RAM**: each mission prepares only the shaders it really uses, and the last mission's shaders, textures and
  buffers are freed when you change mission
- A shader backup in the app's folder, and a button to save it elsewhere
- Touch controls: a floating joystick, drag-to-look with adjustable look speed, a D-pad and an editable
  layout; Bluetooth game controllers are supported too
- App switching: graphics and sound pause and resume
- A native launcher with settings, disc and shader-pack checks, and a Metal-style performance HUD

> **Tip:** 1152 x 640 at Frame rate 30 or 40 gives the steadiest play. 1728 x 960 and 2304 x 1280 look sharper but
> dip more in fights.

**Known issues**
- **Small graphical glitches** can sometimes appear on the **Hunter's shooting effect** and on the **Scarab**
  (seen on The Storm).
- **Frame rate 60** is experimental: big fights run at about 45-55 fps, and the device gets warm within a few minutes.
- At 30 or 40 the device stays cool much longer than at 60. Cool & battery helps too.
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
| **141** | **1152 x 640** | **30** | **high** | 85 / 184 | 33% | **29** | **29** | (capped) | **12% / 23%** | **0** | **2.2 / 2.9 GB** | warm after 1:45 |

- **Graphics:** high = draw distance 1x, model detail high, grass on, textures high; low = short, low, off, medium.
- **Fight load:** how much shooting and action was on screen, measured as effect updates per frame (gunfire,
  plasma and needler shots, contrails, explosions, sparks, all updated every frame). Quiet walking is about 15-40;
  a big firefight with many enemies is 100-220. **Time in big fights** is the share of the session spent at 100+.
  Every session played through The Storm's big battles (the peaks of 174-218 are the largest firefights, with Hunters
  and the Scarab). The logs do not count enemies or kills directly.
- **Hitches:** frames of 0.25 s or longer during play (not counting the mission's loading or switching away from the
  app); sessions of 3-15 minutes.
- **RAM start:** 30 seconds into the mission. **Heat:** time in the mission until iPadOS reports "warm"; it never went
  above warm.
- **GPU** at 30 fps is capped: the iPad lowers its clock to fill each frame, so that number is not comparable.
- **Resolution:** every run in this table used 1152 x 640, so it does not explain the heat differences; a lower
  resolution (576 x 320) or Frame rate 30 / 40 means less GPU work and a cooler device.

**What it shows**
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

**In short:** at 60 fps the iPad usually turns warm after **1-1.5 min**, at 30 fps after **2:20-4:40**: about **2-4 times
later**. 30 and 40 are the better choice for long sessions; 60 is best kept for shorter ones.

## Changelog

**Build 141** (latest, `Halo3-2.0.0-141.ipa`)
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

1. **CPU:** the next big part of the CPU's work per frame is packing the game's shader constants (about a third of
   the busiest thread); making that cheaper brings 60 fps fights closer to 60 and lowers heat at 30 and 40.
2. **RAM:** keep a mission's memory flat across visits (build 141's cap), and give back more of a finished
   mission's memory in the menu.
3. **GPU:** particles and effects are the biggest single GPU cost in big fights; cheaper effects would help 60 fps
   and heat.
4. **Faster first start after an update** (iOS forgets its compiled shaders when the app is reinstalled).
5. **Hunter and Scarab effect glitches:** find and fix them.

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
