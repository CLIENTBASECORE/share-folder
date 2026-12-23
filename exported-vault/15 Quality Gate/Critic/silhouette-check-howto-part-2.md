---
type: concept
status: current
tags: [howto, models-art, research-sweep, critic, silhouette, value-check, readability]
created: 2026-11-19
updated: 2026-12-07
sources: 7
---

# Silhouette check, part 2: 64 px gates, value check and pose change (how-to)

Part 2 of [[silhouette-check-howto]], which was over length. It adds the 2026-11-19 research sweep's checks: a 64 px piece-count and area gate for single pieces (hair, helmet, crest, accessory), a greyscale value check, a thickness guide, a camera-match step before judging proportions, and a pose-to-pose silhouette change for animation. Like part 1, these are WARN checks scored under the rubric, not auto-rejects. Faction shape families and signature cues are on [[faction-style-bible-howto]].

## Numbers

| Check | Value | Source |
|---|---|---|
| Piece silhouette render | flat black on white, 420 x 420, gameplay or three-quarter angle | [[ugc-style-check-toolkit]] |
| Downscale | 64 x 64 bilinear, threshold 128 | same |
| Area kept at 64 px | at least 95 % | same |
| Separate shapes at 64 px (4-connected) | at most 8 (refs 1-8, 13 of 14 kept 95 %+; the 19-piece scythe failed) (corrected 2026-11-20, research critic) | [[ugc-silhouette-shape-language-rules]] l.16 |
| Bbox fill (foreground / bbox) | 0.35-0.85 | same |
| Thin-detail-loss number | do not gate on it (did not separate good from bad) | same |
| Thickness guide for parts that carry the silhouette | about 0.15 studs (about 7 px when 2 studs span 100 px) | [[ugc-silhouette-shape-language-rules]] |
| Items with bbox fill under 0.25 | at most 2 lines thinner than 0.15 studs | same |
| Greyscale check scale | 1/3 | [[organic-handpainted-muscle-breakdown-recipes]] |
| Weapon head value steps | 3: dark body, mid core, light rim | [[reference-analysis-ugc-accessories-creatures]] |
| Bird's-eye footprint change between adjacent key poses | at least 1.15x in at least one pair (R4G p10 1.23, p50 1.43, p90 1.79; yaw-free front box 1.14 / 1.34 / 1.70) | [[limb-positioning-by-situation-2026-11-13]] |

## Steps: 64 px piece gate

1. Render the piece as a flat black silhouette at 420 x 420 on white, from the gameplay or three-quarter angle.
2. Downscale to 64 x 64 bilinear and threshold at 128.
3. Count 4-connected components (at most 8; corrected 2026-11-20, research critic) and the area kept (at least 95 %). Gate bbox fill at 0.35-0.85.
4. `style_check.py` (vault `wiki/research/ugc/scripts/`) outputs `area_kept_64`, `shapes_64` and `bbox_fill`.
5. The measured failure: a scythe whose thin edge lines broke it into 19 pieces.

## Steps: thickness (PREFER, provisional)

1. Aim for about 0.15 studs in the narrowest direction on solid parts that carry the silhouette. Items with bbox fill under 0.25 may have at most 2 lines thinner than that.
2. The hard floor for free-standing parts is on [[gear-clearance-and-pose-clip-howto]] (about 0.1 studs, tips 0.03).
3. The creator's directive wins: close-up detail is never cut for being small, and thin spear hafts stay ([[weapon-recipe-howto]], wording 4 and Q6). Thicken a thin line only when it breaks the 64 px gate.

## Steps: greyscale value check

1. Before adding colour detail, put a black Color Fill layer in Color blend mode over the render and view it at 1/3 scale.
2. Values run darker toward the feet and lighter toward the head; the upper torso gets more contrast than the legs, and detail goes where the contrast is.
3. Each muscle or armour group must separate as its own value group. If one does not, widen the value span before adding lines.
4. Blades and weapon heads show three clear value steps: dark body, mid core, light rim.

## Steps: match the reference camera first

Before judging a model's proportions against a reference, match the reference's camera angle. A steep reference view made a low crown look tall on the wolf hat (wolf hat modular analysis). On dark non-metal pieces, set specular near zero and paint the highlights, because black reads as grey if the material reflects (metal armour stays reflective, [[standing-rules]]). Remove nothing without checking what it was covering.

## Steps: pose-to-pose silhouette change (animation)

Measure the bird's-eye footprint (x times y over body height squared, yaw removed) on each key pose. At least one pair of adjacent key poses should change it by 1.15x or more.

## Checks

- `area_kept_64` 0.95 or more, `shapes_64` 3 or less, bbox fill 0.35-0.85.
- Greyscale view shows each group as its own value.
- Proportion judgements name the camera angle used.

## Related

[[silhouette-check-howto]] · [[faction-style-bible-howto]] · [[gear-clearance-and-pose-clip-howto]] · [[anime-hair-howto-part-2]] · [[weapon-recipe-howto]]

## Sources

[[ugc-style-check-toolkit]] · [[ugc-silhouette-shape-language-rules]] · [[organic-handpainted-muscle-breakdown-recipes]] · [[reference-analysis-ugc-accessories-creatures]] · wolf hat modular analysis · [[limb-positioning-by-situation-2026-11-13]] · [[model-modular-armor-equipment]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-quality-gate]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​