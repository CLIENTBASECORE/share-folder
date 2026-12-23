---
type: analysis
status: current
tags: [critic, silhouette, readability, match-camera, mobile, units, how-to]
created: 2026-11-06
updated: 2026-12-07
sources: 4
---

# Silhouette and top-down readability check

**Summary.** `silhouette_check.py` renders a unit, character or structure as a pure black silhouette from the match camera, the front and the side. It scales each silhouette to its real pixel size on a phone and measures it: fill ratio, convex-hull solidity, aspect ratio, number of protrusions, and overlap (IoU) with the three nearest stored units. It answers "can a player tell this unit apart in a match?" before any bake time is spent. Creator-approved feature, 2026-11-06. It is part of step 2 of [[creator-critic-howto]] for every character, unit and structure preview.

## Run it

```
# from a .blend (Blender runs through the CPU-capped runner, blender_capped.ps1)
python jester_baked.blend --name jester
       [--objects torso,head,hat] [--height-studs 5.5] [--facing -Y] [--library --status approved]
# from a render you already have (RGBA PNG, alpha = shape); give the image scale for a match-angle image
python silhouette_check.py png my_unit_match.png --name my_unit --view match --studs-per-px 0.0115
python <name>   # re-run on a folder
python silhouette_check.py library                                           # stored units
```

- `--height-studs` is the in-game height of the whole model's bounding box, weapons included: 5.5 for a normal unit, 8.25 (1.5 times) for giants (game facts register).
- With no `--objects`, every visible mesh in the file is used. Hide helper meshes (floors, reference planes) in the file, or name the objects.
- `--library` stores the result as an existing unit. Add each newly approved unit, so later units are compared against it.
- Output goes to `<name>`: `match.png`, `front.png`, `side.png`, `top.png` (full size), `phone_<view>_<portrait|landscape>.png` (true phone pixel size), `sheet.png` (everything at a glance, phone size enlarged 8 times) and `report.json`.

## The match camera numbers it uses

| Value | Number | Source |
|---|---|---|
| Pitch | 72° below horizontal | `BRMatchCamera`, copied into `match_check.client.luau` (2026-11-06) |
| Field of view | 20° vertical | same |
| Framing | 184 studs across, 72 along; HUD 26% bottom, 10% top | same |
| Camera distance | about 1044 studs in portrait (the width limits it), 303 in landscape | worked out from the framing |
| Pixels per stud at 100% zoom | **2.21** in portrait 375 × 812, **3.50** in landscape 812 × 375 | same formula as [[match-moment-check-howto]] |
| Projection | orthographic; at about 1000 studs with a 20° lens the perspective error over one unit is below 1% | |

Roblox Studio was not connected on 2026-11-06, so these come from the local copy of `BRMatchCamera`'s numbers, not a live read. **What this means for size:** a 5.5-stud unit is about **12 px tall** seen from the front, and about **9 × 7 px** from the match camera on a portrait phone (15 × 11 in landscape). Seen from 72°, heights shrink to cos 72° ≈ 0.31 and the ground footprint shows at sin 72° ≈ 0.95.

> **Contradiction flagged:** [[match-camera-animation-constraints]] says heights read at 0.95 and the ground at 0.31, and estimates 50 to 60 px for a unit. [[readability-by-unit-size]] uses the same estimate. Both disagree with the framing numbers above. Their own test step ("place the match camera and a 5.5-stud unit at lane centre; screenshot at 375×812; measure") has not been done. Until it is, this check uses the framing numbers. If the measured size turns out larger (pinch zoom, a different framing), change `CAM` in `silhouette_check.py`.

## Metrics, and how to read them

| Metric | Meaning | Rough reading (from the 8 stored units) |
|---|---|---|
| Fill | silhouette area / bounding-box area | 0.40 (Berserker, spiky) to 0.76 (giant base step 1, boxy) |
| Solidity | silhouette area / convex-hull area | under 0.70 = strong shapes sticking out; 0.92 or more = a featureless blob |
| Aspect | height / width of the bounding box | match view 0.5 to 0.8 for normal units |
| Protrusions | outline peaks around the centre (prominence at least 8% of the largest radius, 6° apart): hat tips, weapons, elbows | 0 in the match view = a blob |
| Phone px | width × height at true phone size | normal units 9 to 13 px wide in the match view (portrait) |
| Phone IoU | overlap with another unit's phone-size silhouette (aligned bottom-centre) | readable if under **0.80** against each of the three nearest |
| Shape IoU | the same with both shapes scaled to 64 px tall | says whether the *shape* differs, apart from size |

