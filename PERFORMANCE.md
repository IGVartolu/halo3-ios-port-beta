# Performance and heat

From the game's own logs during normal play on the **iPad mini 8 (A20 Pro, 12 GB)**. Back to the
[main page](README.md).

## The Storm, build by build

1152 x 640 in every session. Cutscenes (30 fps by design) are left out.

| Build | FPS setting | Graphics | Avg fps | Worst 10% | GPU / frame | CPU (avg / peak) | Hitches | RAM (start / peak) | Heat |
|---|---|---|---|---|---|---|---|---|---|
| 127 | 60 | high | 52 | 31 | 15.0 ms | 61% / 94% | 3 | 1.9 / 2.5 GB | warm after 0:38 |
| 129 | 30 | high | 29 | 29 | capped | 33% / 75% | 18 in 15 min | 2.3 / 3.6 GB | warm after 4:11 |
| 130 | 60 | high | 49 | 42 | 17.0 ms | 61% / 99% | 12 | 2.5 / 3.0 GB | stayed cool |
| 131 | 60 | high | 50 | 42 | 16.9 ms | 73% / 99% | 6 | 2.7 / 3.6 GB | warm after 0:55 |
| 131 | 60 | low | 54 | 45 | 15.2 ms | 66% / 96% | 3 | 2.7 / 3.6 GB | warm after 0:39 |
| 140 | 60 | high | 52 | 45 | 18.8 ms | 40% / 82% | 1 | 2.9 / 3.6 GB | warm after 3:45 |
| 141 | 60 | high | 53 | 41 | 18.6 ms | 29% / 76% | 0 | 2.2 / 2.9 GB | warm after 0:45 |
| 141 | 30 | high | 29 | 29 | capped | 12% / 23% | 0 | 2.2 / 2.9 GB | warm after 1:45 |
| 142 | 60 | high | 53 | 42 | 16.9 ms | 38% / 88% | 1 | 1.7 / 2.6 GB | stayed cool (7:25) |
| 143 | 60 | high | 58 | 51 | 15.3 ms | 38% / 90% | 0 | 1.8 / 2.8 GB | stayed cool (9:45) |
| 144 | 60 | high | 58 | 52 | 15.5 ms | 34% / 85% | 1 | 2.0 / 2.8 GB | stayed cool (8:50) |
| 144 | 60 | high | 58 | 50 | 15.4 ms | 32% / 82% | 0 | 2.2 / 2.8 GB | warm after 1:45 (iPad started warm) |
| 146 | 60 | high | **59** | **55** | 15.1 ms | 32% / 71% | 0 | 2.2 / 2.9 GB | stayed cool (9:05) |
| 149 / 150 | 60 | high | 58 | 53 | 15.3 ms | 29% / 80% | 0 | 2.2 / 2.8 GB | stayed cool (7:45) |
| **170 / 171 (MetalFX on)** | **60** | **high** | **58** | **56** | **14.5 ms** | **45% / 85%** | **0** | **2.5 / 3.4 GB** | **warm after 1:00** |
| **192 (3.3, MetalFX on)** | **40** | **high** | **40** | **37** | capped | - | **0** | **2.4 / 3.3 GB** | **never warm (17 min)** |

- **Worst 10%:** the slowest tenth of the seconds in the mission.
- **CPU:** the busiest thread, the one that records the GPU's work. Not measured in 192: the testing tools are off.
- **Hitches:** frames of 0.25 s or longer during play.
- **GPU at 30 and 40 fps** is "capped": the iPad lowers its clock to fill each frame, so the number isn't comparable.
- **Heat:** time until iPadOS reports "warm" (its first heat step). No session ever went past warm.
- **Graphics:** high = draw distance 1x, model detail high, grass on, textures high; low = short, low, off, medium.

## Record: highest resolution

The Ark at **1728 x 960**, 60 fps setting, high graphics, build 149, **21 minutes**:

