---
type: concept
status: current
tags: [animation, walk, run, locomotion, r6, 60fps, howto]
created: 2026-11-06
updated: 2026-12-07
sources: 3
---

# Walk cycles by unit type (how-to)

Five locomotion patterns for your game units, each sized so the feet never slide: **stride length = move speed × cycle time**. Frames at 60 fps. The existing R6 walk tooling is `build_r6_anim.py` and the vault's [[r6-animation-guide]]; the motion library's locomotion templates ([[motion-library-catalogue]]) win where they differ. Principles from [[clash-style-unit-animation-principles]] and the twelve principles (twelve principles and survival kit notes).

## Table

| Pattern | Units | Cycle (f) | Steps per cycle | Stride (studs) at the unit's speed | Body bob | Arms | Camera read |
|---|---|---|---|---|---|---|---|
| Hop-walk | swarm (3-stud skeletons, goblins) | 24–30 | 2 hops | speed × 0.4–0.5 s | 0.3–0.5 stud up on each hop, 2 f squash on landing | tucked or swinging 60° | the up-down bob is what the camera sees; make it big |
| Stride | medium (5.5-stud fighters) | 40–48 | 2 | speed × 0.67–0.8 s | 0.15 stud, down on contact, up at passing | opposite swing 40–50°, weapon arm damped to 25° | shoulder twist 10–15° per step reads from above |
| Stomp | large (8–10 studs) | 60–72 | 2 | speed × 1.0–1.2 s | 0.4 stud drop on each plant, 3 f hold at the bottom; a ground dust puff per plant | 30° swing, slow | the plant hold and the dust make the weight |
| Float | flying | 90–120 (loop) | none | — | 0.5-stud sine bob, 8° roll on turns | wings or cloak on a 2-link delay | the shadow disc on the ground tells height |
| Crawl / scuttle | spiders, mites, crawling bosses | 16–20 | 4–6 leg beats | speed × 0.3 s | none; the body stays level | legs in two alternating sets | leg count and speed, not bob |

## Rules
1. Contact and passing poses are the keys; hold the contact 2–3 f on stomps, 0 on strides, 1 f on hops; 1–2 f linear between keys for snappy units, Bezier for giants.
2. No foot slide: play the clip at the unit's actual speed in the test area and watch the planted foot against the ground texture.
3. The first and last frames match exactly (seamless loop); check tangents too ([[idle-loops-howto]]).
4. Turning: a 90° turn is 6–8 f for medium, 3 f for swarm, 12–16 f for large, with the head leading by 2–3 f.
5. Starting and stopping: 2 f lean into the first step; a 4–6 f settle after the last, with one small overshoot.
6. Attack transitions: locomotion blends out in 2 f into the attack's pop; the attack's recovery ends in the walk's contact pose, not the idle, when the unit is still moving.
7. Weapons bob opposite to the body (down when the body is up) by 0.1–0.2 stud; capes and hair follow with the chain delay ([[secondary-motion-chain-rules]]).

## Test
1. Play each unit walking a 40-stud lane at 60 fps; count frames per cycle and compare with the table.
2. Overlay a 1-stud grid: the planted foot moves less than 0.1 stud during contact.
3. Loop seam: 3 loops, no pop.
4. Match-camera render at 390 px: the bob or shoulder twist is visible at 50 % zoom.

## Related
Part 2 (research sweep 2026-11-19: lanes, stop-and-attack blending, size scaling, flyers, mirrored halves, fixed stride, footfall shake): [[walk-cycles-by-unit-type-howto-part-2]] · [[r6-animation-guide]] · [[motion-library-catalogue]] · [[animation-rules-by-unit-size]] · [[idle-loops-howto]]

## Sources
twelve principles and survival kit notes · supercell art and animation sources · [[stylised-snappy-animation-study-2026-11-05]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​