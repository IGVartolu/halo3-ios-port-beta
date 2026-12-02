# Halo 3 iOS Port (BETA)

A native iOS / iPadOS port of the community Halo 3 decompilation: no emulator. Developed and tested on iPad. The game code is compiled for
arm64 and runs directly on iPadOS, with graphics on Metal (through MoltenVK) and sound through Core Audio.

> **This repository contains the app builds (IPA) and this documentation: no source code and no game files.**
> Playing requires your **own Halo 3 Xbox 360 disc + Shaders pack**. Halo is a trademark of Microsoft. This project is not
> affiliated with Microsoft, 343 Industries or Bungie.

## Status: BETA (v2.0.0, build 141)
Tested on:
- iPad mini 8 (iPadOS 27.2): main test device
- iPhone 17 Pro: steady 30 fps on Sierra 117 at high settings
- iPhone Air (runs; lower frame rates in big levels)

**Works**
- Boot, menus and the campaign; **Sierra 117, Crow's Nest, Outskirts, The Storm, Floodgate and The Ark are playable**
- Shooting, AI, cutscenes, sound and checkpoints
- **Vehicles**: the jittering and jumping Warthogs are fixed
- **Frame rate 30, 40 or 60**:
  - **30** matches the console: the most stable, coolest and best for long sessions
  - **40** (new): every third refresh of a 120 Hz screen, so perfectly even; a steady 40 on The Ark on iPad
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
- A **small graphical glitch** sometimes appears on the **Hunter's shooting effect**.
- **Frame rate 60** is experimental: big fights run at about 45-55 fps, and the device gets warm within a few minutes.
- At 30 or 40 the device stays cool much longer than at 60. Cool & battery helps too.
- The **first visit** to a mission prepares its shaders while you play: a few short hitches the first time, gone on
  later visits.
- Heavy fights can dip below 30 fps at 1728 x 960 and above.
- Older iPhones (A15 chip and earlier) are too slow for the campaign, even at the lowest settings.
- The ABI 6 ("bindless") shader pack does not run on iPad; the ABI 5 pack is used.

## Performance: The Storm, build by build

Measured from the game's own logs on the iPad during normal play of **The Storm** (one of the heaviest missions).
"Mode" is the launcher's Frame rate; the 60 fps rows use high settings unless noted. Cutscenes (30 by design) are
left out of the fps numbers.

| Build | Mode | Avg fps | Worst 10% | Time at target | GPU per frame | Busiest CPU thread (avg / peak) | Hitches of 0.25 s+ | RAM 30 s in / peak |
|---|---|---|---|---|---|---|---|---|
| 127 | 60 | 52.1 | 31.2 | 42% | 15.0 ms | 61% / 94% | 3 in 3 min | 1.9 / 2.6 GB |
| 129 | 30 | 29.1 | 28.5 | 96% | (30 fps cap*) | 26% / 59% | 5 in 5 min | 2.3 / 3.1 GB |
| 129 | 30 (long session) | 29.2 | 28.5 | 92% | (30 fps cap*) | 37% / 75% | 17 in 15 min | 2.3 / 3.7 GB |
| 130 | 60 | 49.2 | 41.7 | 17% | 17.0 ms | 62% / 99% | 12 in 7 min | 2.5 / 3.1 GB |
| 131 | 60 | 50.2 | 41.7 | 20% | 16.9 ms | 73% / 99% | 6 in 10 min | 2.8 / 3.7 GB |
| 131 | 60, low settings | 53.9 | 45.1 | 35% | 15.2 ms | 66% / 96% | 3 in 6 min | 2.8 / 3.7 GB |
| 140 | 60 | 52.2 | 45.3 | 27% | 18.8 ms | **47% / 82%** | **1 in 7 min** | 3.0 / 3.7 GB |

\* At the 30 fps cap the iPad lowers its GPU clock to fill each frame, so the GPU time is not a measure of work there.

**What the numbers show**
- **30 fps** has been steady for a long time: 92-96% of the time at target.
- **Smoothness:** the "worst 10%" at 60 rose from 31 to 45 fps, and hitches dropped from 12 to 1 in a session. The
  shader-building fix of build 135 removed most of them (on The Ark, 49 freezes in build 134 became 2 in build 138).
- **CPU:** the busiest CPU thread went from up to 99% to 82% at 60 fps in build 140; build 141 takes out the next
  big part (about a third of what is left).
- **RAM** crept up with every visit to The Storm, because its list of shaders grew (6,055 -> 13,809). Build 141 caps
  it: only shaders a mission really uses are prepared, at most 8,000.
- **GPU:** about 15-19 ms per frame in fights at 60: close to the 16.7 ms a 60 fps frame allows, which is why big
  fights stay around 45-55.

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
5. **Hunter effect glitch:** find and fix it.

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