| Avg fps | Worst 10% | GPU / frame | CPU (avg / peak) | Hitches | RAM (start / peak) | Heat |
|---|---|---|---|---|---|---|
| 33 | 26 | 28.7 ms | 21% / 37% | 15 | 1.6 / 3.1 GB | **never warm** |

At this resolution the GPU sets the pace (about 30 fps, whatever the FPS setting), and the iPad still stayed cool.

## Heat and freezes (version 3.3)

The Storm, 1152 x 640, 40 fps setting, high graphics, MetalFX on. One session each:

| Build | Fps in play | Freezes in the mission | Heat |
|---|---|---|---|
| 190 | drops in busy moments | several | warm after 3:10 |
| 191 | steady 40 | 0 | warm after 3:00 |
| **192 (3.3)** | **steady 40** | **0** | **never warm (17 min, unplugged)** |

- **191** stopped the drawing from waiting while a new shader is prepared: that was behind 8 of the 9 freezes in build 190.
- **192** turned off the testing tools that ran during play. It is not known if the iPad was charging in the 190 and 191
  sessions, which also warms it.
- In 192 the whole app used about two thirds of one processor core, and that stayed flat for the whole session.

## MetalFX upscaling (version 3.2)

The Storm, 1152 x 640, 60 fps setting, high graphics, HUD on, build 170, 7.5 minutes of play:

| What | Result |
|---|---|
| Pictures upscaled by MetalFX | **every frame** (1152 x 640 to 2316 x 1303), never a fallback |
| Average fps in play | **58.4** (58.6 over 5-second windows; half of them a flat 60) |
| Worst 10% | **56 fps** (best so far) |
| Hitches in play | **0** (only the mission load and the switch to Floodgate) |
| GPU per frame | **14.5 ms** of the 16.7 ms 60 fps allows |
| Heat | warm after about a minute, never past warm |

MetalFX costs almost nothing: the GPU stays under the 60 fps budget with it on, so the sharper picture is free.

**Why this means more fps:** a sharp picture used to need a high resolution. At 1728 x 960 the GPU sets the pace at
about 30 fps (The Ark: 33 average, worst 10% 26). With MetalFX, 1152 x 640 (less than half the pixels) looks sharp on
the full screen and plays at 58 fps (worst 10% 56): about **twice the frame rate** for a sharp picture, and smoother in
the slowest moments than 3.0 (worst 10% 53 -> 56).

| Sharp picture | Resolution the game draws | Average fps | Worst 10% |
|---|---|---|---|
| 3.0: high resolution | 1728 x 960 | ~30-33 | 26 |
| **3.2: MetalFX** | 1152 x 640 → 2316 x 1303 | **58** | **56** |
At a 40 fps setting the same scene held a flat 40 fps (worst 10% 38.6) with MetalFX on.

## What changed

- **Build 192 (version 3.3):** never warm in 17 minutes at 40 fps, no freezes in play; frame drops in bot matches fixed
  (24-34 fps to a steady 40, build 190).
- **Build 175 (version 3.2):** external display support; iPhone 14 and older (A15) about 20 fps in play from about
  15, with 16-bit textures and Low texture quality (tester's estimate, iPhone 14).
- **Build 171 (version 3.2):** MetalFX upscaling on by default: a sharp full-screen picture from 1152 x 640 with the
  frame rate of 1152 x 640.
- **Builds 142-150 (version 3.0):** effects on the GPU now run side by side (6.3 -> 1.0 ms a frame). The Storm at 60
  went from 53 to 58 fps average and from 41 to 53 in the worst 10%, and the iPad now stays cool at 60 in most
  sessions (before: warm after about a minute).
- **Builds 127-141:** hitches went from 12 to 0, the busiest CPU thread from up to 99% to about 76%, and RAM back to
  2.2 GB at the start.
- **Frame rate and heat:** 30 and 40 fps stay cool longest (40 fps on Floodgate + The Ark: never warm in 17 min).
