---
type: concept
status: current
tags: [howto, models-art, research-sweep, animal, creature, fur, quadruped, rig, mount, gait]
created: 2026-11-19
updated: 2026-12-07
sources: 11
---

# Animals and mounts, part 2: budgets, fur, topology, rig and gaits (how-to)

Part 2 of [[animal-creation-and-rigging-howto]], which was over length. It adds the 2026-11-19 research sweep's numbers for any creature: triangle and texture budgets, what to enlarge for the top-down camera, two fur builds, joint topology, the quadruped rig route, export naming, and gait and one-shot plans. The Centennial horse method on part 1 stays the approved path. All clips are made at 60 fps (decision register); frame counts below from older notes are estimates at an unstated rate and must be rescaled and checked against the approved Centennial horse gallop.

## Budgets and top-down read

| Class | Triangles | Texture | Source |
|---|---|---|---|
| Critters, skeletons | 800-1,200 | 256 | [[model-stylized-animals-blender]] |
| Goblins, wolves, boars | 1,200-2,000 | 512 | same |
| Horse body | 2,000-3,000 without tack (tack, saddle, rider counted separately; estimate) (corrected 2026-11-20, research critic) | 512 | same, [[animation-mounted-hero-unit-design]] |
| Bats | 600-1,000 | 256-512 | same |
| One hero dragon | above 3,000 only as a single placed instance (estimate; no 5,000 in the source) (corrected 2026-11-20, research critic) | 1,024 | same |
| Fur blades (large areas) | 300 blades x 5 tris = 1,500 | | [[fur-blade-reference-analysis]] |

These are starting targets; the unit total follows MESH-37 in decision register. One atlas per species.

1. Enlarge what the top-down camera sees: head, ears, horns, wing tips. Give the back one contrasting colour.
2. Eyes are a bold painted shape or a small inset disc. Fur and scales are painted strokes, not alpha cards.
3. Family rule across the roster: one head-to-body ratio, one eye design, one bevel width, one texel density, one team-colour slot (saddle, caparison or banner; [[modular-equipment-kit-howto]]), one rig template.

## Topology and mirror

1. Three tight edge loops at every bending joint (knee, hock, elbow, wrist, hip, shoulder); quads, no n-gons ([[model-stylized-animals-blender]]).
2. Model one side with a Mirror modifier, Clipping and Merge on, origin on the centre line.
3. Turn Clipping off before sliding centre vertices along the mirror axis. Apply the mirror only after checking normals.

## Fur

**Creased-leaf blades for large areas** (mane, tail, pelt, hat) ([[fur-blade-reference-analysis]]):
1. One blade = a 6-vertex diamond with a lifted centre line, about 3x as long as wide, tip curved out, 4-6 tris.
2. Scatter in rows outward from one crown over a dark core, overlapping like roof tiles, tilted 25-40 degrees off the surface, with small random size, roll and yaw. Scale from 0.4 at the crown to 1.0 at the rim.
3. Tips pass the outline; the hem is a jagged row.
4. Bake a bright crest on the crease, dark roots and a root-to-tip gradient.
5. Small patches use one fused mass with a broken edge instead: separate blades on Linia's ear patch failed 5 times (shards, quills, teeth).

**Slab fur, style choice only** ([[video-references-2026-11-03-analysis]]): offer stepped slabs to the creator as an option, never by default. Long overlapping planks follow the body's flow with jagged ends on the back and rump; warm tan on top planes, dark brown to near black on the sides and underneath; small inset panels where light lands; a muzzle of three stacked slabs, a block nose and tiny eyes; paws as dark blocks with thin pale claw bars.

## Rig route

1. **Rigid Motor6D chain** when legs, head, ears and tail are separate meshes; **skinned bones** only for a continuous body or long tail ([[animation-quadruped-rigging-blender]], [[animation-creatures-and-mounts]]).
2. Start from the Rigify Basic Quadruped, Wolf or Horse meta-rigs (Rigify assumes 1 unit = 1 m). Spine 3-5 bones; root at the origin with no weights; tail 3-5 bones; ears as 2 single bones with Damped Track.
3. Rig IK (two-bone leg IK with a pole, a second IK for hock and stifle) is a Blender helper only. Bake to keys before export. Poses themselves are set in FK by the creator's rule ([[standing-rules]], 2026-11-17). Test poles at extreme poses (Blender bug #86792).
4. Skinned route: 2-bone blend at shoulders, hips and neck, hard boundaries at knees and hocks, then Limit Total 4 and Clean.
5. **Export naming:** no bone shares a name with any exported mesh object (the importer turns it into a Motor6D); bone names use .L/.R and never match R15 names. The importer reads only the first animation in an FBX, so export one action per file. Every vertex has a bone, at most 4 influences, none on Root ([[animation-secondary-motion]], [[animation-rigging-tools-for-games]], [[animation-r15-rig-structure]]).
6. Rider and mount as one Motor6D tree: see [[centennial-armour-and-horse-howto]].

## Gaits and one-shots

| Gait | Footfall | Plan (rescale for 60 fps) |
|---|---|---|
| Walk | 4-beat lateral: RH, RF, LH, LF | 8 keys over 30-36 f |
| Trot | 2-beat diagonal pairs | 6 keys over 18-24 f |
| Canter | 3-beat with a lead | 7 keys over 24-28 f |
| Gallop | 4-beat with suspension, left lead RH, LH, RF, LF | 8 keys over 16-20 f |

Source: [[animation-horse-gait-authoring]], [[animation-creatures-and-mounts]].

1. Each gait is its own stride loop of 8-12 key poses, not a sped-up walk. Keep leg order identical across all four-legged units. Spine arch and head nod carry the read from above more than the legs do.
2. **Speed tiers:** four (idle, walk, trot or canter, gallop), playback held within 0.75-1.25x. Show the tier through dust, shadow stretch and body-bob amplitude, since legs are a few pixels at the match camera. Ship a cheap fallback first (sine body bob, rider bob, turn lean from one client loop, no leg clips); add clips only after a phone MicroProfiler pass. Hero mounts keep PreferLodEnabled = false ([[animation-mounted-hero-unit-design]]).
3. **Rear-up:** 40-60 f, hind legs bent with fetlocks lowered, holds 0.6-1.0 s at the peak (still moving slightly, never completely still), lands front feet first.
4. **Turn:** 0.5-0.8 s; the head leads, then the spine lean, legs last; the rider's torso counter-rotates.
5. **Stop:** hind legs slide under, weight back, neck drops, 2-3 steps, slightly shorter than trot-to-walk.
6. **Idle loop:** 60-90 f, head sway 1-2 degrees, one tail flick per loop, weight shift every 20-30 f, ear twitch on its own layer.
7. Death and rear need custom clips; the engine fall-over looks wrong on a quadruped.

## Related

[[animal-creation-and-rigging-howto]] · [[centennial-armour-and-horse-howto]] · [[horn-and-antler-sweep-howto]] · [[winged-unit-howto]] · [[static-mesh-export-howto]]

## Sources

[[model-stylized-animals-blender]] · [[animation-mounted-hero-unit-design]] · [[fur-blade-reference-analysis]] · [[video-references-2026-11-03-analysis]] · [[animation-quadruped-rigging-blender]] · [[animation-creatures-and-mounts]] · [[animation-horse-gait-authoring]] · [[animation-secondary-motion]] · [[animation-rigging-tools-for-games]] · [[animation-r15-rig-structure]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-character-modelling]]

- [[centennial-animation-howto-part-2]]: shared topics: gaits, gallop, mounts

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​