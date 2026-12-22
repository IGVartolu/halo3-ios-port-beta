# Changelog

**Build 216: version 3.3** (latest, `Halo3-3.3.0-216.ipa` on the [Releases](../../releases) page)
- New: **campaign bots** (test): up to 3 AI teammates in campaign missions (Mods › Bots in Campaign). Bots by Halo 3
  Reloaded (Jordan, @madebyjordan)
- Updated: **multiplayer bots** to Halo 3 Reloaded beta 14: they stick to a plan, help each other, spread over
  routes; guards and escorts no longer run back and forth to pickups and get stuck less in Assault
- Fixed: **Unlock all skulls** and **Unlock all armor** now work (they did nothing before); skulls on by default
- New: **Player name** (Mods): your own name in the game instead of "Player 1"; the save stays the same
- Improved: a little less graphics work per frame (wasted lightmap reads skipped, full-screen passes no longer load
  the old picture), same picture; shaders prepared about 10% faster on the loading screen
- Changed: Testing tools switched off once for everyone (they make the iPad warmer)
- Fixed: a physics crash in The Storm
- Everything from builds 193-215 (test builds, not released on their own)

**Build 192: version 3.3** (`Halo3-3.3.0-192.ipa`)
- Improved: **much cooler**: testing tools no longer run during play; The Storm at 40 fps with MetalFX, unplugged:
  never warm in 17 minutes
- New: **Testing tools** switch (Performance, off by default)
- Everything from builds 176-191 below

**Builds 176-191** (not released on their own)
- New: **multiplayer bots** in Custom Games, up to 15 (Mods › Multiplayer bots, and the gear menu during play). Bots by
  Halo 3 Reloaded (Jordan, @madebyjordan)
- New: **shader lists built in** for Sierra 117, Crow's Nest, Outskirts, The Storm, Last Resort and the main menu
- New: LiveContainer support (not tested yet)
- Fixed: **freezes** of 0.3 s and more while new shaders were prepared
- Fixed: frame drops in bot matches (24-34 fps to a steady 40), caused by the sound engine
- Fixed: a new small shader list could replace a bigger backup; they are joined now
- Fixed: "Your Xbox 360 Controller is disconnected", loading stuck at 0% and missing menu music on devices that had not
  been restarted for weeks
- Fixed: two crashes in fights with vehicles and physics objects

**Build 175: version 3.2** (`Halo3-3.2.0-175.ipa`)
- New: **external display**: a monitor or TV over USB-C / HDMI shows the game; the device stays the controller
- Improved: **iPhone 14 and older (A15 and below)**: about 20 fps in play from about 15, 16-bit textures, new Low
  texture quality as their default, switches under Graphics › A15 and older (newer devices unchanged)
- Everything from build 171 below

**Build 171: version 3.2** (not released on its own)
- MetalFX: a sharp picture at about twice the fps of the old sharp setting (1152 x 640 + MetalFX 58 fps vs 1728 x 960
  about 30), and smoother: worst 10% 56 fps (53 in 3.0)
- New: **MetalFX upscaling**, on by default: Apple's MetalFX enlarges the picture to the full screen (1152 x 640 to
  2316 x 1303 on the iPad mini), much sharper than the plain stretch. Switch in Graphics; every resolution and frame rate
- Result: The Storm at 60 fps, 1152 x 640: 58 fps average in play, worst 10% 56 fps, 0 hitches in play

**Build 167: version 3.1** (`Halo3-3.1.0-167.ipa`)
- New: **Mods** (work in progress) with **Unlock all missions**; the save is not changed
- New: Halo 3 style launcher, your own backgrounds (Files › Halo 3 › Backgrounds), iPhone layouts, clearer texts
- New: resolutions 1536 x 853 and 1920 x 1067, Ultra play style
- Changed: Motion blur off by default and no longer part of a play style; frame rate no longer makes the style Custom
- Fixed: two crashes in fights (a shot or blast whose owner was already removed)
- Improved: Hunter sound above 30 fps, RAM given back at mission changes, GPU memory heaps off by default
- Fixed: the **Scarab** responds properly and enemies leaving it no longer glitch away downwards
- Fixed: the **Scorpion tank**'s own shell no longer damages or pushes it

**Build 150: version 3.0** (`Halo3-3.0.0-150.ipa`)
- **Effects side by side on the GPU**: 6.3 -> 1.0 ms per frame; The Storm at 60 from 53 to 58 fps average, worst 10%
  from 41 to 53 fps, and the iPad stays cool at 60
- **Checkpoints from another frame rate**: no more endless reloading of a level (Outskirts at 60 fps on iPhone), the
  checkpoint continues at the frame rate you picked, and dying brings you back to your last checkpoint
- **Loading screens**: the game rests between checks instead of spinning (CPU 55% -> 7%), in every play style
- **App icon on iPhone** (it was missing; iPads already had it)
- Play-style options follow the last style you picked, also after you change a setting (like 60 fps)
- Less CPU in play

**Build 141** (`Halo3-2.0.0-141.ipa`)
- Less CPU work in fights
- Less RAM: missions prepare only the shaders they really use

**Build 140**
- "GPU memory heaps: off" now really works; the busiest CPU thread at 60 fps dropped from up to 99% to 82%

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
- Improved: much less RAM, less heat, less stutter on repeat visits

**Build 112**
- iPhone support: installs on iPhone and iPad; touch buttons scaled for iPhone screens

**Build 111**
- New: Preparing shaders screen, much faster shader preparation, 1728 x 960 resolution, shader backup
- Improved: Sierra 117 and Crow's Nest at a steady 30 fps (1152 x 640); fights from 12-15 fps to ~25-30 fps

Full notes per build: see [Releases](../../releases). Back to the [main page](README.md).
