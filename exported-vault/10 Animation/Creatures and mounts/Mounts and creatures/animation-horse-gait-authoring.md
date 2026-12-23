---
status: research
type: research
tags: [research, animation, horse-gait]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 22
---

# Horse and rider animation: gait authoring, key poses and mounted combat

Scope: how to author a horse (walk, trot, canter, gallop, idle, rear, turn, stop, jump, death), how the rider sits and attacks on it, how gaits blend by speed, and how stylized horses differ from realistic ones. Context: [[animation-creatures-and-mounts]] already covers Roblox rig rules (Motor6D, 4-bone limit, one clip per FBX, Bone-to-Bone parenting). This note does not repeat those rules; it goes deeper on the horse itself. Related: [[animation-walk-run-cycles]] (biped method, reused here), [[animation-partial-body-and-additive]] (upper-body layering for the rider), [[animation-melee-swordplay-reference]] (swing weight), [[animation-top-down-readability]] (silhouette from above), [[animation-sprint-and-locomotion-blending]] (speed blending), animation playbook your game (the biped playbook this should mirror).

Confidence note: footfall orders below are sourced from an equine magazine explainer and a horse-gait guide. Frame counts are **my estimates** (marked E) and must be checked against Muybridge plates or real footage. I did not find a published stride-rate table for horses in this pass. The web search budget ran out during this session, so the Roblox-specific mount-bone example and the rear-up and death references are thinner than the rest.

## Key rules (TL;DR)
- Footfall order is the first thing to get right. Walk is a 4-beat lateral sequence (right hind, right fore, left hind, left fore). Trot is 2-beat diagonal pairs. Canter is 3-beat with a lead. Gallop is 4-beat with a suspension phase (left lead: right hind, left hind, right fore, left fore). (Equus-sourced, see Details.)
- Author each gait as a stride loop of 8 to 12 key poses (E), not as a walk with more speed. A horse at gallop is a different clip, not a faster walk.
- Lock the spine and head early. The back arches and extends with each gait (E), and the head and neck nod with the stride. These carry the read from a top-down camera more than the legs do.
- Keep the rider's seat on the horse's back. The rider's pelvis rides the saddle and follows the horse's back, so bind the rider to a horse spine or saddle Bone and key only the rider's upper body and legs for effort, not the seat.
- Rider upper body and sword swings go on an Action layer (upper-body joints only). The horse keeps its gait on Movement. This matches the partial-body rule in [[animation-partial-body-and-additive]].
- Blend by speed with one locomotion set (idle, walk, trot, canter, gallop), not stacked tracks. Trot to canter and canter to gallop need a passing or transition clip, not a simple cross-fade.
- Stylize the proportions and exaggeration, not the footfall logic. A bent neck is forgivable; legs placed in the wrong order or too far back are not (sourced from a game review, see Details).
- Death and rear-up need custom clips. The engine fallover looks wrong on a quadruped (forum sourced).
- Build a horse silhouette test at phone zoom before rigging: head, withers and rider as one black shape, then check each gait pose.
- Keep the rig small (about 30 to 40 bones total for horse plus rider, E). Skin heavy detail (mane, tail) with few bones, see the overlap notes below.

## Details

