---
type: research
status: current
tags: [animation, body-mechanics, pass-4]
created: 2026-11-08
updated: 2026-12-08
sources: 1
---

> Agent report from the pass 4 body-mechanics study (2026-11-08). Synthesis and rules: [[body-mechanics-posing-study-2026-11-08]].

# Pass 4, share A1: unarmed fights, acrobatics, jumps, grapples (2026-11-08)

Videos: 0325141, 032551, 08181, 08182, 08281, jumpkick, kispykick, 032591, prac, valentines2, 03061, 10223, swingin.
Sources read: vault `anim-video-<id>` pages, the measured restudy pages where they exist, the master page (skimmed), and these frame images, looked at directly: `jk_a/jk_b` (every frame), `kk_B`, `kk_D`, `kk_m2_keys`, `c91_t1_flip`, `08182_crop_f0`, `032551_strip_0.00/1.60`, `08181_crop_f12`, `0325141_strip_3.40`, `10223_crop_f56`, `valentines2_strip_0.90/2.62`, `08281_strip_4.60`, `prac_strip_0.50/6.15`, `ap2_landing_zoom`, `swingin_crop_0.00_a`. No ffmpeg extraction was needed.

Conventions:
- Every clip in this share runs at 60 fps unless I say otherwise. Frame numbers are video frames (f), or Blender frames (B) where a restudy decoded the viewport counter. B frames are the true 60 fps animation frames.
- Root % = hip or head height as a percent of standing. Where I measured it myself from pixels, it is head-top-to-feet height against standing; those are estimates, ±5%.
- Rig: "R6-debug" means the direction-coded block rig in the Blender viewport (DEFORMATOR/DEFORMATICK). Every rig in this share is **R6 with rigid one-piece legs: there are no knees anywhere.** Every "crouch" below is done by dropping the root and tilting the whole leg blocks forward or back and out to the sides, so the feet stay planted.

**Page-mapping problem found:** the vault restudy linked to "prac" is `anim-restudy-animation-practice-2`. That is a **different video** (Animation-Practice-2, 30 fps, armoured brute vs Noob). `prac.mp4` is the JOGEORMATOR brawler vs keyboard-key noob clip (60 fps). I report both below because AP2's superhero landing is some of the best landing evidence in the set. Whoever owns the vault should check the cross-link.

---

## A. Per video

### jumpkick (R6-debug, Blender viewport, 76-frame loop; the restudy decoded B frames)
1. **Posing.** The poses read as five silhouettes in a row: coil ball (B6), then a tall diagonal line (B21), then a horizontal T with the leg as the bar (B31), then a full X (B36), then a compact crouched S on landing (B42), then an upright I with one forearm guarding (B54). The coil is at root 85% (my pixel check: the head drops about 15% between f10 and f18-27 in `jk_a`), with the torso pitched +35 and the back to the camera.
2. **Order of parts.**
   - Turn (B0-3): the whole body yaws as one block; no part leads.
   - Launch (B16-21): the root rises and the kick leg swings up at the same time. The standing leg stays straight and carries all the weight, and the body rises onto its toes (105%) before leaving the ground.
   - After contact (B33-36): the limbs fling out first, the torso rights itself second, and the arms gather last (B36-42).
   - Landing: the left arm reaches its guard at B45, about 4 f before the body finishes turning (B49). The right arm trails the root by about 3 f.
3. **Common poses.** Shared with the other spin kicks: compact ball → tall line → widest pose at the strike.
4. **Start.** A 3 f yaw pop of 60°, then the coil arrives in 3 f (B3-6). The low spin drifts for 10 f (B6-16), still crouched at 85%. **Total crouch before take-off: 13-16 f, at about 15% depth.** The push takes 5 f (B16-21).
5. **End.** The ratio is anticipation 16 : launch and tumble 13 : strike 2 : follow-through and fall 11 : recovery 27 f. The recovery is 36% of the loop.
6. **Legs.**
   - Air: one leg chambered up (+150), then straight out sideways (90). The other leg hangs bent (+40). Not a V.
   - The X spread (B33-36) is a 3-4 f flail **after** the contact. The legs then gather (B36-42, 6 f) before touchdown. In `jk_a` f46-49 you can see the legs coming back together under the body.
   - Landing (B42, video f50-57): the lowest point is on the touchdown frame, at 80%, with the torso +25 and the feet split 1 stud **front to back** (a stride, not a sideways V). The left leg is stretched back and the right leg is forward (+25/−25).
   - Rise from landing: 80 → 88 (B45) → 93 (B54) → 100% (B69). Each step is about half the last.
