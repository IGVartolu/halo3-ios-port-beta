# Halo 3 iOS Port (BETA)

A native iOS / iPadOS port of the community Halo 3 decompilation: no emulator. Developed and tested on iPad. The game code is compiled for
arm64 and runs directly on iPadOS, with graphics on Metal (through MoltenVK) and sound through Core Audio. 

> **This repository contains the app builds (IPA) and this documentation: no source code and no game files.**
> Playing requires your **own Halo 3 Xbox 360 disc + Shaders pack**. Halo is a trademark of Microsoft. This project is not
> affiliated with Microsoft, 343 Industries or Bungie.

## Status: BETA (v2.0.0, build 125)
Tested on :
Ipad mini 8 IOS 27.2, and iPhone Air (runs; lower frame rates in big levels)

**Works**
- Boot, menus and the campaign; **Sierra 117, Crow's Nest, Outskirts and The Storm are playable**
- Shooting, AI, cutscenes, sound and checkpoints
- **30 fps** in campaign play at 1152 x 640; a sharper **1728 x 960** option (25-30 fps) and 2304 x 1280
- **Play styles** at the top of the launcher: Best look, Balanced, Cool & battery or Custom, with a recommendation
  for your device (chip and memory)
- **Less RAM**: each mission prepares only its own shaders, and the last mission's shaders, textures and buffers are
  freed when you change mission
- **Little shader stutter**: each mission's shaders are prepared behind its loading screen, and a mission learns
  its shaders, so a second visit runs almost without stutter
- A shader backup in the app's folder, and a button to save it elsewhere
- Touch controls: a floating joystick, drag-to-look with adjustable look speed, a D-pad and an editable
  layout; Bluetooth game controllers are supported too
- App switching: graphics and sound pause and resume
- A native launcher with settings, disc and shader-pack checks, and a Metal-style performance HUD

> **Tip:** the lower the resolution, the higher and steadier the fps. 1152 x 640 gives the most stable 30 fps;
> 1728 x 960 and 2304 x 1280 look sharper but dip more in fights.

**Known issues**
- **Vehicles jitter or jump** when standing still or touching the ground.
- The **first visit** to a mission uses a lot more memory (up to about 3 GB) and stutters while it learns; later
  visits are fine. Devices with 6 GB or less may close on a first visit.
- The device gets warm after a few minutes of play; Cool & battery helps a little.
- Heavy fights can dip below 30 fps, especially at 1728 x 960 and above.
- **Play missions at Frame rate 30.** The experimental 60 mode runs the game twice as fast and can break
  cutscenes (one kept replaying); it is fine in menus.
- The ABI 6 ("bindless") shader pack does not run on iPad; the ABI 5 pack is used.

## Changelog

**Build 125** (latest, `Halo3-2.0.0-125.ipa`)
- New: play styles in the launcher, Texture quality (High / Medium), Motion blur switch, a cleaner launcher
- Improved: much less RAM (about 1.3-1.9 GB in the menu after a mission instead of 2.4 GB+), less heat, less
  stutter on repeat visits, pipeline cache off by default, mission data preloading fixed
- Older chips (A15 and earlier): textures are converted automatically (not tested on such a device yet)

**Build 112** (`Halo3-2.0.0-112.ipa`)
- iPhone support: installs on iPhone and iPad; touch buttons scaled for iPhone screens (not tested yet)

**Build 111**
- New: Preparing shaders screen after Play (all shaders ready in ~1-2 s, no shader stutter), much faster
  shader preparation, 1728 x 960 resolution, shader backup, background shader compiling, mission data in memory
- Improved: Sierra 117 and Crow's Nest at a steady 30 fps (1152 x 640); fights from 12-15 fps to ~25-30 fps;
  smooth main menu, mission starts and cutscenes
- Fixed: black boxes at mission start, multi-second stalls when a mission loaded, no sound after Preparing
  shaders, Resume Solo Game preparing the wrong mission

Full notes: see [Releases](../../releases).

## How it works

1. **Game code.** The decompiled C/C++ is compiled with clang for arm64 and linked into the app. A runtime
   layer keeps the game's 32-bit Xbox pointers inside a 4 GB guest memory block and repairs the rest at
   runtime.
2. **Graphics.** The decompilation's Vulkan 1.3 renderer runs on Metal through MoltenVK (our own build of
   MoltenVK, with a much faster shader cache lookup).
3. **Shaders.** The Xbox 360 GPU programs (8,341 of them) are translated ahead of time from Xenos microcode
   to SPIR-V into a **shader pack** that each player builds from their own disc. MoltenVK turns them into
   Metal shaders, and compiled pipelines are cached on the device.
4. **App.** A native launcher (settings, disc and shader-pack status), touch controls, an in-game settings
   menu and a performance HUD.

## The shader work so far

- Started with the ABI 5 pack built from the disc with the decompilation's `shaderpack` tool.
- Found the pack had been built without Khronos's `spirv-opt`; built the optimizer and rebuilt the packs
  (28-38% smaller shader code). Result: no measurable change in fights.
- Scanned all 2,896 translated shader modules: no dynamically indexed register arrays and almost no switch
  dispatchers, so the shader code itself is not the bottleneck.
- In-game GPU experiments (switching parts of the work off for a few seconds and timing the GPU) then
  showed where a fight frame's time really goes: the fixed cost per draw, and pixel work.

## Performance work so far

- Measured where a frame's GPU time goes (in-game GPU tests and per-pass timing): mostly pixels, compute work
  for particles and effects, and vertices; the cost per draw turned out small
- Shaders prepared before playing (only ~1-2 s, thanks to a faster MoltenVK shader lookup) and compiled in the
  background when new: the stutter in new areas is gone
- MoltenVK GPU memory heaps, fewer barriers, game code at `-O2`
- A fractional render scale (1728 x 960) between 1x and 2x
- Memory: per-mission shaders, and the last mission's shaders, textures and buffers freed at each mission change
- Heat: the game no longer keeps the processor busy while waiting, no big cache writes during play

## Next

- Less memory on a mission's first visit, so phones stay safe
- Cheaper particles and effects (the biggest GPU cost in big levels), for less heat
- A steady 30 fps in heavy fights at 1728 x 960
- 60 fps where it is safe: automatically in the menu, 30 in missions

## Instructions.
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
