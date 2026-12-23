---
type: research
status: current
tags: [animation, body-mechanics, pass-4]
created: 2026-11-08
updated: 2026-12-13
sources: 1
---

> Agent report from the pass 4 body-mechanics study (2026-11-08). Synthesis and rules: [[body-mechanics-posing-study-2026-11-08]].

# Pass 4, share A3 ("the rest"): posing and body-mechanics study, 23 videos (2026-11-08)

Read-only study. Sources: the vault pages `anim-video-<id>` and `anim-restudy-<id>`, the existing sheets in `anim_study`, and new frame tiles I cut with ffmpeg (`-threads 1`, small sizes) into `scratchpad/p4/` (walk0503.jpg, flip0708.jpg, drop0829.jpg, c08303.jpg and the others named below). All frame numbers are at the source fps. Every clip in this share is 60 fps unless noted, so frames = our 60 fps frames directly (30 fps = half). Angles are by-eye estimates. "Est." marks an estimate where I could not count.

Rig key: **R6 rigid** = one-piece arms and legs, no elbows or knees. A "crouch" on these rigs is root dropped + legs pitched forward/back (or spread sideways when standing) + torso pitched. "Deformator" in a watermark is the author's brand (DEFORMATOR / JOGGORMATOR), not a bendy rig: every Deformator clip I opened uses rigid R6 blocks.

---

## A. Per-video blocks

### 03254 (Deformator emote, raw Blender then in-game; R6 rigid; 60 fps, 444 f)
1. **Posing.** Two cheats only: torso yaw up to about 270 deg on locked legs (raw half, f8-16), and in-game the **whole body tilts 45-50 deg as one rigid pole pivoting at the feet** (f304-313), legs straight, no foot adjustment. Arms are the only free parts: crossed, then Y, then flung sideways.
2. **Order.** Arms first: at f300-301 the arms rise and fold to the chest **2 f before** the body starts to tip (f302). Torso/whole-body next. Head rides with the torso (no separate lead). In the raw whip the arms break out at f4, torso starts f8 (arms lead by 4 f) and the arms arrive last (f17-19 wrap).
3. **Common poses.** Lean = straight pole, arms out to the downhill side as a counterweight (f313-325).
4. **Start.** Counter-lean 4 f (f300-303), about 15 deg the opposite way, about 1/3 of the move size.
5. **End.** The left lean (f304-312, 9 f) ends with a **1-frame side switch** (f312 -> f313), then a 13 f moving hold with arms flapping 1-2 px, then 8 f swinging back over the top through upright. No settle into idle within this clip; the loop just continues.
6. **Legs.** Feet never leave the ground; legs never bend. Weight is never shifted, which is fine only because it is an emote.
7. **Flow.** Each beat's end pose is the next beat's start; hold lengths 4, 9, 15, 3, 8 f (irregular).
8. **Construction.** counter (4) -> tip (9) -> 1 f switch -> moving hold (13) -> swing back (8). Arms lead every stage by 2-4 f.
Old page: correct. It misses the 2 f arm lead before the tip (seen in strip f294-333).

### 03257 (Deformator flail emote; R6 rigid; 60 fps, 371 f; camera orbits)
The restudy page is accurate; I checked the key sheet.
1. **Posing.** Fold-over (f60): torso pitched +70, an arm swung over the head to +200, hooked C line. Lunge (f190): standing leg straight under, other leg **side-raised 75 deg flat along the floor** (a ground split; the only sideways leg spread, and it is on the ground, not in the air), torso rolled 30 deg toward the standing leg, opposite arm up as a counterweight.
2. **Order.** Recovery B: torso un-pitches first (linear 12 f, then a 4 f pop), **arm trails 13 f** (torso done f328, arm done f341). Recovery A (from the lunge): extremity first, the side leg slides in at constant speed for 16 f, then the feet gather and the body yaws (7 f), then the arms snap to the sides in 2 f.
3. **Common.** "Zero pose" (dead straight, arms at the sides) between wild poses (f118-123, 6 f).
4. **Start.** Sink-and-twist 16 f with ease-in (f14-29) before the first arm rise: the longest wind-up in the clip.
5. **End.** Rise (12 f linear) -> pop (4 f) -> arm settle (11 f) -> tail (5 f) -> **dead hold 26 f** (f345-370, motion 0).
6. **Legs.** Feet stay planted except the lunge; weight goes from two feet to one as the leg slides out, then back to two as it slides home.
7. **Flow.** Holds are **U-shaped**: speed drops to near 0 mid-hold, then rises before the next move (f62-105: 2.9 -> 0.3 -> 2.6).
8. **Construction.** Two return-to-neutral recipes: after lunges/splits, extremity -> core -> snap; after bows/folds, core -> trailing arm.

