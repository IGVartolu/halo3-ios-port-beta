# Halo 3 iOS Port (BETA)

A native iOS / iPadOS port of the community Halo 3 decompilation: no emulator. The game code is compiled for arm64
and runs directly on iPadOS, with graphics on Metal (through MoltenVK) and sound through Core Audio.

> **This repository contains the app builds (IPA) and this documentation: no source code and no game files.**
> Playing requires your **own Halo 3 Xbox 360 disc + Shaders pack**. Halo is a trademark of Microsoft. This project is not
> affiliated with Microsoft, 343 Industries or Bungie.

**Download:** the latest IPA is on the [Releases](../../releases) page. Install it **over** the existing app: never
delete the app (that deletes your disc files, shader pack and saves).

## Status: BETA (v3.3.0, build 216)

Tested on the **iPad mini 8** (A20 Pro, main test device), **iPhone 17 Pro** and **iPhone Air**.

**Works**
- Boot, menus and the campaign: **Sierra 117, Crow's Nest, Outskirts, The Storm, Floodgate, The Ark and The Covenant ** are playable,
  with shooting, AI, vehicles, cutscenes, sound and checkpoints
- **Frame rate 30, 40 or 60**: 30 is the steadiest and coolest; 40 is smoother and still cool; **60 averages 58 fps on
  The Storm** on iPad, with no hitches in play
- **Multiplayer bots**: Custom Games against AI Spartans and Elites, up to 15 bots. Tested in Slayer and
  Capture the Flag, and on Sandtrap with 11 bots at a steady 40 fps
- **Campaign bots** (new in build 216, test): up to 3 AI teammates fight beside you in campaign missions
- **MetalFX upscaling** (on by default): Apple's MetalFX makes the picture sharp on the full screen, so a
  lower resolution like 1152 x 640 looks much better: sharp **and** smooth, about twice the fps of the old sharp
  setting (1728 x 960)
- **External display**: connect a monitor or TV over USB-C / HDMI and the game plays on it, with your
  iPad or iPhone as the controller
- **Play styles** (Best look, Balanced, Cool & battery, Custom) with a recommendation for your device
- Checkpoints made at another frame rate continue at the one you picked
- Touch controls (floating joystick, drag-to-look, editable layout) and Bluetooth controllers
- A native launcher with settings, disc and shader-pack checks, and a performance HUD
- **Mods**: **Unlock all missions**, **Unlock all skulls**, **Unlock all armor** and your own **Player name**, plus the
  multiplayer and campaign bots. Your save is never changed

> **Tip:** 1152 x 640 at Frame rate 30 or 40 gives the steadiest play. 1728 x 960 and higher look sharper; there the
> GPU sets the pace at about 30 fps.

**Known issues** (in build 216)
- **Hunters:** their shooting sound can glitch above 30 fps (better in 3.1, not gone), and a small glitch on their
  shooting effect.
- **Guilty Spark (the Oracle):** the sound of his eye beam glitches (also when he shoots the door), and the beam effect
  can be missing.
- **The Covenant** is the heaviest level so far: the GPU sets the pace there and busy moments drop to about 20-30 fps
  at 1152 x 640. Leave Motion blur off for the best frame rate.
- **iPhones** have less GPU headroom than the iPad: on big levels like Outskirts an iPhone 17 Pro holds 30 fps most of
  the time but dips to about 20 in heavy moments.
- **Bots** react a little faster than they should at 40 and 60 fps, and their respawn timing is off there; 30 fps is
  the most accurate.
- The **first load** of Sierra 117, Crow's Nest, Outskirts, The Storm and Last Resort can take up to about 90 seconds
  while their shaders are prepared. Other maps can have a few short hitches on the first visits.
- **LiveContainer** support is in 3.3 but has not been tested yet.
- **Campaign bots** are new and little tested.
- Older iPhones (A15 chip and earlier, like the iPhone 14) are playable at about 20 fps since 3.2, but some graphics
  glitch (characters, the first-person weapon). The ABI 6 ("bindless") shader pack does not run there; use the ABI 5 pack.

## Performance at a glance

iPad mini 8 (A20 Pro), from the game's own logs during normal play:

At 60 fps unless it says otherwise, oldest build first:

