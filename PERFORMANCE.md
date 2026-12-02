# Performance and heat measurements

All numbers come from the game's own logs during normal play. Back to the [main page](README.md).

## The Storm, build by build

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

## Heat by frame rate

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

## Record: highest resolution, longest cool session

Build 149 (same game code as 150) on the iPad mini 8 (A20 Pro): **The Ark at 1728 x 960**, Frame rate 60, high
graphics, Best look, **21 minutes** of play.

| Resolution | Avg fps | Worst 10% | GPU / frame | CPU (drawing thread avg / peak) | Effects avg / peak | Time in big fights | Hitches | RAM (start / peak) | Heat |
|---|---|---|---|---|---|---|---|---|---|
| **1728 x 960** | **33** | **26** | 28.7 ms | 21% / 37% | 71 / 236 | 18% | 15 | 1.6 / 3.1 GB | **never warm (21 min)** |

- **The longest session yet without the iPad turning warm**, at 2.25 times the pixels of 1152 x 640.
- Each 2-minute stretch averaged between 27 and 42 fps; the GPU is the limit here (28.7 ms a frame, a 30 fps frame
  has 33.3 ms), so at this resolution the game plays at about 30, whatever the Frame rate setting.
- Hitches: pauses of a quarter second or more, 15 in 21 minutes; the drawing thread is far from busy (21%).
