---
type: concept
status: current
tags: [rules, standing-rule, models-art, research-sweep, creatures, weapons, props, silhouette]
created: 2026-11-19
updated: 2026-12-04
sources: 17
---

# Standing rules: models and art, creatures, props, weapons and silhouette

**Summary.** Silhouette, weapon, horn, wing and creature rules. The horn sweep, feather build and joint-loop methods are verified; the silhouette, back-mount and animal-budget numbers were distorted or unsupported and are corrected, and the weapon paint rows defer to the measured MESH-97 to MESH-109 rules.

Sub-page of [[standing-rules-models-art]] (2026-11-19 research sweep). The creator's rules in [[standing-rules]], decision register and the feedback log win over these; newer research wins over older; conflicts are in [[research-sweep-2026-11-19]]. Frame: weapons outline first; close-up weapon detail is never cut for being small and thin spear hafts stay ([[weapon-recipe-howto]], wording 4 and Q6); no plain Neon trim; "No sudden shrink" on tapering forms.

## Silhouette and readability

| Rule | Since | Details |
|---|---|---|
| Render a hair piece, helmet, crest or accessory as a flat black silhouette, shrink it to 64 px, and keep at least 95 % of the area (13 of 14 refs) in at most 8 shapes (refs 1-8; 19 = fail), bbox fill 0.35-0.85 (n of 14 not given in the source) | 2026-10-30 | [[silhouette-check-howto-part-2]] (corrected 2026-11-20), [[ugc-style-check-toolkit]], [[ugc-silhouette-shape-language-rules]] (l.16) ->rule |
| PREFER (provisional, unmeasured): check value separation in greyscale at 1/3 scale before colour detail, values darker toward the feet; adjacent muscle or armour groups differ by at least X value at 1/3 scale | 2026-10-30 | [[silhouette-check-howto-part-2]], [[organic-handpainted-muscle-breakdown-recipes]] (web snippet plus a derived step, no number) ->method ->measure: X, the value step between adjacent muscle or armour groups at 1/3 scale, on the approved Mercenary and the reference set in [[organic-handpainted-muscle-breakdown-recipes]] |
| PREFER (unverified): free-standing thin parts at least about 0.1 studs, tips 0.03 (horn note); thicken only what breaks the 64 px gate; thin spear hafts stay (weapon-recipe Q6). | 2026-10-30 | [[gear-clearance-and-pose-clip-howto]], [[ugc-props-weapons-helmets-gear-blender]] (0.1 is "a safe working guess, unverified"; the old 0.15 for silhouette-carrying parts is not in it and was dropped) ->preset |
| PREFER (provisional, design proposal, unmeasured): give each faction one shape family (knights square, goblins angular, undead thin with round skulls, beasts low and organic, mages tall and conical) and one signature cue checked as a black render at 64-128 px before texturing | 2026-10-29 | [[faction-style-bible-howto]], [[art-factions-and-style-bible]] (64-128 px test marked [Estimate]) ->method (PREFER) |

## Weapons and held props

