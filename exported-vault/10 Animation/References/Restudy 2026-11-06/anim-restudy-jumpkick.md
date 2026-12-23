---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-12
sources: 1
---

# jumpkick: restudy (2026-11-06)

Measured restudy (2026-11-06) of clip `jumpkick`: corrections and numbers on top of [[anim-video-jumpkick]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Clip: `<project folder>/jumpkick.mp4`, 2032x1080, 90 video frames at 60 fps, Blender viewport capture (DEFORMATICK watermark). Old page: `anim-video-jumpkick`. Scratch sheets: `restudy/img/jk_a.jpg`, `jk_b.jpg` (every frame, zoomed), `jk_keyposes.jpg`, `jk_counters.jpg` (Blender frame counter for every video frame).

## 1. Delta

**The old page's "pop then hold" rhythm is mostly a capture artefact.** The viewport shows Blender's frame counter, and it repeats and skips: video f13-15 are all Blender frame 3, f31-33 are all B21, f52-54 are all B42 (also doubles at B18, 24, 39, 46, 58, 60, 72, 76; skipped B2, 4, 17, 20, 22, 25, 43, 47, 59, 62, 73). The three "holds" the old page built its timing advice on are playback stalls. The real animation is a 76-frame loop at 60 fps (1.27 s) that moves on every frame. The counter turns yellow on frames where the Torso bone has a key, so the real key frames can be read off directly (section 5). The old page also missed: the landing is in **profile**, with a 4-frame turn to the front *after* landing; the rig is the direction-coded test rig. No duplicate of another clip in this set.

## 2. Beat table (true Blender frames B, 60 fps; 30 fps = half)

| Beat | B frames (60) | 30 fps | What happens |
|---|---|---|---|
| Idle (loop tail) | B69-76 | 4 f | Standing, facing camera, arms down |
| Anticipation pop 1: turn | B76→B3 | 1.5 f | Whole body yaws ~60° to its left in 3 f, no limb leads |
| Anticipation pop 2: coil | B3→B6 | 1.5 f | Snaps to back-to-camera coil: yaw ~180°, torso pitch +35°, root 85%, right arm thrown up |
| Anticipation drift: low spin | B6-16 | 5 f | Keeps spinning at constant speed (another ~90°), stays low, legs stride |
| Launch / chamber | B16-21 | 2.5 f | Rises into one tall diagonal line, right leg swung up ~150°, root ~105% |
| Tumble (airborne) | B21-29 | 4 f | Torso tips back to ~70° (underside shows at B24), body ~0.3 studs off the ground, rolling |
| Strike | B29→B31 | 1 f | Kick leg straightens out sideways |
| **Contact** | **B31-33** | 1 f | Keys on B31, B32, B33 in a row: the leg is held almost still while the torso rolls on |
| Follow-through: X spread | B33-36 | 1.5 f | All four limbs fling out, torso comes back near upright, back to camera |
| Fall and gather | B36-42 | 3 f | Arms come in, yaw continues, lands at B42 |
| Recovery 1: landing recoil | B42-45 | 1.5 f | Crouch 80%, torso pitch +25°, **left side to camera**, left arm across chest |
| Recovery 2: transition (turn) | B45-50 | 2.5 f | Yaws ~90° back to face front while rising to 88% |
| Recovery 3: guard | B50-58 | 4 f | Left arm guard across chest, right arm back, root 93% |
| Recovery 4: settle pop | B58-69 | 5.5 f | Arms drop, root to 100%; dense keys B64, 65, 66, 68, 69 make it a soft but stepped settle |
| End | B69-76 | 4 f | Idle |

Ratio: anticipation 16 f : launch and tumble 13 f : strike 2 f : follow-through and fall 11 f : **recovery 27 f** (36% of the loop).

## 3. Key poses as numbers

Conventions: root = pelvis height as % of standing. Torso pitch + = forward lean, yaw + = turn to its left, roll + = tilt to its right. Limb swing = degrees from hanging, forward +, backward −. Facing is relative to the camera (0° = facing camera).

| Pose (B) | Root | Torso P / Y / R | Right arm | Left arm | Right leg | Left leg | Head | Confidence |
|---|---|---|---|---|---|---|---|---|
| Anticipation extreme, coil (B6) | 85% | +35 / +180 / −15 | swing +150 (up over shoulder), side 20 | +30, tucked | swing +25, knee-bent stride out to the side | −15, carrying weight | down 20, turned with torso | medium |
| Chamber (B21) | 105% (toes) | −35 / +30 / −20 | hanging, +10 | out to the side 45 | **+150, kick leg pointing up past the head** | −5, straight, all the weight | tilted back 15 | medium |
| Contact (B31) | ~110% (airborne 0.3 stud) | −20 / +170 / −60 (rolled away from the kick) | side raise ~110, up and out | down along the body | **side raise 90, straight, horizontal, foot pointing camera-right** | +40, hanging and bent | follows the torso | low-medium |
| Follow-through, X (B36) | ~105% | 0 / +190 / +10 | side raise 90 | side raise 80 | −10, straight down | +60, knee up behind | upright | medium |
| Mid-recovery, landing (B42) | 80% | +25 / +270 (left side to camera) / 0 | −20, back | +60 forward, 30 inward, across the chest | +25 forward | −25 back; stance 1 stud front to back | down 10 | medium |
| Recovery end, guard (B54) | 93% | +5 / +20 / 0 | −20, slight side 15 | +60 forward, 30 inward (guard) | 0 | 0, feet 0.6 stud apart | level | medium |

Line of action and silhouette: B6 a ball (curled C); B21 one tall diagonal line; B31 a horizontal T with the leg as the bar; B36 a full X; B42 a compact crouched S; B54 an upright I with one arm across. Weight: on the left foot from B6 to takeoff and again from B42; both feet from B50.

## 4. Recovery quality

- **What moves first:** after contact the limbs leave first (X spread B33-36) while the torso rights itself. The torso only catches up and the arms only gather once the feet are coming down (B36-42).
- **Landing sideways, then turning:** it lands in profile (yaw 270°) and spends 4-5 frames yawing back to the front while rising. That turn *is* the transition, so the recovery has its own small move instead of a plain rise.
- **Overlap:** the left arm reaches its guard (B45) about 4 frames before the body finishes turning (B49), and the right arm trails the root rise by about 3 frames.
- **Weight catch:** root 80% on landing, then 88%, 93%, 100%. Each step is smaller (roughly halves), which is an ease-out made of keys.
- **End stance and guard:** square to the camera, feet 0.6 stud apart, left forearm block across the chest for about 8 f, then arms down. It returns to idle and does not chain.
- **Why it looks good:** the recovery is 13 times longer than the strike, it has a direction change of its own (the turn), and there is one clear guard pose before idle, so the character looks in control after an impossible move.

## 5. Keyframe recipe (60 fps, R6; root = HumanoidRootPart offset)

| Frame | Part | Rotation (deg: pitch, yaw, roll) | Slide | Interp |
|---|---|---|---|---|
| 0 | all | idle (0,0,0), limbs 0 | — | constant |
| 3 | Root | (0, +60, 0) | — | linear |
| 6 | Root | (+35, +180, −15) | down 0.75 stud | linear |
| 6 | R arm / L arm | +150 side 20 / +30 | — | constant (snap) |
| 6 | R leg / L leg | +25 / −15 | R leg block slides 0.2 out | linear |
| 16 | Root | (+30, +270, −10) | down 0.75 | linear (constant-speed spin) |
| 21 | Root | (−35, +390, −20) | up 0.25 | ease out |
| 21 | R leg | +150 | — | ease out |
| 21 | L arm | side 45 | — | linear |
| 27 | Root | (−70, +420, −40) | up 0.5 | linear |
| 31 | Root | (−20, +530, −60) | up 0.5 | linear |
| 31 | R leg | side raise 90, straight | slide 0.2 out | constant (snap) |
| 31 | R arm | side 110 | — | constant |
| 33 | R leg | side 88 (moving hold) | — | linear |
| 36 | Root | (0, +550, +10) | up 0.4 | linear |
| 36 | R arm / L arm | side 90 / side 80 | — | linear |
| 36 | R leg / L leg | −10 / +60 | — | linear |
| 42 | Root | (+25, +630, 0) | down 1.0 (crouch 80%) | ease in (fall), constant on landing |
| 42 | L arm / R arm | +60 in 30 / −20 | — | linear |
| 42 | R leg / L leg | +25 / −25 | — | linear |
| 45 | Root | (+20, +660, 0) | down 0.9 | ease out |
| 49 | Root | (+8, +710, 0) i.e. 710 = 360+350 (facing camera −10) | down 0.6 | ease out |
| 54 | Root | (+5, +740, 0) | down 0.35 | ease out |
| 54 | L arm / R arm | +60 in 30 / −20 side 15 | — | ease out |
| 58 | L arm | +45 in 20 | — | ease in-out |
| 64 | L arm / R arm | +15 / −5 | — | ease out |
| 69 | all | idle; Root (0, +720 = 0, 0), height 0 | — | ease out |
| 76 | all | idle hold | — | constant |

Keep the keys dense from 31 to 45 (every 1-3 frames), as in the source. Interpolate yaw as a continuous angle so the rig spins the long way.

## 6. VFX

None (viewport capture).

## 7. Camera

Single static shot, front three-quarter from slightly above, about 35 mm feel, with the whole body in frame (the character is about 1/4 of the frame height). No cuts.

## 8. Copy value

- **Land in profile, then turn to face.** A recovery that contains its own 4-5 frame yaw back to the enemy reads as skill and gives the end of the move a second, smaller beat.
- **Consecutive keys on the contact (B31, 32, 33) inside a constant-speed spin:** the leg locks while everything else keeps turning, so the hit reads without a real hold.
- **The rig is the direction-coded test rig** (red FRONT, blue BACK, green R, yellow L, orange DOWN, white head/top), so it can be pose-tracked by computer. The Blender frame counter (yellow on Torso keys) gives exact key timing.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-kispykick]]: shared topics: b31, restudy, b21
- [[anim-restudy-1004]]: shared topics: restudy, recovery, tumble
- [[pass4-a1-fights-acrobatics]]: shared topics: jumpkick, b31, b36
- [[anim-restudy-03257]]: shared topics: restudy, yaws, recovery
- [[anim-restudy-08182]]: shared topics: restudy, recovery, delta
- [[anim-restudy-0325141]]: shared topics: restudy, recovery, yaw
- [[anim-restudy-10223]]: shared topics: restudy, recovery, delta
- [[anim-restudy-032591]]: shared topics: restudy, yaw, yaws

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​