7. **Flow.** A constant-speed spin runs through the whole move. The contact is three keys in a row on the leg (B31-33) while the torso keeps rolling.
8. **Construction.** Turn-pop, coil, spin-drift, rise-and-chamber, tumble, 1 f strike, X, gather and fall, land in profile, a 4-5 f yaw back to face front, guard, settle.
**The old page is wrong** about "pop then hold": those holds are viewport stalls (the restudy already says this). Use the B frames.

### kispykick (R6, black clothes, Blender, 300 f combo; B frames)
1. **Posing.** Move 1 contact (B25): the leg is at +140 and the torso is rolled 65° away, making a wide V between the leg and the raised arm. Folds after strikes reach torso +70 to +80 with the root at 55-65%.
2. **Order of parts.**
   - Move 1 recovery: the leg drops first (B31-34) while the torso is still travelling the other way (they scissor past each other). The torso whips forward 6 f later. The hair lags the head by 3-4 f.
   - Move 2: the arm holds its aim for 6 f after landing while the root sinks under it, then the arm folds.
3. **Common poses.** Every strike ends in a forward fold that is as big as the strike.
4. **Start.**
   - Move 1: root 95 → 85% in 3 f (pop, B15-17), then 3 f of drift, then the knee chambers (B21-22) and the leg snaps out in 4 f.
   - Move 2 take-off (the hop at B52): the crouch is the previous move's recovery fold (65% at B37, rising to 85% at B44), then a 40° forward tilt and up. **The fold is reused as the jump crouch.**
   - Move 4 take-off: from the sweep at 55% (B145-149), then a 5 f rise-tumble, airborne from B155.
5. **End.** Every recovery is the next move's anticipation. The end of the loop is a 21 f crouched hold with crossed arms, then a 25 f rise.
6. **Legs (checked in `kk_B`, `kk_D`).**
   - Move 2 air: a floating guard 10 f with the legs hanging together, then a knee rise (4 f), then a **compact tuck ball at the apex** (B73-76), then a side kick (one leg horizontal, the other tucked at +60).
   - Move 2 landing: touches down at B81 at 95% and **sinks to 55% at B89 (8 f to the lowest point, a 40% drop)**, with the kicking leg planted wide in front (+45) and the other leg back (−20). It rises 55 → 80% over B89-103 (14 f).
   - Move 4 air (`kk_D` f760-770): an arm T with **the legs together and slightly staggered, one knee a little forward. No V.** Then the body goes vertical for the axe chamber (f775-776).
   - Move 4 landing: touches down f777 (B176). **Lowest by f780 (3 f)**, with the torso horizontal and one leg out sideways along the floor. It holds 10 f, rises in 6 f, then settles into a crouched guard at about 70-75% with the feet wide (an A stance on the ground).
7. **Flow.** The character travels about 4 studs per move. Each recovery carries it forward, and the hop is itself a recovery.
8. **Construction.** Each move is anticipation dip → strike → moving hold 5-6 f → fold (a second extreme) → ease-out rise straight into the next guard.
**The old page is wrong:** the "animated on twos" claim is a capture stall (the restudy confirms it).

### 08182 (R6-debug, freestyle acrobatics)
1. **Posing.**
   - Crouch extreme (f14): an inverted V, with the feet wide, the legs tilted forward 30 and out 20, and the torso +30.
   - Launch (f18): one diagonal line.
   - Air: a ball.
   - Headstand: a Y.
2. **Order of parts.**
   - Launch: the torso and hips unfold first. The legs trail straight in line with the body (−20) and leave the ground last. The arms throw up and back at the same time as the torso.
   - Exits: the legs move first (they are highest and heaviest), the torso 4-6 f later, the arms last.
