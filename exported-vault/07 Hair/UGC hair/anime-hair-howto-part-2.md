---
type: concept
status: current
tags: [howto, models-art, research-sweep, hair, anime, silhouette, strand-lock, uv]
created: 2026-11-19
updated: 2026-12-07
sources: 5
---

# Anime hair, part 2: silhouette limits, lock generator and shared ramp (how-to)

Part 2 of [[anime-hair-howto]], which was over length. It adds the measured silhouette and lock-shape limits from the top-rated hair study, the strand-lock generator settings, a shared UV ramp for ribbon-built hair, and the one-tip-family rule. The hair quality gate checks hard faults only (floating, clipping, bald or see-through, flat top, balloon, helmet, stub ends, inside showing, not one design); the creator's eye judges looks (decision register 2026-11-16). Stand-off numbers are in [[standing-rules]] ("references win", 2026-11-16).

## Numbers

| Item | Value | Source |
|---|---|---|
| Closed-mask aspect above the jaw (width / height) | at most 1.17; references average 1.08 (p10 0.99, p90 1.14) | hair shape study top rated |
| Area centroid | about 0.21 stud above the head centre | same |
| Front dome peak | 1.04x or more | same |
| Lock root width | at most 0.55x the lock's widest width | same |
| Lock widest point | 22-46 % of the length from the root | same |
| Lock tip width | 0.16x the widest or less | same |
| Chunk area share / side plate share | 30 % or more / 35 % or less | same |
| `strand_lock` rings | 6 rings, one-point tip (34 tris per lock) | [[strand-tracer-study-2026-11-15]] |
| `strand_lock` bend radius | at least 1.0x the local half width | same |
| Lift mode | `--lift-mode snap 0.02` | same |
| Native 44-lock hair vs wrapped | 9,204-18,672 tris (2.3-4.7x the 4,000 budget) vs 1,496 | same |
| Pointed-tip taper | to half the base width or less over the last 0.5 studs | [[ugc-silhouette-shape-language-rules]] |

## Steps: silhouette and lock shape

1. Render the hair plus head as a closed mask above the jaw. The aspect (width over height) must be 1.17 or less: a near-round oval.
2. Check each lock: root at most 0.55x its widest width, widest point 22-46 % from the root, tip 0.16x the widest or less.
3. Keep locks flat, wide and nearly straight, curving only near the tip; round, curved locks read as tentacles ([[archer-hair-attempt-analysis]], already on part 1).
4. **One tip family per piece:** use either pointed or rounded tips in one item, never both. A pointed tip narrows to half its base width or less over its last 0.5 studs. Mixed tips look unplanned at 64 px ([[ugc-silhouette-shape-language-rules]]).

## Steps: traced locks with the generator

1. Build traced locks as wrapped meshes with `strand_lock`: 6 rings, a one-point tip, bend radius at least 1.0x the local half width, `--lift-mode snap 0.02`.
2. Never use native curves for a whole hair. If native curves are used for a few pieces, set resolution_u to 6 and use POLY, not NURBS.
3. Run a self-intersection check and `hair_mesh_check.py` before use.

## Steps: one shared ramp for ribbon-built hair

For hair built from curve ribbons ([[orange-goggle-hair-analysis]]):

1. Make each ribbon from a curve with a flattened-lens bevel (about 1 wide by 0.25 deep, slightly cupped), thin at the root, widest at a third, to a sharp tip. Convert at about 6 segments across by 12 along.
2. Unwrap every ribbon with V running root to tip and stack them all on one 1024 strip, so one ramp image colours every clump.
3. Give accent clumps their own strip on the same texture.
4. Bake soft occlusion on top so overlaps and roots go dark.

Chunk-built hair keeps part 1's method: one 1024 map per piece, 24 x 24 ray-cast shadow samples per chunk with the light on the centre line, one shine ring by real height, strand count by piece size ([[archer-hair-attempt-analysis]]).

## Checks

- Aspect 1.17 or less; every lock inside the shape limits.
- One tip family per item.
- Triangle count reported; `hair_mesh_check.py` clean.

## Related

[[anime-hair-howto]] · [[female-short-anime-hair-howto]] · [[female-long-hair-howto]] · [[silhouette-check-howto-part-2]]

## Sources

hair shape study top rated · [[strand-tracer-study-2026-11-15]] · [[orange-goggle-hair-analysis]] · [[archer-hair-attempt-analysis]] · [[ugc-silhouette-shape-language-rules]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-hair]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​