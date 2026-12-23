---
status: research
type: research
tags: [research, animation, horse, quadruped]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 9
---

# Mounted hero unit (rider on horse) for a top-down card battler

Scope: design options for one possible mounted "Hero" unit in your game. Covers rider rig strategy, gait choice by speed, speed-tier readability from the fixed top-down camera, triangle and bone budgets for phones, how Roblox runs a non-Humanoid animated model, and cheap fallbacks. Rig and gait detail is in [[animation-quadruped-rigging-blender]] and [[animation-horse-gait-authoring]]; swarm and LOD rules are in [[animation-many-units-npcs]] and [[animation-performance-mobile]]. Mesh budgets are in [[model-stylized-animals-blender]].

**Evidence legend:** [S] = sourced this session (URL given) or carried from a vault note that cites one. [E] = my estimate or proposal. [U] = unverified, needs a Studio or Blender test. [C] = conflict between sources.

**Research status:** 3 web searches were run this session (budget of about 6 to 12 was not reached, but the searches returned mostly snippets, not opened pages). Two Roblox points and the horse speed numbers are from snippets only. Most Roblox behaviour below is still [U].

## Key rules (TL;DR)
- **Prefer one combined Motor6D tree over two rigs.** Horse body, legs, saddle and rider as parts linked by Motor6D, with the rider hanging off a saddle joint. One Animator, one clip per gait, no cross-rig sync drift. [E] Roblox says the Animation Editor works on non-human rigs whose moving parts are linked by Motor6D [S, Roblox creator-docs animation page, github.com/Roblox/creator-docs].
- **Gait clips key only horse joints; the rider has its own Action clip.** In a shared tree the rider joints must stay unkeyed in the gait clip, and the rider's upper-body clip keys only rider joints. [E, untested that unkeyed joints hold their pose under a second track.]
- **Use four speed tiers, not a continuous blend, on a top-down camera.** idle, walk, trot (or canter) and gallop, with playback speed kept within about 0.75x to 1.25x per clip. [E, the 0.75x to 1.25x band is carried from [[animation-walk-run-cycles]], not re-sourced.]
- **Make the speed tier visible in the silhouette and the ground, not in the legs.** At arena camera distance, leg motion is a few pixels. Use dust or a trail, a shadow stretch, and a body-bob amplitude that rises with tier. [E]
- **Walk and gallop are the two clips that matter most.** Gallop has the most readable 4-beat signature from above. Trot can be a playback-scaled walk or a short clip. [E]
- **Budget the mount as one unit at 2,000 to 2,500 triangles body plus about 500 for tack and rider**, and about 30 to 40 bones total. [E, from [[model-stylized-animals-blender]] and [[animation-horse-gait-authoring]]; listing figures in that note: Sheep in Try horse 2,232, saddle 524, bridle 376 triangles.]
- **Roblox does not document a bone cap for custom non-Humanoid rigs.** Count bones in Studio. [S, gap confirmed in vault notes; none found this session.]
- **Ship the cheap fallback first.** Sine-driven body bob, rider bob and a lean on turns, driven from one client loop, with no leg animation. Add real gait clips only after a phone MicroProfiler pass. [E]

## Details

### 1. Rider rig strategy: separate rig or one combined rig

Three options were considered.

| Option | How it works | Pros | Cons |
|---|---|---|---|
| A. Single combined rig | Horse + saddle + rider as one Motor6D tree. One Animator on the Model. | One animation controller, no sync drift, rider follows saddle by construction, replicates as one unit | Gait clips must exclude rider joints, or the rider is pulled into the gait. Rider upper-body action needs a separate clip. [E] |
| B. Separate rig, parented to saddle | Rider is its own Model with its own Animator. Each frame a script sets rider root CFrame to a saddle attachment. | Rider and horse can be authored separately. Rider can be swapped. | Two Animators, two clip sets, per-frame follow code, jitter risk on the phone. Parenting with Motor6D across two Models is not something I confirmed. [U] |
| C. Rider welded to saddle | Weld the rider to a saddle part. | Simplest. | Rider looks like it rides air or slides when the horse turns. Existing notes call it a common mistake [S, [[animation-horse-gait-authoring]], citing a DevForum reply]. Do not use. |