4. **Start.** Pop f4-6 (3 f, the root drops and the arms swing forward-down), then drift f7-15 (9 f) to the deepest point. **Crouch depth: about 25-30%** (my pixels: head 95 → about 128 px on a body about 120 px tall; the restudy says root 70%). **Crouch total 12 f, push 5 f (f16-20).**
5. **End.** Recoveries come in four quarters of 8-16 f (exit, roll to a squat, rise, settle), then a 2 f pop to straight. The next crouch starts 2 f later.
6. **Legs.**
   - Air tuck (f21-47): **both legs forward 100°, together and parallel** (`08182_crop_f0` rows 2-3). Never split in the air.
   - Floor landings after rolls: **squat at 30-45%**, held 9 f, then a rise of 15-17 f.
   - The feet splay wide only in the grounded crouch.
7. **Flow.** Recovery and the next wind-up touch, with 2 f between them.

### 032551 (R6-debug, acrobatic routine, orbiting camera)
1. **Posing.** The wind-up crouch (f15-25) halves the silhouette: torso about 60° forward, head near hip height. The T on one leg is a single diagonal from the raised hand to the planted foot.
2. **Order of parts.** Spring-up f25-40: the hips rise first (f25-28), the legs straighten by f31, and the arm throws up at f34, about 3-6 f behind the hips. Every stand-up is led by the hips, with the shoulders and arms 2-3 f behind (f124-133, f553-561).
4. **Start.**
   - Crouch 1: f6-25 = **19 f**, to about 65-70% (my pixels: head top 68 → about 88 on a body 67 px tall).
   - Crouch 2 before the hop into the T: f147-170 = **23 f**.
   - The moves out of these crouches last 13-15 f.
5. **End.**
   - Snap down to a squat after the handstand: f114-124 (10 f) to about 60%. Then a short hold and a rise over f128-147 (19 f).
   - Long holds end with a 1 f pop (f367, f565).
6. **Legs.** The upside-down Y (f214-235) has the legs split about 70°. It is **a head-on-floor breakdance freeze, not an air pose.** The air phases (cartwheel, hop into T) keep the legs either stacked together (pike) or one planted and one kicked out.
7. **Flow.** Hold → snap at a 3:1 to 7:1 ratio. Anticipation is 19-23 f against actions of 5-15 f.

### 08181 (R6-debug, spinning lunge punch, fixed side camera)
1. **Posing.**
   - Wind-up: a "C" leaning away from the target, with the front foot lifted.
   - Lunge (f40): one diagonal from the back foot to the fist. The rear leg is straight behind at about 45°, the front leg tilted forward, and the stance about 2 studs long.
2. **Order of parts.** The body rotation leads. The arm reaches full extension on the last strike frames (f37-39). Most of the change happens in the first 2 of the 5 strike frames.
4. **Start.** Coil f12-20 (8 f), then a moving hold f21-34 (14 f) with the weight on the back leg. My pixels: head drop about 15% in the wind-up (`08181_crop_f12` row 2: legs in an inverted V, feet about 1.5 studs apart).
5. **End.** Hold the lunge 30 f (f40-69), step in 5 f, recoil lean back 8 f, settle into guard 13 f.
6. **Legs.** Weight moves back leg → front leg during the 5 f strike. The front foot plants **on** the contact frame.

### 032591 (R6-debug, two-rig brawl, 4 takes)
1. **Posing.**
   - Spin-hammer chamber f53: arm 135° overhead-back.
   - Kick contact: a horizontal bar, the torso rolled 90°.
   - Thrown A: about 160° inverted.
2. **Order of parts.**
   - Spin hammer: the yaw leads, 90° in 1 f. The arm drops beside B's head over the next 1-2 f. The sweep leg arrives last (f59).
   - Throw: B dips (root 80%) over 7 f before lifting. A's **torso tips back first** and his **legs follow 2 f later** at lift-off (f104 → f106).
   - Defender reaction ladder: head +1 f, torso +2, arm +2-3, legs +4-5. The arm returns at +10-13.
4. **Start.** Every big move starts with a dip: A's pre-twist (root 96%, feet spread 1.0 → 1.6 studs), B's throw dip (80%), and the kick coil (root 55%, held 13 f).
5. **End.** Unwind at half the strike speed (22 vs 45°/f), with a 45° overshoot and a 6 f settle. The defender settles before the attacker.
6. **Legs.**
   - Thrown A in the air (`c91_t1_flip` f106⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​