| Rule | Since | Details |
|---|---|---|
| (+1 evidence for MESH-97) PREFER (provisional, one article): the block-out reads in a one-colour thumbnail at gameplay size (outline first); values planned 70-20-10, accent under about 10 %; two facets on each big flat plane. | 2026-11-16 | [[weapon-recipe-howto]] ("4-5 part hilt" removed 2026-11-20), [[gacha-weapon-craft-research-2026-11-16]] (70-20-10 from one 80.lv article, filed ->question there; guards and hubs are "our inference") PREFER, ->+1 MESH-97 |
| (+1 evidence for MESH-103) Edge light one side, cool top, warm below (pale margin at least 10 L*, 9-18 px at about 1,509 px weapon length, close-up only; replaces the web 3-6 px); gold from pale yellow to deep red-brown with no black, inside MESH-100's 10 deg; gems in four value steps plus one white spark. Question for the creator: glossy metal (CLTH-59) or two-tone non-PBR gold on weapons? (->question) | 2026-11-16 | [[weapon-recipe-howto]], [[gacha-weapon-craft-research-2026-11-16]] ->+1 MESH-103, ->question |
| PREFER (provisional, unmeasured; 13 UGC shots): back-mounted weapons sit diagonally on a plain white R6, one long shape, strong blade-versus-handle contrast. | 2026-11-20 | [[weapon-recipe-howto]] (corrected 2026-11-20), [[reference-analysis-ugc-accessories-creatures]] (says only "diagonal") (replaces the rejected 40-50 degree row) ->measure: the back-mount angle from vertical and the weapon length over body height on the 13 UGC screenshots |
| Preset (N=1 Tide Caller): make a held water or energy orb its own MeshPart (Blender alpha 0.55, Roblox Transparency about 0.4) with the core as separate geometry inside; a held prop is separate from the VFX-54 orb aura (about 0.9 transparency) | 2026-11-06 | [[held-orb-and-translucent-prop-howto]], tide caller design (l.99) ->preset |
| (+1 evidence for MAP-08) Water strips = paired beams (4 of 4 strip features), flame and fog = a few flipbook layers, foliage = double-sided alpha cards sharing one colour map per area. | 2026-11-14 | [[river-and-moat-howto]], [[references-for-games-models-lighting-study-2026-11-14]] (belongs to maps/VFX) ->+1 MAP-08 |

## Horns, wings, feathers

| Rule | Since | Details |
|---|---|---|
| (+1 evidence for BODY-18, MESH-32) Sweep horns as rings along a bent spine with radius = tip + (base - tip) x (1 - t)^p, p 1.4-2.0, tip at least 0.03 studs, tines at least 0.4x the beam radius, about 600-1,200 tris a pair; base starts inside the surface (MESH-32); hooked flowing curve (BODY-18); tri count is an estimate | 2026-10-30 | [[horn-and-antler-sweep-howto]], [[ugc-wings-horns-tails-organic-accessories]] ->+1 BODY-18, MESH-32 |
| Feather wings with primaries on the hand, secondaries on the forearm and tertials on the upper arm, right up to the body, folding straight down behind the back with no gap | 2026-11-19 | [[winged-unit-howto]], [[vfx-video-study-2026-11-19-five-clips]] ->method |
| Model each feather as a three-column sheet widest about 20 % along, Solidify 0.02-0.04 applied, and fan 4-7 around one shared base | 2026-10-30 | [[winged-unit-howto]], [[ugc-wings-horns-tails-organic-accessories]] ->method |

## Creatures

| Rule | Since | Details |
|---|---|---|
| PREFER (provisional, estimates): critters and skeleton minions 800-1,200 tris; goblins, wolves, boars 1,200-2,000; horse body 2,000-3,000 without tack (tack, saddle, rider counted separately); hero dragon above 3,000 only as a single placed instance; within MESH-37; enlarge head, ears, horns and wing tips for the top-down camera by a stated factor. | 2026-10-29 | [[animal-creation-and-rigging-howto-part-2]] (corrected 2026-11-20), [[model-stylized-animals-blender]] (l.22, all [est] proposal) ->preset |
| Put three tight edge loops at every bending joint, quads only, and model one side with a Mirror modifier (Clipping and Merge on) | 2026-10-29 | [[animal-creation-and-rigging-howto-part-2]], [[model-stylized-animals-blender]] ->method |
| Build large fur areas from creased-leaf blades (6-vertex diamond, 3x as long as wide, tilted 25-40 degrees, 0.4 to 1.0 scale crown to rim) over a dark core; small patches use one fused mass | 2026-11-03 | [[animal-creation-and-rigging-howto-part-2]], [[fur-blade-reference-analysis]] ->method |
| **PREFER:** offer stepped-slab fur only as a style choice for the creator, never by default (->question) | 2026-11-03 | [[animal-creation-and-rigging-howto-part-2]], [[video-references-2026-11-03-analysis]] ->question |

## Rejected by the research critic (2026-11-20)

- Preview every back-mounted weapon on a plain white R6 at 40-50 degrees, about 1.3x body height — 40-50 deg and 1.3x are not in the source, which only says "diagonal" on 13 screenshots; replaced by an unmeasured PREFER row above — [[weapon-recipe-howto]], [[reference-analysis-ugc-accessories-creatures]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-blender-modelling]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​