| Build | Mission | Resolution | Graphics | Avg fps | Worst 10% | GPU / frame | Heat |
|---|---|---|---|---|---|---|---|
| 127 | The Storm | 1152 x 640 | high | 52 | 31 | 15.0 ms | warm after 0:38 |
| 131 | The Storm | 1152 x 640 | high | 50 | 42 | 16.9 ms | warm after 0:55 |
| 141 (before 3.0) | The Storm | 1152 x 640 | high | 53 | 41 | 18.6 ms | warm after 1:20 |
| 146 (best session so far) | The Storm | 1152 x 640 | high | **59** | **55** | 15.1 ms | **stayed cool (9 min)** |
| 149 / 150 (3.0) | The Storm | 1152 x 640 | high | 58 | 53 | 15.3 ms | stayed cool (8 min) |
| **170 / 171 (3.2, MetalFX on)** | The Storm | 1152 x 640 → **2316 x 1303** | high | **58** | **56** | **14.5 ms** | warm after 1:00, never hotter |
| **192 (3.3, MetalFX on)**, at the **40 fps** setting | The Storm | 1152 x 640 → 2316 x 1303 | high | **40** | 37 | capped | **never warm (17 min)** |
| 149 (record: highest resolution) | The Ark | **1728 x 960** | high | 33 | 26 | 28.7 ms | **never warm (21 min)** |

**3.2 with MetalFX:** the best worst-10% so far (56 fps), **no hitches in 7.5 minutes of play**, and MetalFX upscaled
every single frame to the iPad's full screen (2316 x 1303) at almost no GPU cost.

The Ark at 1728 x 960 is the highest resolution measured: there the GPU sets the pace (about 30 fps), and the iPad
still stayed cool for all 21 minutes.

All measurements, build by build, with CPU, RAM, hitches and heat: **[PERFORMANCE.md](PERFORMANCE.md)**.

## Bots

