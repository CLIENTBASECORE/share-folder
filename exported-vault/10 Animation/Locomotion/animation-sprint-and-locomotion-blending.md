---
status: research
type: research
tags: [research, animation, locomotion-blending]
created: 2026-10-29
updated: 2026-12-19
team: Roblox animation
sources: 24
---

# Sprint and locomotion blending (idle, walk, run, sprint, start/stop, turns)

This note goes deeper than [[animation-walk-run-cycles]] (cycle authoring) and [[animation-priorities-layering]] (track priority rules). It covers how the transitions between states make a sprint feel heavy, how to keep feet from popping when blending, and what Roblox-specific input, replication and camera issues get in the way.

## Key rules (TL;DR)
- A sprint reads as powerful mostly through the **transitions and the body**, not the loop alone: a committed forward lean (roughly 15 to 30 degrees in the sources found), a longer stride, a strong arm pump, and a delayed, eased acceleration.
- Use **separate acceleration and deceleration timings**. Deceleration is usually faster, so the character does not glide past where it should stop. Tune the two rates independently.
- Give start and stop their own clips (walk start, run start, sprint start, stop, and a skid or plant stop). Choose the stop variant by which foot is forward when movement ends.
- When blending walk to run, **match foot-plant phase**, not just time. Put a footplant marker on each foot-contact frame in every clip, then either sync by marker or scale playback so the contacts land together. Unsynced phases are the usual cause of leg popping or foot sliding.
- Keep idle, walk, run and sprint as **one locomotion set driven by speed**, with a short fade (about 0.15 to 0.3 s is a common starting range, to be tested in Studio). Do not stack several separate "on/off" tracks.
- Scale playback speed only within a narrow band (for example 0.9 to 1.15). Beyond that, stride length and foot slide look wrong; use a different clip instead.
- Turns and strafes need their own clips (turn-in-place, pivot, strafe left/right/back). Do not rely on a forward run to fake a sideways move.
- Read the sprint **input** on the client (ContextActionService bound to Shift), but treat the sprint speed as a **server-side setting** (an attribute or RemoteEvent) if the game needs fairness. Do not rely on a client WalkSpeed for competitive state.
- Avoid rapid repeated WalkSpeed toggles. Ramp with TweenService or a per-frame lerp instead.
- Fire footstep and dust effects from **animation marker events**, not from a timer, so they stay in sync with the feet.
- Verify on phone-sized screens with touch: a sprint button needs a clear, reachable position and a readable label.

## Details