Recommendation [E]: Option A for the hero. If a rider swap is needed later, split to B only for that unit.

Blender side (carried from [[animation-quadruped-rigging-blender]], section 7): give the saddle its own bone or part on the spine. Use a rigid Bone Parent for a saddle that never detaches, and Child Of only for a prop that can detach.

### 2. Gait selection by speed

**Speed and stride data (sourced, with caveats):**

- Walk stride (one cycle) about 1.0 to 1.5 s, about 0.7 to 1.1 strides per second, typical speed 0.9 to 2.1 m/s. Source: a review cited in a search snippet; URL not captured. [S, weak attribution]
- Sorraia ponies (small horses, a treadmill-style trial): stride duration walk 1.16 s (52 strides/min), trot 0.71 s (85/min), canter 0.58 s (103/min). The authors warn that height and size affect these values. [S, https://agris.fao.org/search/en/records/67497c8e7625988a37226096]
- Icelandic horse GPS study (266 horses), speed ranges in m/s from a search snippet: walk 1.5 to 2.2, slow tolt 3.2 to 5.5, tolt 4.6 to 10.6, trot 4.5 to 8.6, pace 7.1 to 11.9, canter 5.8 to 9.8, gallop 7.9 to 13.5. [S, snippet only, URL not captured. Ranges overlap heavily, for example trot and canter, so treat them as pooled, not per-gait.] [C]
- Thoroughbred canter study (PMC10218737): stride duration and duty factor fall as speed rises. Its speeds (7, 10, 13 m/s) look high for canter, so check the paper. [S, snippet] [C]
- Heglund and Taylor (1988) measured speed and stride frequency across trot and gallop from mice to horses. Only the abstract was seen. [U, no numbers pulled]

**Conflicts to record:**
- Canter stride. The Sorraia study gives 0.58 s. The vault note [[animation-horse-gait-authoring]] estimates 0.8 to 0.9 s (E). The Sorraia value is a small pony. Keep the 0.8 to 0.9 s as a placeholder and measure. [C]
- Gallop stride. No sourced stride duration was found this session. The vault estimate is 0.5 to 0.6 s. [E, unverified]
- Overlapping GPS ranges (above) show that speed alone does not identify the gait. Choose the gait by game speed tier, not by real m/s. [E]

**Converting stride time to frames at Roblox's 30 fps [E, arithmetic on the sourced strides]:**

| Gait | Stride time (source or estimate) | Frames per stride at 30 fps |
|---|---|---|
| Walk | 1.16 s (Sorraia) | about 35 |
| Trot | 0.71 s (Sorraia) | about 21 |
| Canter | 0.58 s (Sorraia) or 0.8 to 0.9 s (vault estimate) [C] | about 17 or 24 to 27 |
| Gallop | 0.5 to 0.6 s (vault estimate) [U] | about 15 to 18 |

Remember the unit: these are per stride (one limb cycle). The vault warns against mixing per-step and per-stride numbers [S, [[animation-horse-gait-authoring]]].

**Game speed tiers (proposal [E]):**

| Tier | Trigger (fraction of max unit speed) | Horse clip | Rider clip |
|---|---|---|---|
| 0 Idle | 0 | idle loop | seated idle |
| 1 Walk | up to about 0.3 | walk, playback about 0.8x to 1.2x | seated, low bob |
| 2 Trot | about 0.3 to 0.6 | walk clip at about 1.2x to 1.5x, or a trot clip if authored | seated, mild bob |
| 3 Gallop | above about 0.6 | gallop | upper-body Action for attacks |

Why not a canter tier: from a top-down camera the canter and gallop differ mostly in tempo. Add canter only if the arena test shows the gap reads. [E]

Transition rule (sourced in the vault from a Houdini forum reply and a research prototype [S, [[animation-horse-gait-authoring]]]): a trot-to-gallop change needs a passing phase, not a single-frame cut. For Roblox this means a short transition clip or a matched-phase fade [E]. The same note says stride width grows with speed, so scale stride, not only playback rate [S, snippet].

### 3. Readability from a top-down camera

- The horse reads as a long capsule with a head poking forward. The head, neck width, saddle or caparison in team colour, and the rider's torso and shoulders carry the read. [E, from [[model-stylized-animals-blender]]]
- Legs are almost invisible at arena distance. Speed tiers must read through: body bob amplitude, ground dust or a short trail, a shadow stretch, and clip tempo. [E]
- Use one contrasting colour on the back (saddle or caparison) so the rider and mount stay separate from the crowd. [E]
- Test: black silhouette of each tier at 9:16 phone size, then compare walk against gallop in one frame pair. Screenshot each tier for the self-review step, per the project rules. [E]

### 4. Triangle and bone budget for phones

- Horse body: 2,000 to 2,500 triangles. Listing horse bodies run 1,600 to 2,500 [S, listings cited in [[model-stylized-animals-blender]]]. [E for the target]
- Tack (saddle, bridle) and rider: about 500 to 900 triangles together. Listing saddle 524, bridle 376 [S, listing]. Accessory cap of 4,000 is third-party only and unverified [U].
- Rider: a small humanoid-style body built from parts, sized like a unit, not a full R15 avatar. Roblox humanoid total of about 10,742 triangles is a reference point only [S, Roblox character spec, cited in vault].
- Bones: about 25 to 30 deform bones for horse plus saddle, plus about 8 to 12 for the rider if skinned, or zero if the rider is rigid parts. IK helper bones are not exported. Total about 30 to 40 [E, from [[animation-horse-gait-authoring]]]. No official cap [U].
- Texture: one 512 atlas for the mount, 256 for the rider if separate [E, from [[model-stylized-animals-blender]]].
- Draw cost on a phone is not measured for this unit. Use the MicroProfiler rule in [[animation-performance-mobile]]: record stepAnimation on a real phone with 10, 25 and 50 units.

### 5. How Roblox runs a non-Humanoid animated model

- **AnimationController plus Animator.** Roblox's reference describes AnimationController as a Humanoid stand-in for animating non-player models [S, https://create.roblox.com/docs/reference/engine/classes/AnimationController]. Its LoadAnimation method is deprecated, so load through an Animator [S, same page; also the vault].
- **Animator placement.** Create the Animator under the controller in Studio, or by script, and load tracks with Animator:LoadAnimation [S, vault, [[animation-many-units-npcs]]]. Each LoadAnimation call makes a new track; cache and reuse them, and watch the community-reported 256-track cap [S community, [[animation-performance-mobile]]].
- **Motor6D joints.** The Animation Editor works on non-human rigs when moving parts are linked by Motor6D [S, creator-docs]. Animate Transform, not C0 or C1 [S, vault].
- **Posing tools.** A DevForum reply says Studio posing tools assume a Humanoid, and suggests editing C0 in code [S, https://devforum.roblox.com/t/how-can-i-pose-rigs-with-animation-controller/4751579]. This conflicts with the creator-docs claim above [C]. Test in Studio: build a two-part joint, keyframe it in the Animation Editor with no Humanoid, and confirm.
- **Replication.** An Animator under a Humanoid or AnimationController in a player's character replicates player-started animations. For NPCs and hero units, play on a server Animator so every client sees the same clip. LocalScript animations show only on that client [S, vault, [[animation-performance-mobile]] and [[animation-many-units-npcs]]].
- **Do not run a Humanoid and an AnimationController on one model.** [S, vault, Roblox animation updates via DevForum]
- **Ground and collisions.** Non-humanoid models can fall through the ground if collisions and joints are not set up [S, DevForum, vault note]. Anchor or set a PrimaryPart as the test requires. [U]
- **Scale.** Scaling a rig can distort Motor6D animations; one developer reimported the rig to fix it [S, va⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​