The bots come from [Halo 3 Reloaded](https://github.com/madebyjordan/halo-3-reloaded) by Jordan (@madebyjordan), the
newest version (beta 14) in build 216.

- **Multiplayer bots:** AI Spartans and Elites join your Custom Games lobby as players. They spawn, fight, score and
  play the objective like people, up to 15 of them (16 players with you), with balanced teams. They stick to a plan,
  ask each other for help, spread over different routes to an objective and weigh fighting on against running for
  cover. Turn them on under **Mods › Multiplayer bots**, or change the number during play in the gear menu.
- **Campaign bots (test):** up to 3 AI teammates in campaign missions. They join in the Campaign lobby, match the
  mission's difficulty, follow you, take cover, pick up weapons and grenades, climb and jump around the level and rally
  when a fight starts. Turn them on under **Mods › Bots in Campaign** (start with 1). A mission with bots counts as
  co-op: checkpoints work, but leaving the mission doesn't save your place. Your Resume Solo Game save is left alone.

## What's new in build 216
- **Campaign bots** (test) and the **newest multiplayer bots** (Halo 3 Reloaded beta 14): see [Bots](#bots)
- **Unlock all skulls** and **Unlock all armor** now work; skulls are on by default
- **Player name**: your own name in the game instead of "Player 1" (Mods › Player name)
- A little less graphics work per frame with exactly the same picture, and shaders prepared about 10% faster
- **Fixed:** a physics crash in The Storm
- Release notes: [Releases](../../releases)

## What's new in 3.3 (build 192)
- **Multiplayer bots:** play Custom Games against AI Spartans and Elites that spawn, fight, score and play the objective.
  Up to 15 bots, 16 players with you, with balanced teams. Turn them on under **Mods › Multiplayer bots**, or change the
  number during play in the gear menu. Bots by [Halo 3 Reloaded](https://github.com/madebyjordan/halo-3-reloaded) (Jordan,
  @madebyjordan)
- **Much cooler:** 17 minutes at 40 fps with MetalFX on, unplugged, and the iPad never turned warm (in test
  build 190 it took about 3 minutes)
- **No more freezes while new shaders are prepared:** drawing no longer waits for them
- **Shader lists built in** for Sierra 117, Crow's Nest, Outskirts, The Storm, Last Resort and the main menu, so those
  maps prepare their shaders on the loading screen. You still need your own shader pack
- **Your own shader list is safe:** a small new list never replaces your bigger backup
- **Fixed:** "Your Xbox 360 Controller is disconnected" in the lobby, loading stuck at 0% and missing menu music, on
  devices that had not been restarted for weeks; two crashes in fights with vehicles and physics objects
- **LiveContainer** support (not tested yet)

## What's new in 3.2 (build 175)
- **MetalFX upscaling, on by default:** the last step that stretches the picture to the screen now uses Apple's
  MetalFX instead of a plain stretch. 1152 x 640 is enlarged to the full screen (2316 x 1303 on the iPad mini) and looks
  much sharper, at almost no cost. Switch: **Graphics › MetalFX upscaling**; it works at every resolution and frame rate
- **More fps, smoother play:** before, a sharp picture meant a high resolution like 1728 x 960, where the GPU holds
  about **30 fps**. With MetalFX the game draws 1152 x 640 (less than half the pixels) and MetalFX makes it sharp on
  the full screen: **58 fps** on The Storm, about **twice the frame rate** for a sharp picture. The slowest moments got
  smoother too: worst 10% **56 fps** (53 in 3.0), and **0 hitches** in play
- **Result** (The Storm, 1152 x 640, 60 fps, MetalFX on): **58 fps** average in play, worst 10% **56 fps**, GPU
  14.5 ms a frame, **0 hitches** in play. Details: [PERFORMANCE.md](PERFORMANCE.md)
- On devices without MetalFX the game uses the normal stretch by itself
- **External display:** connect a monitor or TV (USB-C, or an HDMI adapter). Connected before Play, the game fills
  the monitor at its own resolution (MetalFX enlarges to it); plugged in during play, the picture moves over at once.
  Your device keeps the touch controls and HUD (a controller works too); unplug and the game comes back to the device.
  With Stage Manager on, iPadOS may use the monitor as a second desktop: turn it off for a full-screen picture
- **iPhone 14 and older (A15 and below):** much smoother (about 20 fps in play, from about 15): textures are kept
  16-bit and default to the new **Low** quality, as these chips have to unpack every texture. New switches under
  **Graphics › A15 and older**. Newer iPhones and iPads keep the full-quality paths

## What's new in 3.1 (build 167)
- **Mods menu** (work in progress) with **Unlock all missions**: every mission and starting point in Campaign. Your
  save is not changed; turn it off to see your real progress again
- **New launcher look**: Halo 3 style, your own backgrounds (put pictures in **Files › Halo 3 › Backgrounds**), clear
  resolution names (like 1920 x 1067), short explanations, and layouts for iPhone
- **New resolutions** 1536 x 853 and 1920 x 1067, and an **Ultra** play style
- **Motion blur off by default** (faster; turn it on in Graphics if you like it)
- **Frame rate keeps your play style**: picking 60 fps no longer switches you to Custom
- **Fixed the Scarab** (it responds properly, enemies leaving it no longer glitch away) and the **Scorpion tank**
  (your own shell no longer damages or pushes your tank)
- **Fixed two crashes** in fights (a shot or blast whose owner was already gone)
- Better Hunter sound above 30 fps, less RAM after a mission

Older builds: **[CHANGELOG.md](CHANGELOG.md)**.

## Plan

1. **GPU, dynamic resolution** (Cool & battery): when a frame gets heavy, draw it slightly smaller for a moment so the
   frame rate holds; mainly for iPhones, which have the least headroom.
2. **GPU, particles and decals:** the drawing pass with smoke, fire and decals is the most expensive one (about
   3.6 ms on iPad, far more on iPhone); drawing particles at a lower resolution would cut that.
3. **CPU, shader constants:** packing the game's shader constants is the drawing thread's biggest job; making it
   cheaper lowers CPU heat and helps the busiest fights.
4. **Faster first visits:** built-in shader lists for more maps (Floodgate, The Ark, The Covenant).
5. **Glitches:** Guilty Spark's and the Hunters' shooting sounds and effects.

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
- Multiplayer and campaign bots: Halo 3 Reloaded by Jordan (@madebyjordan), https://github.com/madebyjordan/halo-3-reloaded
- MoltenVK and SPIRV-Tools (Khronos Group)
- iPad port and app: IGVartolu/IGGhost
- Everything is done with Claude. I have 0 programming knowledge.
