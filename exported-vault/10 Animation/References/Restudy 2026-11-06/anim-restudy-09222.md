---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-14
sources: 1
---

# 09222 restudy (dual-weapon kata: crystal sword + trident)

Measured restudy (2026-11-06) of clip `09222`: corrections and numbers on top of [[anim-video-09222]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Source `<project folder>/09222.mp4`, 1920x1080, **60 fps**, 2860 f (47.7 s), Blender viewport, a 960 f routine shown three times. Old page: `anim-video-09222`. New sheet: `restudy/img/09222_crop_f256.jpg` (f256-334 every 2 f, cropped to the rig). Old sheets reused: `sheets/09222_crop_3.77_f1.jpg` (every frame f226-273), `09222_crop_4.00_zoom.jpg`, `09222_crop_9.80_b.jpg`, `09222_keys.jpg`.

## 1. Delta
The old page stops the combo at "recovery f264-284, weapons swept out horizontally, low stance". Measured, the combo **never recovers to the idle**: after the spin it drops into a second low sweep (270-278), rises to an **upright transitional guard with the trident vertical** (280-296), and that guard is the wind-up for the next sweep (298 on). The recovery is a chain of guards, each 8-16 f. The old page's "contact f254-257" is right; its "follow-through f258-263 crouched spin, torso turned 180" is right. Rig: classic noob colours (yellow head and arms, grey torso, green legs), **not** direction-coded.

## 2. Beat table (combo f224-334, 60 fps; 30 fps = half)
| Step | Frames @60 | @30 | What happens |
|---|---|---|---|
| Idle / guard | 224-229 (6) | 3 | sword horizontal at the target, trident planted upright to the right |
| Anticipation | 230-243 (14) | 7 | sword swings down and back, body crouches and turns away; 243 sword snaps vertical behind the back |
| Strike 1 | 244-249 (6) | 3 | body tips nearly flat sideways in the air, sword vertical to horizontal (90 in 3 f) |
| Swap | 250-253 (4) | 2 | free hand rips the trident up beside the head |
| Contact | **254-257 (4)** | 2 | trident and sword straight out in opposite directions: one line 3 body lengths |
| Follow-through | 258-263 (6) | 3 | crouched spin, torso 180, weapons pulled in |
| Recovery: recoil | 264-269 (6) | 3 | stands half up, trident trailing on the floor behind, sword low |
| Recovery: second sweep | 270-278 (9) | 4-5 | drops to a low crouch and sweeps the trident low across the front |
| Recovery: transition | 280-287 (8) | 4 | trident rises along the body to vertical, root rises |
| Recovery: settle (guard) | 288-296 (9) | 4-5 | upright, trident vertical in front, sword tucked; small sway |
| Next anticipation | 298-302 (5) | 2-3 | crouch, trident swings down and out to horizontal back-left |
| Moving hold (low guard) | 304-318 (15) | 7-8 | lowest crouch, both weapons laid flat out to the sides; drift only |
| Next strike | 320 on | | rise and turn into the next attack |
Recovery 264-296 = **33 f** (recoil 6, second sweep 9, transition 8, settle 9).

## 3. Key poses as numbers
| Pose (frame) | Root | Torso P/Y/R | Arms | Legs | Head | Weapons | Line | Conf. |
|---|---|---|---|---|---|---|---|---|
| Wind-up (243) | 70 | +30 / +90 (away) / 0 | sword arm up-back 160 | wide, back leg -30, front +30 | below shoulders | sword vertical behind the back, trident upright far side | coiled S | med |
| Strike 1 (247) | 110 (air) | 0 / +45 / +80 (lying sideways) | sword arm out 90 | spread 60 apart, off the ground | in line with torso | sword horizontal back | flat horizontal body | med |
| Contact (255) | 100 | 0 / 0 / 0 (square) | both straight out, side raise 90, opposite | stride, weight centred | hidden behind the raised arm | trident horizontal one side, sword the other | one long straight line | high |
| Follow-through (260) | 65 | +35 / +180 / 0 | pulled in to chest | wide, root low | down | both in close | ball | med |
| Second sweep (276) | 55 | +40 / -30 / 0 | trident arm forward-low 45 | front +40, back -40, very wide | forward | trident low diagonal across front | low wedge | med |
| Transitional guard (292) | 95 | +5 / 0 / 0 | trident arm forward 60 holding vertical shaft | stride closes to 1 leg width | level | trident vertical in front, sword tucked behind | tall column | med |
| Low guard (310) | 55 | +20 / +20 / 0 | both side raise 80, low | wide, weight back | forward | both horizontal, out both sides | long flat T near the floor | med |

## 4. Recovery quality
- **What moves first:** the weapons. Both weapons lead each recovery step by 2-4 f (the trident starts rising at 280, the root at 283).
- **Counter-motion:** the root goes down (second sweep) right after the follow-through went down, then up; weapon heads travel opposite to the root (trident low while the root rises 280-287).
- **Weight:** caught in wide, low stances (root 55-65 percent), never on narrow feet.
- **End stance / guard:** two alternating guards: an upright column with the polearm vertical (a breather, 9 f) and a low flat T with both weapons horizontal (a threat, 15 f).
- **Flow:** every guard is the anticipation for the next strike; the idle returns only at the loop seam.
- **What makes it good:** the weapons change direction every 6-9 f while the body changes height every 8-15 f, so something is always arriving.

## 5. Keyframe recipe (contact to transitional guard, 60 fps, f0 = 254)
| frame | part | rotation (deg) | slide (studs) | interp |
|---|---|---|---|---|
| 0 | Both arms | side raise 90, opposite | | Constant (contact pop) |
| 0 | Torso | P 0, Y 0 | root y 0 | Constant |
| 3 | Weapons | hold (hit-stop) | | Constant |
| 4 | Torso | Y +180 | root y -0.9 | Cubic Out (spin) |
| 4 | Arms | pulled in, forward 100 | | Quad Out |
| 10 | Root | P +15 | y -0.4 | Quad Out |
| 10 | Trident | trailing on the floor behind | | Quad Out |
| 16 | Root | P +40, Y -30 | y -1.2 | Quad In (drop) |
| 24 | Trident arm | forward-low 45, sweeping across | | Linear (sweep) |
| 26 | Trident | starts rising | | Quad Out (leads the root) |
| 29 | Root | P +5 | y -0.15 | Cubic Out |
| 34 | Trident arm | forward 60, shaft vertical | | Cubic Out |
| 34 | Legs | stride closes to 1 width | slide 0.4 in | Quad Out |
| 42 | Root | sway R +2 | | Sine InOut |
| 44 | next anticipation | | | |

## 6. VFX
Old page confirmed: emissive blade swap on the glowing thrust (dark #3A1F6B to bright #B98CFF at f610, held 24 f, dims by f666) and 2-3 blade copies over 20-30 deg on the downward sweep (f636-664). No hit flashes, shake or ground effects.

## 7. Cutscene / camera
One fixed perspective viewport with small framing changes per loop. No cuts.

## 8. Copy value
- **Recover into a guard, not an idle:** a chain of two guards (upright column and low flat T) that are also wind-ups.
- **Weapons lead the root by 2-4 f** in every recovery step.
- Rig colour coding: **no** (noob colours); weapons are dark purple, easy to segment by colour.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-how-to-make]]: shared topics: restudy, med, quad
- [[anim-restudy-08182]]: shared topics: restudy, med, quad
- [[anim-restudy-0503-1]]: shared topics: restudy, med, guard
- [[anim-restudy-1004]]: shared topics: restudy, recovery, delta
- [[anim-restudy-kispykick]]: shared topics: restudy, guard, recovery
- [[anim-restudy-0727]]: shared topics: restudy, med, quad
- [[anim-restudy-1112]]: shared topics: restudy, guard, recovery

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​