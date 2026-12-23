---
type: concept
status: current
tags: [howto, animation, research-sweep, mount, quadruped, centennial, horse]
created: 2026-11-19
updated: 2026-12-07
sources: 5
---

# Centennial animation, part 2: horse gaits, mounts and the head cap (how-to)

Second part of [[centennial-animation-howto]], added by the 2026-11-19 research sweep: the Horse_Head pitch cap, footfall orders per gait, horse one-shots, the rider-and-mount joint tree, speed tiers read from above, and the rig route. The general rules apply to every four-legged unit. The approved Centennial gallop (4 poses on twos) wins over the estimated key plans below. Posing is FK only (creator 2026-11-17); the IK leg setups in the sources are left out. Frames at 60 fps.

## Numbers

| Item | Value | Source |
|---|---|---|
| Horse_Head pitch up | at most +0.05 rad (HEAD_UP_MAX, gallop too); down is clean to -0.3 | idle audit |
| Walk | 4-beat lateral RH, RF, LH, LF; about 8 keys over 30-36 f | [[animation-horse-gait-authoring]] |
| Trot | 2-beat diagonal pairs; about 6 keys over 18-24 f | [[animation-horse-gait-authoring]] |
| Canter | 3-beat with a lead; about 7 keys over 24-28 f | [[animation-horse-gait-authoring]] |
| Gallop | 4-beat with suspension (left lead RH, LH, RF, LF); about 8 keys over 16-20 f | [[animation-horse-gait-authoring]] |
| Rear-up | 40-60 f; peak held 0.6-1.0 s | [[animation-horse-gait-authoring]] |
| Turn | 0.5-0.8 s lean | [[animation-horse-gait-authoring]] |
| Horse idle | 60-90 f loop, head sway 1-2 deg, one tail flick, weight shift every 20-30 f | [[animation-horse-gait-authoring]] |
| Speed tiers | 4 (idle, walk, trot or canter, gallop), playback 0.75-1.25x | [[animation-mounted-hero-unit-design]] |
| Rig budget | about 30-40 bones (horse plus rider) | [[animation-mounted-hero-unit-design]] |

The key-plan frame counts are estimates at an unstated frame rate: rescale and check them against the installed gallop before use.

## Steps: head cap

1. Never pitch Horse_Head up by more than 0.05 rad; above that the neck lifts off the chest.
2. Turn head tosses into a dip down and a flick back up.
3. Render close-ups at each pitch for any pivoted head part.

## Steps: gaits

1. Key each gait as its own stride loop of 8-12 key poses, in its own footfall order. Never make a gait by speeding up the walk.
2. Keep the leg order identical across all four-legged units.
3. Spine arch and head nod carry the read from above more than the legs do; animate them first.

## Steps: one-shots

1. Rear-up: bend the hind legs with fetlocks lowered, hold the peak 0.6-1.0 s, land front feet first.
2. Turn: lead with the head, then the spine lean, legs last; the rider's torso counter-rotates.
3. Stop: hind legs slide under, weight back, neck drops, 2-3 steps, slightly shorter than trot-to-walk.
4. Idle: as in the table, with the ear twitch on its own layer.
5. Death and rear need custom clips; the engine fall-over looks wrong on a quadruped.

## Steps: rider and mount in one tree

1. Build horse, saddle and rider as one Motor6D tree, the rider hanging off a saddle joint. One Animator, never a Seat weld ([[animation-mounted-hero-unit-design]]).
2. Gait clips key only horse joints at Movement priority. The rider's Action clip keys only rider joints at Action priority.
3. Untested: confirm unkeyed rider joints hold their pose under the second track.

## Steps: speed tiers from above

1. At the match camera the legs are a few pixels. Show the tier through dust, shadow stretch and body-bob size.
2. Ship a cheap fallback first: sine body bob, rider bob and a turn lean from one client loop, no leg animation.
3. Add walk and gallop clips only after a phone MicroProfiler pass. Hero mounts keep `PreferLodEnabled = false`.

## Steps: rig route

1. Separate meshes for legs, head, ears and tail: a rigid Motor6D chain.
2. A continuous body or long tail: skinned bones, starting from the Rigify Basic Quadruped, Wolf or Horse meta-rigs (Rigify assumes 1 unit = 1 m) ([[animation-quadruped-rigging-blender]]).
3. Spine 3-5 bones; root at the origin with no weights; tail 3-5 bones; ears 2 single bones.
4. Skinned route: 2-bone blend at shoulders, hips and neck, hard boundaries at knees and hocks, then Limit Total 4 and Clean ([[skinned-mesh-weight-audit-howto]]).
5. Bone names use .L/.R and never match mesh names or R15 names. Bake to keys before export.

## Checks

- No head pitch above +0.05 rad in any clip.
- Footfall order per gait matches the table; all quadrupeds share it.
- Rider joints stay on the saddle through every gait clip.
- A phone profile pass exists before leg clips ship.

## Related
[[centennial-animation-howto]] · [[animal-creation-and-rigging-howto]] · [[centennial-armour-and-horse-howto]] · [[standing-rules-animation-locomotion]]

## Sources
idle audit · [[animation-horse-gait-authoring]] · [[animation-mounted-hero-unit-design]] · [[animation-quadruped-rigging-blender]] · [[animation-creatures-and-mounts]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[animal-creation-and-rigging-howto-part-2]]: shared topics: gaits, gallop, mounts

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​