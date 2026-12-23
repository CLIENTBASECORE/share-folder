---
type: concept
status: current
tags: [rules, standing-rule, animation, research-sweep]
created: 2026-11-19
updated: 2026-12-04
sources: 24
---

# Animation rules: locomotion (research sweep)

**Summary.** Locomotion rules: run start ramp and loop posture, walk rates measured from the feet, blending and layering, player and match-unit movement, flyers and mounts. Feet never slide (ANIM-135) and WalkSpeed 16 override every rate and Froude number here.

Run, walk, blending, player movement, unit movement, flyer and mount rules from the 2026-11-19 research sweep. Parent page and precedence: [[standing-rules-animation]]. The creator's rules in [[standing-rules]] win, in particular WalkSpeed 16, "feet never slide" (2026-11-14), "legs stay under the hips, never slid away whole" (ANIM-152) and "runs ease in". Frames at 60 fps.

## Runs

| Rule | Since | Details |
|---|---|---|
| Start a run or dash with an eased ramp: cumulative root travel at f2/4/6/8/12 near 0.17/0.32/0.49/0.70/1.28 studs, reaching 0.9x cruise in about 17 f. | 2026-11-16 | [[stylised-run-howto-part-2]] · [[arm-purpose-study-2026-11-16]] ->preset |
| **PREFER** (provisional, 1 reference: Combat System R6 Run): hold the posture constant (lean 26 deg +-1, root 0.37 down and 0.30 forward) and animate only rotation: one torso yaw sine of +-24 to 27 deg with roll at 0.4x yaw (+-10.5 deg), and the head's world yaw and roll within +-1 deg (100 % counter). | 2026-11-08 | [[stylised-run-howto-part-2]] · [[combat-system-r6-locomotion-study-2026-11-08]] ->preset |
| **PREFER** (provisional, 1 reference): twist each running leg about its own length by +-21 to 25 deg (0.8 to 0.95x torso yaw), against the yaw, so the feet keep pointing forward. | 2026-11-08 | [[stylised-run-howto-part-2]] · [[combat-system-r6-locomotion-study-2026-11-08]] ->preset |
| **PREFER** (provisional, 1 reference): run arms hold 6-7 f at each extreme and whip between them in 8-9 f, peaking at no more than 30 deg/f. Each hand passes at least 0.5 stud outside the hip, and the front hand crosses the chest midline at shoulder height. | 2026-11-08 | [[stylised-run-howto-part-2]] · [[combat-system-r6-locomotion-study-2026-11-08]] ->preset |

## Walks and rates

| Rule | Since | Details |
|---|---|---|
| (+1 evidence for ANIM-135) Measure a locomotion clip's stance-foot speed before installing it, and match it to the movement speed or set the playback rate from it (rate = live speed / clip speed). | 2026-11-08 | [[player-walk-run-v6-howto]] · [[combat-system-r6-locomotion-study-2026-11-08]] ->method ->+1 ANIM-135 |
| Set locomotion playback rate every frame from horizontal HumanoidRootPart.AssemblyLinearVelocity, never WalkSpeed, and never smooth the pose per frame. | 2026-11-08 | [[player-walk-run-v6-howto]] · [[movement-pack-v2-study-2026-11-08]] ->method (clamp part rejected, see below) |
| **PREFER** (provisional, 1 reference: Walk 2): arm swing +20.6/-17.7 deg relative to the torso, +-11 deg arm twist, arms 4 f behind the legs, bob 0.10 stud, each leg 7 deg inward at the plant. | 2026-11-08 | [[player-walk-v17-howto]] · [[movement-pack-v2-study-2026-11-08]] ->preset |
| (+1 evidence for ANIM-62) Give each walking leg fixed stance and swing ranges so no frame has both feet off the ground, and lock stance feet exactly on the ground. | 2026-11-08 | [[player-walk-v17-howto]] · [[cycles-walk-a-g10-discrepancy-analysis-2026-11-08]] ->+1 ANIM-62 |
| Build the second half of a walk or run by pasting each first-half key flipped at the half-cycle frame, then break symmetry (weapon arm damped, free arm counters). | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-tutorial-digests]] ->method |
| (+1 evidence for ANIM-135) Animate locomotion in place, then move the root at a fixed stride (toe distance at contact x 2 per cycle) so the planted foot moves under 0.01 stud during contact (ANIM-135). | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-tutorial-digests]] ->+1 ANIM-135 |

