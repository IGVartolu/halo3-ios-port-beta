# Halo 3 iOS Port (BETA)

A native iOS / iPadOS port of the community Halo 3 decompilation: no emulator. Developed and tested on iPad. The game code is compiled for
arm64 and runs directly on iPadOS, with graphics on Metal (through MoltenVK) and sound through Core Audio. 

> **This repository contains no game code, no game files and no app builds.** It documents the project.
> Playing requires your **own Halo 3 Xbox 360 disc + Shaders pack**. Halo is a trademark of Microsoft. This project is not
> affiliated with Microsoft, 343 Industries or Bungie.

## Status: BETA (v2.0.0, build 82)
Tested on :
Ipad mini 8 IOS 27.2

**Works**
- Boot, menus and the campaign lobby; **Sierra 117 is playable**
- Shooting, AI, cutscenes, sound and checkpoints
- Touch controls: a floating joystick, drag-to-look with adjustable look speed, a D-pad and an editable
  layout; Bluetooth game controllers are supported too
- App switching: graphics and sound pause and resume
- 30 fps in normal play; an experimental 60 game-ticks-per-second mode
- A native launcher with settings, disc and shader-pack checks, and a Metal-style performance HUD

**Known issues**
- **Busy fights drop to 12-15 fps.** In a big fight the GPU needs about 60-70 ms per frame (quiet scenes:
  20-30 ms). Measured split of a fight frame:
  - fixed cost per draw (about 1,600 draws): 26-36 ms, mostly binding each draw's constants through MoltenVK
  - pixels: 23-32 ms
  - vertices: 5-11 ms
- **Stutter in new areas** the first time: shaders compile while you play. They are cached, so the same
  area is smooth the next time.
- The iPad gets warm quickly in long sessions.
- The ABI 6 ("bindless") shader pack does not run on iPad (MoltenVK cannot create its bindless tables);
  the ABI 5 pack is used.
- Short hitches when new parts of a map stream in.

## How it works

1. **Game code.** The decompiled C/C++ is compiled with clang for arm64 and linked into the app. A runtime
   layer keeps the game's 32-bit Xbox pointers inside a 4 GB guest memory block and repairs the rest at
   runtime.
2. **Graphics.** The decompilation's Vulkan 1.3 renderer runs on Metal through MoltenVK.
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

- Game code built at `-O2`; a built-in sampling profiler, a GPU frame trace and in-game GPU tests
- MoltenVK GPU memory heaps: about half the cost per draw
- Fewer barriers between the particle updates
- Graphics options (draw distance, model detail, grass); they turned out not to matter in fights

## Next

- Cheaper constant binding per draw (push descriptors, or fewer rebinds)
- A render scale below 1x for the 3D world
- Background shader compiling, so new areas do not stutter
- Long term: a native Metal renderer instead of MoltenVK

## Instructions.
1. **Install the IPA** with your sideloading tool.
   - To update later, install *over* the existing app. **Never delete the app**:
     that also deletes your disc files, shader pack and saves.
2. **Open the app once**, so its folder appears in
   **Files › On My iPad › Halo 3**.
3. **Put in that Halo 3 folder:**
   - your own original **Halo 3 (Xbox 360) disc image** (`.iso`)
   - the **shader pack** `halo3_shaders.pack`, built from that same disc (Do this with Claude on your PC)
   
4. **Open the app.** It finds the ISO by itself; tap **Extract to a folder**
   (needs about 7 GB free). This happens only once.
5. **Check the Shader pack section** in the launcher: it must say
   ✅ *ready*. If it says ❌ *incomplete*, the copy didn't finish:
   delete the file and copy it again (a USB copy via the Apple Devices app or
   iTunes is the most reliable).
6. Press **Play**.



## Credits

- The Halo 3 decompilation project (summers-aaron/halo-3), which this port builds on
- MoltenVK and SPIRV-Tools (Khronos Group)
- iPad port and app: IGVartolu/IGGhost
- Everything is done with Claude. I have 0 programming knowledge.