### 0503-1 (cinematic cutscene in Roblox Studio; R6 with accessories; 60 fps, 1389 f)
1. **Posing.** Close shots only; the head and one forearm carry the acting. Signature guard: forearm across the mouth, sword vertical beside the head (f756, f1322, f1332).
2. **Order.** Dodge (f1285-1322): head and shoulders lead, body 3-4 f later, hair another 3 f, hair overshoots on the turn.
3. **Common.** Both sword swings are **never drawn**: a 3 f screen wipe replaces each swing (f740-742, f782-784); the arrival pose is shown in full.
4. **Start.** Draw: reach 12 f (Quad Out), then a 16 f moving hold while the sword slides out, then the hidden 3 f swing.
5. **End.** Recovery returns to the signature guard every time; dodge recovery 17 f (recoil 7, turn 5, pop 5) then a 67 f end hold.
6. **Legs (locomotion).** The leg-only walk shot (f857-935, my tile `walk0503.jpg`, every 3 f): **one heavy step takes about 50 f**. The rear leg starts lifting at about f878, swings forward and pitches up to about 45-50 deg at f902-911 while the planted leg pitches back about 20 deg, then the foot comes down flat at about f926-932. The step is slow and eased; the body's weight stays over the planted leg until the swinging foot is down. It is a cinematic "boss walk", not a game walk.
7. **Flow.** Draw recovers into the guard; the guard is the wind-up for swing 2.
8. **Construction.** reach -> pull (moving hold) -> hidden swing (3 f) -> arrival -> 7 f follow-through -> 8 f to guard -> 18 f guard hold.

### 0708-7 (long cinematic duel; R6 with accessories; 60 fps, 166 s)
1. **Posing.** Chain fighter: low wide crouch, throwing arm high and behind; the chain carries the line of action, the body barely moves. Swordsman dodge: head below the shoulders, torso pitched 45 deg.
2. **Order.** On the chain whip, the body coils first and the weapon travels 10x the body length while the body holds.
3. **Common.** Counter slash (f4044-4065): the duck **is** the wind-up (15 f), the strike is 1 f behind a screen-size crescent smear, then a low wide stance held 20 f.
4. **Start.** Wind-ups 15-16 f before 1-3 f strikes (ratio about 5:1 or more).
5. **End.** The flip-over landing slides into a low crouch held about 40 f (f6318-6348).
6. **Legs (jump/flip, my tile `flip0708.jpg`, f6258-6386 every 2 f).** The plague fighter starts crouched low over the kneeling swordsman (f6258-6266), **rises to a straight standing push for about 6 f (f6266-6272)**, then pitches forward over the top: the body inverts with the **legs held together** and slightly folded (f6276-6290), arcs over and exits frame right, lands on the blades and slides into a crouch. No V split at any point. Air time about 15 f inverted.
7. **Flow.** Shots chain on cuts; the 1 f insert close-up on contact (f3917) is the "impact frame" made of the real model.
8. **Construction.** Weapon travels, body holds; one red accent per hit; 5 f blackout -> 2 f negative white -> 3 f shards -> 11 f dissolve for the close punch.