## Blending and layering (Animator rigs)

| Rule | Since | Details |
|---|---|---|
| Use 8-direction walk clips only when the character keeps facing one way while moving; with AutoRotate on, play the forward walk only. | 2026-11-08 | [[player-locomotion-blending-howto]] · [[movement-pack-v2-study-2026-11-08]] ->method |
| When cross-fading walk and run, start the incoming clip at the outgoing clip's foot phase, never at time 0, and scale playback only within 0.9-1.15x (1.25x at most). | 2026-10-29 | [[player-locomotion-blending-howto]] · [[animation-sprint-and-locomotion-blending]] ->preset |
| (+1 evidence for ANIM-74) Play walk, run and idle assets at Movement priority (idle at Idle), with every limb, hands and head included, keyed at every key pose. | 2026-10-29 | [[player-locomotion-blending-howto]] · [[animation-tutorial-digests]] ->+1 ANIM-74 |
| (+1 evidence for ANIM-78) An upper-body overlay clip keys every joint it should own (hands and head included) and no leg or pelvis joint, at Action2. | 2026-10-29 | [[player-locomotion-blending-howto]] · [[animation-partial-body-and-additive]] ->+1 ANIM-78 |
| For upper-body or additive layering, use the Animation Graph Mask and Add nodes before any Transform-offset workaround. | 2026-10-29 | [[player-locomotion-blending-howto]] · [[animation-partial-body-and-additive]] ->method |
| If Animation Graphs drive lobby locomotion, use only full-release nodes (Clip, Blend1D on a Number `Speed`, Over+Mask, Add); keep state machines and Luau expressions out of live builds. | 2026-10-29 | [[player-locomotion-blending-howto]] · [[animation-graphs-deep-dive]] ->method |

## Player movement

| Rule | Since | Details |
|---|---|---|
| (+1 evidence for ANIM-78) Remove leg tracks from player moves that play while walking (M1s, casts); unit clips keep their legs. | 2026-11-08 | player movement animation howto part 2 · [[tutorial-study-discrepancies-2026-11-08]] ->+1 ANIM-78 |
| Replace default Animate clips by setting `animateScript.<state>.<Child>.AnimationId` on every spawn, and load with `Animator:LoadAnimation`. | 2026-10-29 | player movement animation howto part 2 · [[animation-custom-animate-controller]] ->method |
| Smooth speed, yaw and camera with alpha = 1 - exp(-rate * dt) or a critically damped spring, never a fixed per-frame lerp (about 0.3 s to full speed, 0.15 s to stop). | 2026-10-29 | player movement animation howto part 2 · [[animation-game-feel-and-controls]] ->preset |
| Fire footsteps from uniquely named markers (FootL, FootR), connecting GetMarkerReachedSignal once per track. | 2026-10-29 | player movement animation howto part 2 · [[animation-sound-camera-sync]] ->method |

## Match units