### 1. What makes a sprint feel powerful
Community animation sources describe a sprint as the top exertion state of a run: a noticeably forward torso, a strong arm pump, and a wider stride, used for burst speed ([MoCap Online, run cycle guide](https://mocaponline.com/blogs/mocap-news/run-cycle-animation)). The same guide suggests directional coverage (forward, angled, strafe, backward) so the blend space does not snap. Note that the exact lean angle is a rule of thumb from one source, not a measured standard.

Game-feel levers that the sources point to, in order of impact:
- **Acceleration curve.** A delayed ramp into full sprint (the character lags behind desired speed) makes the sprint look earned. Gameanim.com argues that inertia creates a gap between actual and desired speed, which gives room for start and turn animations, and that acceleration and deceleration should be tuned separately ([gameanim.com](https://www.gameanim.com/?p=117)).
- **Body lean that tracks speed or turn rate.** Blend a lean clip by turn rate rather than tilting the rig in code. Authored leans keep the animator in control of pivot and weight. A procedural lean is an alternative: the Vulkan tutorial derives lean from velocity and turn radius, roughly an arctangent of v squared over (r times g), applied to spine joints ([Vulkan tutorial, physics-driven lean](https://docs.vulkan.org/tutorial/latest/Advanced_glTF/Procedural_Animation_IK/06_physics_driven_lean.html)). That is a physics model; for blocky, stylised characters an authored lean is usually easier to art-direct.
- **Camera FOV.** A common Roblox pattern tweens `Camera.FieldOfView` up on sprint and back down on release (see section 6).
- **Dust and footstep feedback.** Dust puffs at each foot plant and a footstep sound at the same frames sell the weight. Sprint dust should appear only when the character is actually moving fast.
- **Head bob and arm swing amplitude.** Increase the arm swing and torso bob for sprint; keep the head steady so the character does not look nervous.

### 2. Blending idle, walk and run
**Roblox model.** The stock Animate script switches between idle, walk, run and jump clips by speed threshold, using weight and fade on `AnimationTrack`. Roblox's documentation describes replacing the default clips through a server script that sets the `AnimationId` of each slot (run, walk, idle with Animation1 and Animation2, jump) ([Roblox Creator Docs, Use animations](https://create.roblox.com/docs/animation/using)). It does not expose a true multi-clip blend tree.

**Two options:**
- **Weight crossfade (Roblox-native).** Play idle, walk and run at once, then change each track's weight with `AdjustWeight(weight, fadeTime)` based on the humanoid's speed. A DevForum reply suggests this approach and recommends putting the blending code in a separate LocalScript under StarterCharacterScripts, leaving the default Animate script unchanged ([DevForum, walk/idle transition thread](https://devforum.roblox.com/t/anyone-know-how-to-make-this/4300031)). Weight changes are not instant: `WeightCurrent` moves toward `WeightTarget` over the given `fadeTime` ([Roblox AnimationTrack reference](https://create.roblox.com/docs/en-us/reference/engine/classes/AnimationTrack)).
- **Speed-driven blend (engine-style).** A 1D blend over speed, which Unity and Godot use natively. Unity's Animancer examples blend idle, walk and run from one speed parameter through a Blend Tree or Mixer, and recommend time sync only on locomotion clips, not idle ([Animancer, linear blending example](https://kybernetik.com.au/animancer/docs/examples/locomotion/linear-blending/)). Roblox has no built-in blend tree in the sources found, so you must build the equivalent with weights.

**Weight rules to respect.** Higher priority overrides lower on the same joint. Equal priority tracks mix by weight. A track's weight at 0 makes it invisible ([Roblox AnimationPriority reference](https://create.roblox.com/docs/reference/engine/enums/AnimationPriority.md); [AnimationTrack reference](https://create.roblox.com/docs/en-us/reference/engine/classes/AnimationTrack)). For a locomotion set, keep all locomotion tracks at the same priority (Movement tier in the priority note) and drive them by weight, so they do not fight each other.

**Practical recipe for the lobby:**
1. Speed `s` from `Humanoid.MoveDirection` times velocity magnitude, or from `HumanoidRootPart.AssemblyLinearVelocity` (horizontal only).
2. Map speed to weights: idle at 0, walk at 16 (`WalkSpeed`), run/sprint at 24. Use a linear ramp between each pair, not hard thresholds.
3. Call `AdjustWeight` only when the target weight changes meaningfully, to avoid a fade restart every frame.
4. Use `AdjustSpeed` on the walk and sprint tracks only within a small band (section 5).

### 3. Matching foot phase so legs do not pop
The classic failure is blending a walk and a run whose foot contacts happen at different times. The character's legs jump when the weights shift.

**Methods found:**
- **Sync markers.** Unreal's sync markers align playback between marked points on each clip. Each foot contact gets a marker, for example `LeftPlant` and `RightPlant`, and every related clip shares the same sync group ([Unreal sync groups docs](https://docs.unrealengine.com/4.27/AnimatingObjects/SkeletalMeshAnimation/SyncGroups); [Unreal sync groups, UE5](https://dev.epicgames.com/documentation/unreal-engine/animation-sync-groups-in-unreal-engine); [forum thread on sync markers](https://gamedev.net/forums/topic/663215-synchronising-animations-within-a-blend-tree/)). Unreal's sync groups also scale the lengths of grouped clips to the leader (highest weight), which keeps phases aligned.
- **Normalized-time alignment.** Unity's manual says blended clips must have matching movements at the same normalized time. A run cycle can be faster in real time while its footfalls still land at the same points in normalized time ([Unity manual, blend trees](https://docs.unity3d.com/400/Documentation/Manual/AnimationBlendTrees.html)).
- **Stance-based matching.** One developer pre-analyses each clip into stances (land, strike, lift, flight) and matches the same progress within the same stance for the same leg ([Unreal forum, start/stop walking thread](https://forums.unrealengine.com/t/animation-transition-start-and-stop-walking/423000)).

**Roblox translation.** Roblox does not expose sync groups, so do it manually:
- Author the walk and run with the same number of foot contacts per loop where possible (walk and run as a 2-step cycle each), so one cycle maps to one cycle.
- Put a `FootStep` keyframe marker (or `LeftPlant` / `RightPlant`) on each foot-contact frame in the Animation Editor. Markers can only be authored in the editor, not added to an existing animation by script ([Roblox Creator Docs, animation events](https://create.roblox.com/docs/animation/events)).
- When you blend, compute the phase of the current walk or run from `TimePosition` relative to the last marker, and set the other track's `TimePosition` to the same fraction of its cycle when you switch. That is a scripted version of sync markers. It is untested here, so verify it in Studio.
- Scale `AdjustSpeed` on the incoming track so its cycle length equals the outgoing track's cycle length during the fade, then restore it. Roblox's `AnimationTrack:AdjustSpeed` is documented as a multiplier, where 1.0 is default ([AdjustSpeed reference](https://create.roblox.com/docs/reference/engine/classes/AnimationTrack/AdjustSpeed)).

### 4. Start and stop animations
- **Start clips.** A walk start and run start (and a sprint start with a longer lean-in) give the input a visible response. Unreal-style locomotion sets typically include start, stop and 90 and 180 degree turns in place. A mocap guide estimates a thorough third-person set at 40 to 80 clips covering states and variants ([MoCap Online, locomotion design guide](https://mocaponline.com/blogs/mocap-news/locomotion-system-design-guide)). For a small lobby with 16 and 24 speeds, a realistic minimum is: idle, walk, sprint, walk-start, sprint-start, stop (two variants: left-foot forward and right-foot forward), turn-in-place (left, right), and a strafe pair.
- **Stop variants by foot.** Choose the stop clip by which foot is forward when movement ends. The Hammerhead Dynamic Locomotion asset on Fab uses this approach, with start and stop transitions per speed and lean left and right variants ([Fab listing, Dynamic Locomotion](https://www.fab.com/listings/b532e0fe-b769-45ae-b587-82315ba4b2c8?lang=fr)). Note this is a commercial asset; the principle is the part to reuse.
- **Skid.** A skid (a short plant-and-slide on hard stops) reads well for a heavy character. Trigger it when deceleration is above a threshold, and keep it short (a fraction of a second). No skid-specific Roblox source was found; treat the threshold as a tuning value.
- **Roblox pitfall.** Because the stock Animate script switches by a speed threshold, a stop clip has to be triggered by a clear state change (speed below a small epsilon for a short time), not by a single frame of zero. One DevForum note says a velocity dropping to zero can cause an idle flicker ([DevForum, R15 run/walk threshold thread](https://devforum.roblox.com/t/r15-strafing-runwalk-threshold-change/3020381)). Add hysteresis: enter a state at speed X and leave it at a slightly differ⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​