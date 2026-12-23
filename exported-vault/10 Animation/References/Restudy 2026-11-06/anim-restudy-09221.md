---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-17
sources: 1
---

# 09221 restudy: noob with twin purple glaives (DEFORMATOR)

Measured restudy (2026-11-06) of clip `09221`: corrections and numbers on top of [[anim-video-09221]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Sheets: old `sheets/09221_strip_4.60.jpg` (f276-299, every frame), new `restudy/img/w09221_a.jpg` (f290-384, recovery after the overhead spin), `w09221_b.jpg` (f516-610, big slash and the next coil).

## 1. Delta
- **Not the axe clip.** The creator's axe is in **0904** (see `0904.md`); this clip has two glaives with twisted dark shafts and glowing magenta blades.
- **Source:** Roblox Studio playback (baseplate grid and sky), not a Blender playblast.
- **Big slash:** contact is **f532-534**, when the blade stretches to about 3x its length across the frame. The old page put it at f538-540, which is the low follow-through.
- **Recoveries (missing from the old page):**
  - After the overhead spin, the body goes **lower than the strike** (a split crouch at root 45%, blades spread opposite ways), then settles into a wide low guard.
  - After the big slash, **the rise is the next anticipation**: the blades lift straight into the next coil.
- Not a duplicate of the other clips in this set.

## 2. Beat table (60 fps native; 30 fps = half)

**Overhead spin-slash and recovery**

| Phase | Frames @60 | Len @60 / @30 | Notes |
|---|---|---|---|
| Raise + hold at the top | f272-279 | 8 / 4 | both blades up and back; held 4 f |
| Sparkle (telegraph) | f280 | 1 | white lightning at the hands |
| Strike (360 sweep) | f281-289 | 9 / 5 | about 40 deg per frame |
| Contact | f286-287 | 2 / 1 | blade horizontal, longest |
| Overshoot | f288-289 | 2 / 1 | blade bent into a curve, pointing down |
| Moving hold | f290-302 | 13 / 7 | right blade forward-right horizontal; root 70% |
| **Recovery: lift (recoil)** | f304-316 | 13 / 7 | blade tips up +20; torso turns |
| **Recovery: drop (transition)** | f318-322 | 5 / 3 | blades sweep down |
| **Recovery: split crouch** | f322-334 | 13 / 7 | root 45%, torso nearly horizontal, legs flat out, blades spread opposite ways |
| **Recovery: gather** | f336-350 | 15 / 8 | blades swing back and retract |
| **Recovery: settle** | f352-384+ | 33+ / 17+ | wide low guard, hands low, blades pointing back, sparks at the hands |

**Big left slash, flowing into the next coil**

| Phase | Frames @60 | Len | Notes |
|---|---|---|---|
| Coil | f516-522 | 7 | both blades parallel, back-left, +20 |
| Whip | f524-530 | 7 | blades flip up and across; one stretches horizontal to the right at f530 |
| **Contact (stretch)** | f532-534 | 3 | blade about 3x its length, a long diagonal across the frame |
| Follow-through | f536-546 | 11 | very low lunge, rear leg far back and straight, blades spread back-left and front-right |
| **Recovery = re-coil** | f548-570 | 23 | body rises; one blade rotates up +45, then both rise near vertical (f564-570) |
| Next swing | f572-578 | 7 | blades swing back to point left, horizontal |
| Next strike | f580+ | | stretched sweeps down-right |

## 3. Key poses (confidence M; the character is small)

| Pose | Root | Torso P/Y/R | Lead arm | Other arm | Legs, weight | Blades | Line |
|---|---|---|---|---|---|---|---|
| Spin anticipation f278 | 95% | -15 / 0 / 0 | swing 170 (up) | swing 170 | 1.5 widths, even | both up-back, 45 | tall arch |
| Spin contact f286 | 70% | +30 / +180 (mid-turn) / +10 | swing 90, side 60 | tucked, swing 30 | 2 widths, knees about 60 | lead blade horizontal, about 1.3x length | flat disc |
| Big slash contact f533 | 60% | +35 / +60 / -15 | swing 120, straight | swing -40, back | lunge; rear leg straight back; 80% on the front | lead blade stretched about 3x along a 30 deg diagonal | one huge diagonal |
| Follow-through extreme f540 | 40% | +60 / +45 / 0 | swing 60, out front-right | side 90, back-left | split lunge, rear leg nearly flat | spread opposite ways, both horizontal | flat cross |
| Mid-recovery split f328 | 45% | +70 / -20 / 0 | side 90 | side 90 | legs flat, 3 widths | opposite, horizontal | low star |
| Recovery end f370 | 60% | +25 / 0 / 0 | swing -20, hands low | swing -20 | 2 widths, knees 70, even | pointing back, low, sparking | crouched frog |

## 4. Recovery quality
- **What moves first:** the lead blade (it lifts at f304) while the hips hold their height. The torso yaw follows about 4 f later.
- **Goes lower before it settles:** after the spin, the body sinks below the strike height into a split (root 45%) and only then rises to the guard (60%). The drop reads as the spin's momentum being absorbed.
- **Twin weapons never mirror:** in every recovery frame the blades point opposite ways or sit on different planes. One leads, the other lags by 2-4 f.
- **Guard:** a wide, low "frog" crouch with the blades held back and sparking. Ready to explode, not resting.
- **Flow:** the big slash's recovery doubles as the next coil (the blades rise vertical while the body rises), so the combo never resets to idle. This is good for combos, but weaker for a fighting game unless the guard is kept somewhere.

## 5. Keyframe recipe: overhead spin with recovery (60 fps, frame 0 = f272)
P = pitch (+ forward), Y = yaw (+ to its left); arm swing + = forward from hanging; blade = tip angle from horizontal.

| frame | part | rotation | slide | interp |
|---|---|---|---|---|
| 0 | both arms | swing 170; blades +45 back | | ease-out |
| 0 | torso / root | P -15; 95% | | ease-out |
| 4-7 | all | hold | | constant |
| 8 | sparkle | on, 1 f | | constant |
| 9 | torso | Y 0 -> start the spin | | linear |
| 14 | torso / root | Y +180; P +30; 70% | | linear |
| 14 | lead arm | swing 90, side 60; blade 0; blade scale 1.3 | | linear |
| 17 | torso | Y +360 | | linear |
| 17 | lead blade | bent curve, pointing down | | constant |
| 18-30 | all | moving hold, 3 deg drift | | ease |
| 44 | lead blade | +20 | | ease in-out |
| 44 | torso | Y +380 | | ease in-out |
| 50 | both arms | blades sweep down | | linear |
| 52 | root / torso | 45%; P +70 | legs slide out to 3 widths | ease-out |
| 52 | both arms | side 90, opposite | | ease-out |
| 64 | arms | swing -20; blades back | legs slide back to 2 widths | ease in-out |
| 80 | root / torso | 60%; P +25 | | ease-out |
| 80+ | sparks | idle sparks on | | |

## 6. VFX

| Layer | Shape | Colour | Size | Birth vs contact | Life | Motion | Glow |
|---|---|---|---|---|---|---|---|
| Blade core | blade mesh | #FF5CFF core, #B000FF edge | about 1.2 studs (normal) | always | permanent | stretches 1.3-3x and bends on the fastest frames | strong |
| Shaft | twisted dark ribbon | #1A1240 | about 1.5 studs | always | permanent | | none (the dark layer under the bright one) |
| Sparkle | white lightning star | #FFFFFF | head size | 6 f before contact (f280) | 1 f | | strong |
| Hand sparks | small purple shards | #D040FF | 0.2 studs | during holds | continuous | drift | yes |

No shake or impact frames.

## 7. Camera
Fixed slightly high 3/4 shot; zooms out at about f290 to show the full arc after the spin.

## 8. Copy value
- **Sink below the strike before settling** (split crouch at root 45%, then the guard at 60%) after any spinning or AoE attack.
- **Recovery as re-coil** for combo strings: rise and lift the weapons into the next wind-up in one 20 f move.
- Stretched or bent emissive blades as built-in smears.
- Rig colours: **no** (noob).

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-1112]]: shared topics: restudy, rear, recovery
- [[anim-restudy-0904]]: shared topics: restudy, noob, deformator
- [[anim-restudy-greatsword]]: shared topics: restudy, blade, recovery
- [[anim-restudy-0902]]: shared topics: restudy, deformator, noob
- [[anim-restudy-1004]]: shared topics: restudy, recovery, swing

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​