---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-19
sources: 1
---

# b6ddbbb4 (restudy, VFX focus)

Measured restudy (2026-11-06) of clip `b6ddbbb4`: corrections and numbers on top of [[anim-video-b6ddbbb4]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Clip: `b6ddbbb4ca9d6d532541dd68a938f5bf.mp4`, 572x506, **21.45 fps** (uneven capture), 70 f, 3.26 s. Fire sword combo by "sworddudejr". Old page: `anim-video-b6ddbbb4.md`.
New sheets in `restudy/img/`: `b6_13.jpg` (every frame f13-52) and `b6_zoom.png` (f34, 37, 42, 46 at 1.4x).
Conversion: 1 native frame is about 2.8 f at 60 and 1.4 f at 30.

## 1. Delta
- The old beat table is right. Corrections and additions:
  - **The spiral is born at about 1.5-2x body width (f33), not 3x.** It is 3x at f34 and peaks at about 5x at f36-38.
  - **The spiral has a dark layer the old page missed:**
    - a **charcoal smoke disc** under and around it, plus a grey smoke halo above;
    - **dark red-black outline lines** along every band edge, so each band is drawn like cel art with its own ink line.
  - **The death has three stages:**
    1. the bands **darken to red with black cracks** (f41-43);
    2. they **break into short lava dashes** lying on the ground (f44-48);
    3. they become embers and scattered dashes (f49-52+).
  - **The ground fire pillars start at f26** (one) and add a second at f40. They are camera-facing flame flipbooks, about 1 body tall, and stay to the end of the clip.
  - **The grey dust ring (f22-30) is a swirl of smoke.** It is rolled on the ground plane in the swing direction, not a clean ring.
  - **The camera creeps in** during the spiral (f33-41: the horizon rises and the character grows about 15%).
- The rig is white with cyan patches. It is **not direction-coded**.
- No duplicates in my set.

## 2. Beat table (native frames, with 60 fps equivalents)
| Beat | Native f | @60 | Notes |
|---|---|---|---|
| Idle (dead hold) | 0-12 | 0-34 | Guard, sword diagonal forward |
| Anticipation pop | 13 | 36 | Sword drops to the side |
| Hop and raise (drift) | 14-15 | 39-42 | Feet off the ground; sword overhead with a flame ribbon twice the blade length |
| Wind-up extreme | 16-17 | 45-48 | Sword behind the head; torso twisted 45 deg away |
| Strike 1 | 18-19 | 50-53 | Level sweep out to the left; fire ribbon |
| Follow-through 1 | 20-21 | 56-59 | Wraps across the body to the right |
| **Contact 1 (low sweep)** | **22** | **62** | Sword flat at knee height; smoke swirl ring born |
| Strike 2 (rising spin) | 24-31 | 67-87 | Low-left to high-right, a full turn; first ground fire at f26 |
| Wind-up 2 | 31-32 | 87-90 | Sword over the right shoulder |
| **Contact 2 (spiral)** | **33** | **92** | Flat spiral born at 1.5-2x body width |
| VFX peak | 36-38 | 101-106 | 5x body width, brightest |
| Recovery: recoil | 39-41 | 109-115 | Arms come down; spiral darkening |
| Recovery: transition | 42-46 | 118-129 | Body rises to guard; spiral breaks into dashes |
| Recovery: settle | 47-50 | 132-140 | Exact idle guard; the sword turns blue at f50 |
| End | 50-69 | 140-193 | Ground fires and embers linger |

## 3. Key poses (confidence medium; the character is about 15% of the frame)
| Pose | Root | Torso p / y / r | Sword arm | Other arm | Legs | Sword | Line |
|---|---|---|---|---|---|---|---|
| Wind-up f16 | 110% (airborne) | -10 / -45 / 0 | up 170, bent behind the head | up 150, on the grip | together, off the ground | behind the head, pointing down-back | tall backward C |
| Contact 1 f22 | 75% | +20 / +60 / 0 | forward 80, across | forward 70 | wide crouch, weight front | flat at knee height, pointing left | low horizontal |
| Contact 2 f33 | 90% | 0 / +200 (after the spin) / 0 | up-right 135 | down 20 | narrow, pivot foot | high right, diagonal | rising diagonal |
| Mid-recovery f43 | 85% | +10 / 0 / 0 | down 30, forward | down 10 | shoulder-width | low forward | slack |
| Recovery end f50 | 92% | +5 / 0 / 0 | forward 40, bent | forward 30 | guard stance, L foot forward | diagonal forward-up (guard) | compact |

## 4. Recovery quality
- **The arms drop first** (f39-41), then the root rises (f42-46). The sword re-centres last and snaps into guard (f47).
- **The body is back to idle about 4 native frames (11 f at 60) before the VFX finishes.** The effect carries the tail while the body is already ready.
- There are no counter-motions; it is a simple and clean reset. The **weapon colour swap at the settle** (orange fire to blue) marks "state reset" as its own small beat.
- It goes straight to idle, a dead hold, not a moving hold.

## 5. Keyframe recipe (60 fps, f0 = anticipation pop)
| f | Part | Rotation (deg) | Slide | Interp |
|---|---|---|---|---|
| 0 | Sword arm | down 20 at the side | | constant |
| 3-6 | Root | | up 1 (hop) | ease out |
| 3-6 | Both arms | up 170 | | ease out |
| 9-12 | Torso | yaw -45 | | ease in |
| 14-17 | Torso / arms | yaw +60; arms sweep 180 on the horizontal plane | root down 1 | linear |
| 20-23 | Arms | across to the right | | ease out |
| **26** | Root | height 75%, sword flat at the knee | | constant (contact 1) |
| 31-51 | Root | yaw +360, the sword rising from low to high | up 0.3 | ease in-out |
| 51-54 | Sword arm | over the right shoulder | | ease in |
| **56** | | spiral contact | | constant |
| 56-73 | All | moving hold | | linear |
| 73-79 | Arms | down 30 | | ease out |
| 82-93 | Root | height to 92% | | ease in-out |
| 96 | Sword arm | guard pose | | constant (settle pop) |

## 6. VFX layers (C1 = native f22, C2 = native f33; lives in 60 fps frames)
| Layer | Shape | Colour | Size vs body width | Birth | Life @60 | Motion | Glow |
|---|---|---|---|---|---|---|---|
| Blade flame ribbon | fire ribbon on the blade, in the swing plane | #FF7A1A, core #FFD040 | 1-2 blade lengths | C1 minus 8 native f | about 45 | follows the blade | yes |
| Smoke swirl ring | grey smoke rolled flat on the ground | #8A8E96 | 2.5 | C1 | 22 | rotates in the swing direction | none (a dark layer) |
| Ground fire pillars | camera-facing flame flipbook | #FF5A1A, tips #FFB040 | 0.5 wide, 1 body tall | C1+4 native f (2nd at C2+7) | 80+ | flicker | yes |
| Spiral bands | 4-6 concentric swirling flat bands | core #FFF0A0, body #FFA020, edge #E04A10 | 1.5 at birth, 5 at peak | C2 | peak at +8 to +14 | rotate and grow | strong |
| Band ink lines | thin dark lines along the band edges | #4A0A06 | thin | C2 | with the bands | | none |
| Charcoal smoke disc | dark smoke under and around the spiral | #3A3D45 | 5-6 | C2+1 native f | 40 | spreads and rises slightly | none (a dark layer) |
| Darkening | bands turn red with black cracks | #B02010 / #200806 | | C2+8 native f | 8 | | glow fades |
| Lava dashes | short broken streaks on the ground | #FF6A10 with dark gaps | 0.2-0.5 each | C2+11 native f | 15 | slow drift outward | yes |
| Embers | specks | #FF8A30 | tiny | C2+3 native f | 40+ | float up | yes |

- **Colour scheme:** one fire family (pale yellow, through orange, to red), plus **dark ink lines and charcoal smoke** as the dark layer, on a cool grey-blue floor (complementary contrast).
- No shake, flash or hit-stop.

## 7. Camera
A fixed high three-quarter view at about 25 deg down, with a small creep-in during the spiral. No cuts.

## 8. Copy value
- **The flat fire spiral is the best bird's-eye effect in my set:**
  - concentric bands on the ground plane with ink outlines and a charcoal smoke disc under them;
  - born at 1.5-2x and grown to 5x over about 12 f at 60;
  - it dies by darkening, then cracking, then breaking into lava dashes and embers.
- **Lingering ground fires** mark the attack after the body resets.
- **The weapon recolour at the settle** marks the end of a powered state.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-greatsword]]: shared topics: restudy, native, delta

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​