**Gate (WARN, not auto-reject):** match-view phone IoU of 0.80 or more against an existing unit, match-view solidity of 0.92 or more, or no protrusions in the match view. A warning means: widen the stance, push the weapon or hat outside the footprint, or change the outline, then run it again. It does not replace the rubric.

## Test run, 2026-11-06

Stored library: Jester, Bulwark, Gambler, Berserker, Shadow Blade, Skeleton v2, Giant base flat top (approved) and Plume Knight (in progress). Iron Warlord was rendered but left out: its `baked.blend` has no legs and a long spike, so its height scaling is wrong.

| Unit | Status | Match fill / solidity / aspect / protrusions | Match px (portrait, landscape) | Front fill / solidity | Nearest three (phone IoU, match view) | Readable |
|---|---|---|---|---|---|---|
| Jester | approved (quality ladder clothing armour top rung) | 0.60 / 0.83 / 0.73 / 8 | 9 × 7, 15 × 11 | 0.59 / 0.74 | Shadow Blade 0.60, Berserker 0.51, Skeleton 0.50 | yes |
| Bulwark | approved ("very good and done") | 0.58 / 0.83 / 0.82 / 5 | 9 × 7, 14 × 12 | 0.56 / 0.81 | Berserker 0.77, Shadow Blade 0.77, Plume Knight 0.70 | yes, but close |
| Gambler | approved | 0.58 / 0.85 / 0.54 / 5 | 11 × 6, 17 × 9 | 0.49 / 0.71 | Bulwark 0.62, Berserker 0.60, Shadow Blade 0.57 | yes |
| Giant base step 1 | **rejected** ("I don't like this model") | 0.76 / 0.88 / 0.59 / 6 | 15 × 9, 24 × 14 | 0.62 / 0.75 | Giant base flat top 0.84, Jester 0.37, Shadow Blade 0.36 | **no** (WARN) |

What the numbers say:
- **The rejected base was the boxiest and most solid shape tested** (match fill 0.76 against 0.58 to 0.60 for the approved units; side solidity 0.89). Its only WARN is overlap with its own approved successor, which is expected, since the same base was reworked. The creator rejected it for chest topography ("slabs"), a surface fault that a silhouette cannot see. The silhouette check does not replace the rubric for bodies.
- **Bulwark sits close to Berserker and Shadow Blade** (0.77) at phone size: three melee humans with a similar footprint. Their shapes differ more at 64 px (Shadow Blade 0.61), so the overlap comes mostly from size. That is the main readability risk in the current roster: at 9 × 7 px, melee humans are told apart mainly by colour and the weapon outside the footprint, which agrees with [[birds-eye-attack-readability-howto]].
- At true portrait size every normal unit is a 9 to 13 px smudge. The shape signals that survive are the width (weapons, shields, stance) and the hat or crest. This is the strongest argument for the "put the read in the ground plane" rule in [[match-camera-animation-constraints]].

## Where it sits in the critic

- [[creator-critic-howto]] step 2 (Look): for any character, unit or structure preview, run the check and open `sheet.png` alongside the renders. Report the match-view fill, solidity, protrusions and the nearest phone IoU in the critic output.
- A WARN is scored under the rubric's readability or design criteria, not as an auto-reject. A unit that overlaps an existing one by 0.80 or more cannot score 8 on "reads from the match camera".
- After approval, store the unit: `render ... --library --status approved`.

## From the research sweep (2026-11-19)
This page is over length, so the sweep's additions are on [[silhouette-check-howto-part-2]]: the 64 px piece-count and area gate, a greyscale value check, a thickness guide, matching the reference camera before judging proportions, and the 1.15x pose-to-pose footprint change. Faction shape families and the 64-128 px faction cue check are on [[faction-style-bible-howto]].

## Related

- [[silhouette-check-howto-part-2]], [[faction-style-bible-howto]], [[creator-critic-howto]], [[pre-mortem-method]], [[match-camera-animation-constraints]], [[readability-by-unit-size]], [[birds-eye-attack-readability-howto]], [[match-moment-check-howto]], [[quality-ladders]]

## Sources

- [[match-moment-check-howto]] (match camera framing and pixels per stud)
- game facts register (unit size 5.5 studs, giants 1.5 times)
- the feedback log (unit approvals and the giant base rejection)
- [[creator-critic-howto]] (calibration case 3)

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-quality-gate]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​