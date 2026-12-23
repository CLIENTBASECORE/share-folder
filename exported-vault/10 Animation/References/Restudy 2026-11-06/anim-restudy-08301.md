---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-08
sources: 1
---

# 08301: BowRig ice ultimate, landing recovery (restudy 2026-11-06)

Measured restudy (2026-11-06) of clip `08301`: corrections and numbers on top of [[anim-video-08301]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Source: `<project folder>/08301.mp4`, 2032x1080, 60 fps, 455 f. Old page: `anim-video-08301`. Scratch: `restudy/img/p08301_a.jpg` (f0-23 every frame, f36-62 every 2nd), `p08301_b.jpg` (f172-201 every frame), `t08301_296.jpg` (f296-422 every 2nd), `p08301_land.jpg` (landing poses).

## 1. Delta

- **This is Roblox Studio, not Blender.** It shows a "BowRig" Humanoid nametag over the head and the Roblox tiled baseplate. The camera is fixed.
- **Move A is a crouch shot, not only a launch.** The idle snaps to a crouch in 1 f (f9, feet flash). The body then turns and draws, and an arrow line flies out to screen-right at f13-17. The archer recovers upright with glowing feet by f20-23.
- **The burst at f178 is a white cylinder** that covers the body for 2 f. It then squashes into a wide disc over f180-181 (the effect squashes, not the body). The body pops up out of it at f182-188.
- **The final landing recovery** was not measured before: impact (f332-337), then the lowest crouch (f338-342), a rebound (f343-350), a settle (f351-366) and a still hold (f367-415). The end pose is a **three-point crouch with the near hand on the floor**, not "torso folded over the knees".
- The cut to black is at f416 (motion 37.6, then 0.0 to the end).

## 2. Beat table (60 fps)

| Beat | Frames | Len | Notes |
|---|---|---|---|
| Idle | 0-8 | 9 | Still |
| Snap to crouch (A) | 9 | 1 | Motion 12.4. White flash at the soles |
| Crouch hold | 10-11 | 2 | |
| Turn and shot | 12-17 | 6 | Arrow line out to the right f13-17 |
| Shot recovery: rise | 18-23 | 6 | Ring left on the floor (f18-19). Stands tall with glowing feet, bow overhead |
| Leap and air spin (B) | 24-39 | 16 | Steady 5-9/f |
| Drop into wide crouch | 40-50 | 11 | Lands low and wide, bow forward |
| Ice surf (C) | 51-174 | 124 | Sustained |
| Burst (D) contact | 178 | - | White pillar f178-179 |
| Burst recovery: pop up | 182-188 | 7 | Body rises out of the disc, which turns into rings |
| Air spin and orb (E) | 188-300 | ~112 | White smear arcs f190-201 |
| Dive plank moving hold (F) | 309-331 | 23 | |
| **Contact** | 332 | - | Full-screen white (motion 203) |
| **Landing recovery part 1: impact cover** | 332-337 | 6 | White, then spike crown (f334-337). Body hidden |
| **Part 1b: recoil, lowest crouch** | 338-342 | 5 | Torso near flat, root lowest |
| **Part 2: transition (rebound)** | 343-350 | 8 | Near arm plants, torso rises to about 50°. Motion 4.6-9.4 |
| **Part 3: settle** | 351-366 | 16 | 3.0 → 1.1/f, ease-out |
| **Still hold** | 367-415 | 49 | 0.1-0.5/f (smoke drift only) |
| Cut to black | 416 | 1 | |

Landing recovery: about 35 f of motion (5 + 8 + 16 after the 6 f cover), then a 49 f hold.

## 3. Key poses (estimates; body seen from front-left, high three-quarter)

**Dive plank, anticipation extreme (f320), medium:** root about 1 body height above the floor. Body a straight plank about 30° off vertical. Legs together. Bow arm straight overhead (swing +170), other arm along the body. Head in line. Line: one straight diagonal.

**Contact (f332):** hidden by the white frame. The first readable frame is f338.

**Recoil, lowest (f338-341), medium:** root about 25%. Torso pitch about +85 (nearly flat), yaw about -30 (turned to screen-left). Near arm swinging down to vertical (+80 relative to the torso). Legs folded under, knees wide. Head forward and low.

**Mid-recovery (f345), medium:** root 35%. Torso pitch +60. Near arm straight and vertical with the hand on the floor. Far arm hanging forward with a bow stub in the hand. Near thigh up (swing +80).

**Recovery end (f366-400), medium-high:** root about 40%. Torso pitch +45, yaw -30, roll 10 toward the planted arm. Near arm vertical, hand on the floor about 0.5 stud ahead of the near foot. Far arm hanging (swing +40), bow low. Near leg: thigh and shin stacked near vertical (deep squat on that foot). Far leg back with its knee near the floor. Head tilted down 15° and turned 20° toward the target side. Weight on the near foot plus the planted hand. Line: low diagonal from the far knee to the head. Silhouette: a compact three-point crouch.

## 4. Recovery quality

- **What moves first:** the near arm. It swings down and plants by f341, 2-4 f before the torso starts rising (f343). The head lifts with the torso, with no lead.
- **Weight catch:** the body arrives lower than its final pose (f338 about 25%) and rebounds up to about 40%. That is a squash on landing, then a partial rebound. It is the same "lowest point right after impact" as 1004 and 032510.
- **Counter-motions:** the far leg slides back as the torso rises. The far arm and bow swing forward and down, about 3 f behind the torso.
- **Settle:** a 16 f ease-out (3.0 → 1.1), then smoke-only motion for 49 f. The body is effectively frozen while the dust drifts, so the effects carry the motion in the hold.
- **End stance:** a three-point crouch facing the impact point, bow low. It reads as "finished, still powerful".
- **Next move:** none. A hard cut to black after 49 f.
- **Why it looks good:** the white flash and spike crown hide the impact frames. The first readable frame is already the deepest squash. The rebound and settle play out in clear view while the VFX die around the body.

## 5. Keyframe recipe (landing; frame 0 = contact f332; 60 fps)

| Frame | Part | Rotation (deg) | Slide (studs) | Interp |
|---|---|---|---|---|
| -12 | Root | plank 30° off vertical | Y +4.5 | linear (drift down 0.5) |
| -1 | Root | plank | Y +3.5 | constant |
| 0 | Root | pitch +85, yaw -30 | Y -2.6 (lowest) | constant (snap under the flash) |
| 0 | Legs | swing +110 both, raise 25 | - | constant |
| 0 | Arms | near +40, far +60 | - | constant |
| 6 | (no change while the flash and spikes cover) | | | constant |
| 9 | Near arm | swing +80 rel. torso (plants) | - | ease-out |
| 11 | Root | pitch +80 | Y -2.5 | ease-in |
| 13 | Root | pitch +60 | Y -2.2 | linear |
| 15 | Far leg | swing -30 (slides back) | - | linear |
| 18 | Root | pitch +50, roll 10 | Y -1.9 | ease-out (rebound top) |
| 21 | Far arm | swing +40 | - | ease-out |
| 26 | Root | pitch +46 | Y -1.95 | ease-out |
| 34 | Root | pitch +45, yaw -30 | Y -1.95 | ease-out |
| 34 | Head | tilt -15, turn +20 | - | ease-out |
| 35-83 | All | hold (under 1° drift) | - | constant/linear |

## 6. VFX (landing; the others are as on the old page)

| Layer | Shape | Colour | Size vs body | Birth vs contact | Life | Motion | Glow |
|---|---|---|---|---|---|---|---|
| Flash | Full-screen white with radial rays | #FFFFFF | Whole screen | 0 | 2 f | Rays stream out from the impact | Max |
| Spike crown | About 14 tall cones on a ring | #F4F4F4 → grey | 1.5 heights tall, ring 2.5 widths | +2 | 4 f | Splay outward and fall | High, then none |
| Ground ring | Flat ring | White → grey | 3 widths | +2 | about 10 f | Expands | Medium |
| Dust | Soft smoke puffs | #9A9A9A | 4 widths | +6 | about 60 f | Drifts out and up | None |
| Burst cylinder (f178) | Vertical white cylinder covering the body, then a wide disc | #FFFFFF | 1.2 widths, then 3 widths | 0 | 2 f + 2 f | Squashes flat | High |

No camera shake. The flash replaces it.

## 7. Camera

Fixed high three-quarter camera with no moves or cuts until the cut to black at f416.

## 8. Copy value

- **Hide the impact under 2-6 f of white or spikes and reveal the deepest squash first.** Then rebound 8 f, settle 16 f, and hold while the dust carries the motion.
- **Plant the near hand 2-4 f before the torso rises.** It gives the landing a believable push-off.
- **Rig:** plain white R6 (no direction colours), so it cannot be colour-tracked.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-1004]]: shared topics: restudy, crouch, recovery
- [[anim-restudy-032510]]: shared topics: restudy, crouch, recovery
- [[pass4-a3-rest]]: shared topics: rebound, bowrig, restudy

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​