### Footfall order by gait (sourced)
- **Walk (4-beat):** right hind, right fore, left hind, left fore. One foot is always on the ground. ([Equus, the art of horse gaits](https://mynewhorse.equusmagazine.com/2023/08/06/the-art-of-horse-gaits-a-basic-guide-to-equine-movement); [Horse Footfall Patterns, Loughborough](https://lbas.lboro.ac.uk/pattern/horse-footfall-patterns.html))
- **Trot (2-beat):** diagonal pairs land together. Pairs are left hind with right fore, then right hind with left fore. All four feet are briefly airborne between strides. ([Equus](https://mynewhorse.equusmagazine.com/2023/08/06/the-art-of-horse-gaits-a-basic-guide-to-equine-movement))
- **Canter (3-beat):** one diagonal pair lands together, then the two other feet land separately, then suspension. Left lead: right hind, then left hind with right fore, then left fore. Right lead is mirrored. ([Equus](https://mynewhorse.equusmagazine.com/2023/08/06/the-art-of-horse-gaits-a-basic-guide-to-equine-movement))
- **Gallop (4-beat, rotary or transverse):** left lead order is right hind, left hind, right fore, left fore, then suspension. Right lead: left hind, right hind, left fore, right fore. Some sources count a fifth beat in an extended gallop. ([Equus](https://mynewhorse.equusmagazine.com/2023/08/06/the-art-of-horse-gaits-a-basic-guide-to-equine-movement); the rotary gallop detail below comes from a separate Equus analysis)
- **Rotary gallop detail:** an Equus analysis describes two suspension periods per rotary stride. The first comes from a strong hind push in a low arc, which needs a very elastic back and reaching forelegs. The second is the ordinary gallop suspension. ([Equus, rotary gallop analysis](https://www.pressreader.com/usa/equus/20181023/282273846318993))

**Conflict to resolve:** [[animation-walk-run-cycles]] and [[animation-creatures-and-mounts]] list a walk as rear left, front left, rear right, front right. That is the same lateral idea starting from the left hind, while the Equus order starts from the right hind. Both are valid lateral walks. Pick one start leg per clip and label it in the Blender file. The Equus lead convention is the one to check the gallop against.

### Frame counts and timing (estimates, verify)
Roblox's Animation Editor runs at 30 fps (see [[animation-walk-run-cycles]]). Author in seconds first, then count frames.

| Gait | Real stride, approx (E) | Frames per full stride at 30 fps (E) | Keys per stride (E) | Notes |
|---|---|---|---|---|
| Walk | about 1.0 to 1.2 s | 30 to 36 | 8 | Stance about 60 percent of the cycle (biped rule applied, E) |
| Trot | about 0.6 to 0.75 s | 18 to 24 | 6 | Two diagonal contacts, one airborne frame |
| Canter | about 0.8 to 0.9 s | 24 to 28 | 6 to 8 | Three contacts, then suspension |
| Gallop | about 0.5 to 0.6 s | 16 to 20 | 8 | Four contacts plus two suspension frames |

- These are my estimates from general knowledge, not from a sourced table. The search for stride rate per gait returned only robot-gait frequencies (Moro et al., 2013, about 3.4 Hz walk and 4 Hz trot, a quadruped robot, not a horse) and a Standardbred trot study without values, so they are **not** horse data. ([Moro et al., horse-like gait robot](https://www.is.mpg.de/publications/moro_horse-like_2013))
- Existing note claim: a Superhive gallop set advertises 30 FPS with push-off, flight and landing (see [[animation-creatures-and-mounts]]). This is a product claim, not a published frame count.
- The Garagefarm Animbox horse uses a 32-frame cyclic walk, with a note that its initial forward keys covered too much distance in too little time. Treat 32 frames as a walk-cycle length, not a gallop. ([Garagefarm, quick animated horse with Animbox](https://garagefarm.net/blog/quick-and-dirty-animated-horses-in-blender-with-rigify-animbox))
- Muybridge's 1878 to 1887 plates are the closest primary reference. The museum pages for plates 627, 628 and 633 (galloping "Annie G.", "Daisy", "Bouquet") give layout only, with grids of about 12 to 24 frames. Their auto-generated descriptions are not reliable for counts. ([NGA, Plate 627](https://www.nga.gov/collection/art-object-page.167045.html); [NGA, Plate 628](https://www.nga.gov/artworks/167046-plate-number-628-daisy-galloping); [NGA, Plate 633](https://www.nga.gov/collection/art-object-page.167051.html))
- **Mistake to avoid:** a 12-frame trot from one blog and a 24-frame walk from another are both per-step or per-cycle numbers. Always write the unit (per stride, per step, per cycle) next to the number. Note the same confusion in animation playbook your game.

### Spine, head and neck
- **Spine:** Gallop is described as a wave-like motion with the spine compressing and extending (Pluralsight Maya quadruped course outline, and a commercial Blender gallop set that emphasises spine compression and extension). Keep the back flexing in the strong push, then extending in the reach. ([Pluralsight, quadrupeds in Maya](https://pluralsight.com/courses/quadrupeds-maya-8-5-3272); [Superhive, horse skeleton set](https://superhivemarket.com/products/horse-skeleton-rigged-for-blender-animated-set))
- **Head and neck (partly sourced):** a treadmill study of Standardbreds found head and neck oscillation is characteristic of each gait. It estimated that passive energy in the nuchal ligament carries about 55 percent of the head and neck work at the walk and about a third at trot and canter. The head moves rhythmically with each stride. Gallop head behaviour was not found. ([Equus / peer-reviewed summary, head and neck study](https://pubmed.ncbi.nlm.nih.gov/25127376/))
- **Head bob is a lameness cue:** a rhythmic head rise and dip is the usual sign of a sore leg at walk or trot. For a game, the head bob should be in phase with the stride, and any asymmetry reads as "hurt". Keep it symmetric unless you want a limp. ([Equus, head bob and lameness](https://equusmagazine.com/lameness/how-to-interpret-your-horses-head-bobs))
- **Authoring (E):** key the head 1 to 2 frames behind the withers at each gait, with the neck lifting at the push-off and dropping at the landing. Give the head its own small lag, as in [[animation-walk-run-cycles]] for a human head.

### Tail and mane overlap
- Tail and mane are secondary motion. Use a short Spline IK or 3 to 4 bone chain with lag, as in [[animation-creatures-and-mounts]] (Spline IK, bake before export, 4 influences per vertex). Keep the chain in phase with the head: it lifts on gallop push-off and trails on landing (E).
- Do not give the mane and tail their own loops that drift out of the stride. Tie their phase to the stride cycle length.

### Gait blending by speed
- **Approach used in games (sourced):** a 2D blend space with speed and direction, with per-gait clips, and a trot-to-canter boundary that needs a special transition. A creature-animation guide describes the same setup. ([MoCap Online, creature animation guide](https://mocaponline.com/blogs/mocap-news/creature-animation-games-guide))
- **Transitions are the hard part:** research on horse gait synthesis treats gait change as the hard problem, and proposes asynchronous time warping so the gait switches with speed. It is a research prototype, not confirmed to be the RDR2 method. ([CASA12 horse gait synthesis, NYCU](https://people.cs.nycu.edu.tw/~wclin/horse/horse_CASA12.pdf); [NYCU record](https://ir.lib.nycu.edu.tw/handle/11536/21735))
- **Passing phase:** a Houdini forum reply notes that a trot to gallop change needs its passing phase, not a single-frame switch. In Roblox this means a short transition clip, or a fade with a matched phase (E). ([Houdini forum, horse gait change](https://www.sidefx.com/forum/post/227914))
- **Stride width:** horses take wider steps when they go faster, rather than just cycling faster. A speed-matched clip needs its stride scaled, not only its playback rate. ([same Houdini thread](https://www.sidefx.com/forum/post/227914))
- **Roblox mapping (E):** use speed bands on the horse (idle 0, walk up to about 0.3 of max, trot about 0.3 to 0.6, canter about 0.6 to 0.8, gallop above 0.8). Stay inside about 0.75x to 1.25x playback rate per clip (rule from [[animation-walk-run-cycles]]). Outside that, use the next gait clip.
- **Game-industry reference:** RDR2's team said earlier horses had discrete speeds with no range, stiff turns and inconsistent transitions. Their fix was to unify human, animal and horse movement systems and add range and variation. ([Game Developer, Rockstar's horse](https://www.gamedeveloper.com/design/rockstar-s-quest-for-the-ultimate-video-game-horse); [GameSpot, ⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​