| Rule | Since | Details |
|---|---|---|
| **PREFER** (provisional, research inference, untested): move bridge units by arc length along precomputed lane polylines with a fixed sideways offset. Smooth the lane tangent over about 1 stud at corners. Turn rate at most about 360 deg/s for infantry, slower for heavy units. Use PathfindingService only to route around a building. | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-npc-movement-sync]] ->method |
| **PREFER** (provisional, inference): decelerate over about 0.3 s before Attack, fade into Attack in 0.15 s, and set walk playback with AdjustSpeed(measured speed / referenceSpeed) clamped to 0.2-2.5. At any rate, planted feet still move under 0.01 stud (ANIM-135). | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-npc-movement-sync]] ->preset |
| **PREFER** (provisional, physics estimate): scale physical step and fall times by sqrt(height / 5.5) (a 14-stud giant is about 1.6x slower), then stylise with holds (a 0.6 s base cycle becomes 1.2-1.6 s). Camera shake: 1 event per stomp, never per step, offset under 0.3 stud at the match zoom, 0.15-0.3 s, decaying. | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-giants-golems-siege]] ->preset |
| **PREFER** (provisional, physics): heavier weapon swing time = light swing x sqrt(mass ratio) (3x mass gives about 1.7x time). | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-physics-of-weight]] ->preset + ->question |
| **PREFER** (provisional, estimate): flap rate falls with size (bat 8-10 Hz, minion 6-8 Hz, dragon 1-2 Hz, i.e. a 0.5-1 s cycle), with the downstroke faster than the upstroke. Test bat rates above 8 Hz at phone size first (blur). The ground shadow is offset and sized by altitude, never exactly under the body. | 2026-10-29 | [[walk-cycles-by-unit-type-howto-part-2]] · [[animation-flying-and-floating-units]] ->preset |

## Quadrupeds and mounts

| Rule | Since | Details |
|---|---|---|
| A galloping quadruped runs about 2 strides a second at 1.5-2 body lengths per stride, not a fast short cycle. | 2026-11-06 | alleycat attacks howto · [[golden-standard-restudy-2026-11-06]] ->preset |
| Key each quadruped gait in its own footfall order: walk 4-beat lateral (RH, RF, LH, LF), trot diagonal pairs, canter 3-beat with a lead, gallop 4-beat with suspension. | 2026-10-29 | [[centennial-animation-howto-part-2]] · [[animation-horse-gait-authoring]] ->method |
| **PREFER** (provisional, estimate): a horse rear-up bends the hind legs, holds 0.6-1.0 s (36-60 f) at the peak and lands front feet first. Turns lead with the head, then the spine lean, legs last. | 2026-10-29 | [[centennial-animation-howto-part-2]] · [[animation-horse-gait-authoring]] ->preset |
| Build horse, saddle and rider as one Motor6D tree; gait clips key only horse joints, and the rider's Action clip keys only rider joints. | 2026-10-29 | [[centennial-animation-howto-part-2]] · [[animation-mounted-hero-unit-design]] ->method |
| **PREFER** (provisional, proposal): four mount speed tiers (idle, walk, trot or canter, gallop) with playback within 0.75-1.25x per clip, the tier shown through dust, shadow stretch and body-bob amplitude rather than leg motion. | 2026-10-29 | [[centennial-animation-howto-part-2]] · [[animation-mounted-hero-unit-design]] ->preset |
| Use a rigid Motor6D chain when legs, head, ears and tail are separate meshes, and skinned bones only for a continuous body or long tail. | 2026-10-29 | [[centennial-animation-howto-part-2]] · [[animation-quadruped-rigging-blender]] ->method |
| Never pitch the Centennial Warhorse's Horse_Head up more than 0.05 rad; turn head tosses into a dip and a flick back up. | 2026-11-13 | [[centennial-animation-howto-part-2]] · idle audit ->method |

## Rejected by the research critic (2026-11-20)

- For a 4 studs/s walk, set playback rate = clamp(speed / 8, 0.6, 2.0) — a "Suggest" in the source that accepts half the foot slide, which breaks ANIM-135 (feet never slide, 2026-11-14); the rest of the row stays as a method rule. [[movement-pack-v2-study-2026-11-08]] (->question)
- Keep walks under Froude 0.5 (Fr = v^2 / (g l)) — split off the heavier-swing row: it cannot hold at WalkSpeed 16 (R15 at 16 studs/s is Fr about 2.65); ask whether it applies to match units only. [[animation-physics-of-weight]] (->question)

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- animation foot slide   state fighting: shared topics: locomotion, walkspeed, playback

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​