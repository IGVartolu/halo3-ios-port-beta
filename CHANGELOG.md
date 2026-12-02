# Changelog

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

Full notes per build: see [Releases](../../releases). Back to the [main page](README.md).