### 0727 (two-fighter cutscene, Roblox in-engine; R6 with accessories; 60 fps, 3402 f)
I checked `0727_strip_47.30.jpg` (every frame f2838-2876) and `0727_pose_landing.jpg`.
1. **Posing.** Fall: arms in a wide V above (side raise 120-135), **legs together**, slight backward lean (f2838-2843). Guard after landing: wide stride front/back (front leg +25, back leg -25, 1.5 leg widths), both fists forward, front-weighted: a wedge pointing at the enemy (f2868).
2. **Order on landing.** Arms move first: they leave the V before the root dips (f2845 vs f2847). Then hips (dip), then head, then hair (+3 f).
3. **Common landing pose.** Touchdown with legs straight and together; at f2847-2850 **one leg swings forward about 30 deg while the other stays under the body** (a scissor, the R6 version of a knee bend), arms cross into an X.
4. **Start.** The air grapple (38 f) is the anticipation; the slam contact is off-screen.
5. **End.** Recovery 29 f: recoil 6 (arms V -> X, root to 95%), transition 14 (dip to 85% with torso pitch +40 and yaw 45, then rise), pop 3 (arms punch forward, 5 deg overshoot), moving hold 5, then straight into a dash. **No return to idle mid-fight.**
6. **Legs.** The landing absorb is only a 15% root dip, sold by a 40 deg forward torso pitch and a turn; the legs scissor fore/aft rather than bending. Lowest point at f2856, 11 f after touchdown.
7. **Flow.** Landing -> guard -> dash: the guard is the next move's wind-up (5 f hold only).
8. **Construction.** Impact stack longer than the swing (11 f travel, 1 f contact, 15 f stack, 6 f follow). Outro: power returns to the hand, cut on the drop into a kneel, 117 f still kneel.
Old page error: "on twos" is wrong (restudy confirmed on ones).

### 0829 (bow acrobatics, Blender; R6 rigid; 60 fps, 402 f, loops)
I cut `drop0829.jpg` (f300-401 every 3 f, cropped).
1. **Posing.** Start crouch (f0-35): about 40-60% height, torso folded flat, head tucked. Guard (f96-195): **legs spread sideways in a wide horse stance** (about 25-30 deg each from vertical) with the bow low across the feet. Hang (f333-360): one long diagonal I-line, legs together, bow overhead horizontal.
2. **Order.** Spin flurry: shoulders lead the hips by about 2 f each turn; the bow tip lags the hands.
3. **Common.** Every airborne phase is **tucked (ball) or straight (I-line)**; never legs apart sideways in the air.
4. **Start.** f0-35 crouch rising slowly and decelerating to near zero (motion 2 -> 0.3 over f27-35), then **f36: a 1-frame pop** to fully upright: the jump take-off. Crouch 36 f : pop 1 f.
5. **End / landing (C).** In the tile: f300-324 tucked ball spinning in the air; f327-333 unfolds to the I-line; hang f333-360 (moving hold, about 27 f); **drop f360 -> ground f363, deepest crouch already at f366** (about 3-6 f from hang to the lowest point; root about 40% height, the body a compact ball, legs folded under). Then the crouch holds and shifts a little for 35 f (f366-401) with an eased settle back into the start crouch, which closes the loop.
6. **Legs.** Crouch before take-off: deep (root about 50%), long (36 f). In the air: tucked ball or legs together. Landing: the body arrives in its deepest squash within 3-6 f of touching; no stiff-legged touchdown is ever shown.
7. **Flow.** Burst (50-90 f) -> long calm guard (100 f) -> burst. The guard moves in stepped micro-motion (1 f moves, 4-10 f still).
8. **Construction (high hang slam).** rising spin 49 f (tucked) -> unfold 6 f -> hang 27-31 f (I-line) -> drop 3-6 f -> lowest crouch -> 35 f settle.

### 08301 (BowRig ice ultimate, **Roblox Studio** (restudy correction); plain white R6; 60 fps, 455 f)
I checked `p08301_a.jpg` (f0-62) and `p08301_land.jpg`.
1. **Posing.** Launch crouch (f9): legs spread in an A, root about 75%, torso pitched 30-40 deg forward, bow arm down. Rise (f20-23): stands tall, glowing feet, legs still in a wide A on the ground. Air spin (f36-46): **legs tucked and split front/back**, body tilted 20 deg. Dive plank (f309-331): straight 30 deg diagonal, legs together, bow arm overhead.
2. **Order.** Landing recovery: the near arm swings down and plants by f341, **2-4 f before** the torso starts rising (f343); far arm and bow trail the torso by about 3 f; far leg slides back as the torso rises.
3. **Common.** Same plank-then-slam grammar as 0829 C and the dive in 1004: a straight, legs-together line in the air before every slam.
4. **Start.** Move A has **no anticipation**: idle (9 f hold) -> crouch in 1 f (f8 -> f9). The 2 f crouch hold is the wind-up for the turn and shot.
5. **End.** Contact f332 hidden under 6 f of white flash and spike ⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​