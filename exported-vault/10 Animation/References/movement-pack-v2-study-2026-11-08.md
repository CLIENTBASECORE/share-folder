---
type: analysis
status: research
tags: [animation, r6, study, movement-pack-v2, locomotion]
created: 2026-11-08
updated: 2026-12-07
sources: 1
---

# Movement pack v2: measured study of all 40 clips (2026-11-08)

**Summary.** The creator previewed the paid BuiltByBit "movement pack v2" (40 R6 clips) and loved most of it (the feedback log, 2026-11-08). This page measures every clip from the lossless export, limb by limb, and explains how and why it works and how to rebuild the style. The five things that matter most:

1. **The limbs slide as blocks, all the time.** Every clip moves the Motor6D *position*, not only the rotation. In Walk 2 the swing leg rises 0.42 studs and slides 0.63 studs forward as a block, and the planted leg rises 0.33 into the torso while the body sinks. That is how a kneeless R6 leg lifts a foot, plants it and keeps it planted. Our walks either had no lift (hyb5 "train wreck") or shortened the standing leg so it read as a squat (v3).
2. **The torso turns, the head cancels it.** Walk 2 turns the chest ±12.7° against the legs, and the head turns ±12.65° the other way, so the face never moves. The top half reads as alive without the "Lego figure" body sway we were rejected for. Roll stays under ±1.4° and side sway is zero.
3. **Small numbers, right timing.** Walk 2 arms swing only ±18° (relative to the torso), the bob is only 0.10 studs, and the lean is 5 to 10°. What sells it is phase: arms 4 frames behind the legs, the torso twist peaking on the contact frame, the low point 10 frames after contact, the high point 3 frames after passing, and the head nodding at double rate.
4. **Everything is a designed chain.** Idle_1 starts and ends on the Idle pose to 0.1°; Jump ends on Falling; Light and Medium landings start on Falling and end on the Idle pose; Slide in, loop and out meet to 0.1°; Idle to Climb ends on Climb. Right clips are exact mirrors of Left clips, and Walk 2's second step is an exact mirror of its first.
5. **Drama comes from the torso and head, not from limb size.** Run 1 reads as more dramatic than Run 2 because it leans 55° (Run 2: 38°), bobs twice as much (0.32 vs 0.18 studs), rolls 2.5 times as much, tilts the head back 41° to keep the eyes forward (Run 2: 23°), and loops two different strides so it never repeats exactly. Landing weight scales the same way: Light drops 0.35 studs in 19 frames, Medium 0.82 in 54, Heavy 1.77 in 111 with a full fold to a kneel.

Related: [[stylised-snappy-animation-study-2026-11-05]] (attack style), [[animation-whole-body-rules-2026-11-08]], [[r6-range-of-motion-formula]], [[r6-leg-posing-study-2026-11-08]], [[idle-loops-howto]], [[player-walk-v17-howto]], [[player-walk-run-v6-howto]], [[cycles-walk-a-hyb5-failure-analysis-2026-11-08]], [[cycles-walk-a-g10-discrepancy-analysis-2026-11-08]], player movement animation howto, [[stylised-run-howto]]. Other pack studies run in parallel in this folder.

## 1. Source, method and how to read the numbers

**Source.** `movement_pack_v2` (export of `original_movement_pack_v2.rbxm`; `index.json` lists the clips). It is a paid product: study only unless licensed (the feedback log, 2026-11-08).

**What the data is.** Every clip is baked: one keyframe every frame at 60 fps, every joint keyed on every frame, every pose "Linear". So the authored keys and curve shapes are not in the file. Section 3 rebuilds the smallest key set that reproduces each clip. Keyframes named `StepL` / `StepR` mark foot contacts (left or right foot touching down); the prone crawl uses `HandL`, `HandR`, `LegL`, `LegR`.

**Scripts** (all in `movement_pack_v2`, run with Blender's bundled Python, `-I`, single thread):
- `r6fk.py`: R6 forward kinematics with the real R6 Motor6D C0/C1 values (RootJoint, Neck, shoulders, hips), the readable channels, foot and hand positions.
- `analyze.py`: one CSV per clip in `csv/` (every frame, every channel, plus the raw joint-space Euler and torso offset) and `summary.json` (ranges, peak frames, harmonics, seams, joint speeds).
- `gait2.py` → `gait2.json` (planted phases, foot speed, direction), `contact.py` → `contacts.json` (marker to toe-off), `bounds.py` → `bounds.json` (chain boundaries), `relate.py` (mirror and reverse tests), `slidetab.py` and `extra.py` (limb block slides), `keyreduce.py` → `keys_tol*.json` (minimum keys), `build_page.py` (writes the tables on this page from the data).

**Readable channels** (used in all timing tables; degrees unless marked studs):
- **root up / root side / root fwd:** the torso offset from its rest place (studs). Rest is 0. The HumanoidRootPart never moves in these clips; all travel is left to the game.
- **T pitch:** torso lean, + forward. **T roll:** + top tips to the character's right. **T yaw:** + chest turns right (clockwise from above). R6 has no separate hips, so torso yaw is hip yaw too.
- **H pitch / H yaw / H roll:** head relative to the torso; + pitch = nods down, + yaw = turns right.
- **RA / LA swing:** arm relative to the torso, 0 = hanging, + forward, 90 = pointing straight ahead, 180 = straight up. **out:** + away from the body. **twist:** turn about the arm's own length, + front face turned outward (approximate when the swing is large).
- **RL / LL swing:** leg relative to the torso. **RL / LL world:** leg relative to true vertical, + foot in front of the hip. This is the one that decides balance and the V shape.
- **slide fwd / lift:** the limb's block slide from its joint (studs): + forward, + up into the torso.
- **R / L foot h:** the lowest corner of the leg above the floor (rest floor = 0; negative = the corner dips into the floor). **foot fwd / foot x:** where the bottom of the leg is, + forward, + to the character's right. **head y:** head centre height above the floor (rest 4.5).
- Torso pitch near 90° (swimming, prone, the deepest heavy-landing frames) makes torso roll and yaw meaningless (gimbal); those columns are left out there.

**Joint space (for rebuilding).** The recreation tables give each joint's Motor6D Transform as Roblox `ToEulerAnglesXYZ` degrees plus the torso offset, exactly as exported. Copying them into the Transform rebuilds the pose. Read them like this (checked against the readable channels on Walk 2):
- **Torso (RootJoint):** x + = lean forward, y + = top tips to the character's left, z + = chest turns left. Offset x + = to the character's left, y + = backward, z + = up.
- **Head (Neck):** x + = nod down, y + = top tips left, z + = turn left.
- **Right Arm, Right Leg:** z + = swing forward, y = twist about the limb, x = sideways.
- **Left Arm, Left Leg:** z + = swing *backward* (mirrored), y and x mirrored too.
- Limb offsets (not in the key tables to keep them narrow) are in the CSVs as positions; section 2.1 gives their ranges.

## 2. Pack-wide mechanics (what every clip shares)

### 2.1 Limbs slide as blocks (the main technique)
The Motor6D position channel is used on every limb in every clip. This is the R6 range-of-motion idea in [[r6-range-of-motion-formula]] ("limbs slide as well as turn"), done systematically. Measured ranges (studs; slide + forward, lift + up into the torso):

| clip | torso offset up (min to max) | R leg slide fwd | R leg lift | L leg slide fwd | L leg lift | R arm slide fwd | R arm lift | L arm lift |
|---|---|---|---|---|---|---|---|---|
| Climb | -0.10 to 0.12 | 0.27 to 0.47 | 0.23 to 1.31 | 0.27 to 0.47 | 0.23 to 1.31 | -0.74 to 0.18 | 0.17 to 0.51 | 0.17 to 0.51 |
| Climb_Idle | -0.00 to 0.00 | 0.28 to 0.29 | 0.21 to 0.24 | 0.30 to 0.33 | 1.30 to 1.32 | -0.33 to -0.29 | 0.50 to 0.52 | 0.32 to 0.32 |
| Climb_Idle2 | -0.07 to 0.04 | 0.27 to 0.62 | 0.12 to 0.32 | 0.19 to 0.48 | 1.25 to 1.46 | -0.44 to 0.46 | 0.17 to 0.71 | 0.29 to 0.56 |
| Climb_back | -0.10 to 0.12 | 0.20 to 0.58 | 0.18 to 1.31 | 0.19 to 0.58 | 0.18 to 1.31 | -0.74 to 0.08 | 0.18 to 0.53 | 0.18 to 0.52 |
| Idle_to_Climb | -0.26 to 0.13 | -0.10 to 0.41 | -0.00 to 0.43 | 0.01 to 0.60 | 0.15 to 1.34 | -0.74 to -0.05 | -0.10 to 0.56 | -0.16 to 0.32 |
| Crouch_Idle | -1.22 to -1.21 | 0.24 to 0.27 | 1.36 to 1.37 | 0.90 to 0.92 | 0.56 to 0.59 | 0.01 to 0.01 | -0.11 to -0.11 | -0.15 to -0.15 |
| Crouch_Idle2 | -1.26 to -1.13 | 0.21 to 0.48 | 1.26 to 1.41 | 0.22 to 0.93 | 0.17 to 0.62 | -0.62 to 0.03 | -0.32 to -0.06 | -0.21 to -0.13 |
| Crouch_Walk | -1.20 to -1.07 | -0.09 to 0.31 | 0.06 to 1.53 | 0.36 to 0.59 | 0.74 to 1.29 | -0.37 to -0.05 | -0.15 to -0.13 | -0.33 to -0.22 |
| Crouch_Walk_Start | -1.26 to -1.04 | -0.03 to 0.41 | 0.12 to 1.39 | 0.27 to 0.91 | 0.50 to 1.36 | -0.05 to 0.01 | -0.13 to -0.11 | -0.22 to -0.15 |
| Prone_Backwards | -2.53 to -2.42 | -0.46 to -0.11 | 0.09 to 1.22 | -0.46 to -0.11 | 0.09 to 1.22 | 0.22 to 0.82 | -0.02 to 0.69 | -0.02 to 0.69 |
| Prone_Forwards | -2.56 to -2.42 | -0.50 to -0.07 | 0.08 to 1.22 | -0.50 to -0.07 | 0.08 to 1.22 | 0.22 to 0.81 | -0.02 to 0.69 | -0.02 to 0.69 |
| Prone_Idle | -2.51 to -2.51 | -0.09 to -0.09 | 0.10 to 0.12 | -0.06 to -0.06 | 0.11 to 0.12 | 0.65 to 0.66 | -0.06 to -0.06 | 0.03 to 0.05 |
| Prone_Idle2 | -2.51 to -2.51 | -0.12 to -0.08 | 0.11 to 0.12 | -0.07 to -0.03 | 0.11 to 0.12 | 0.64 to 0.65 | -0.08 to -0.06 | 0.04 to 0.14 |
| Falling | -0.26 to -0.17 | 0.60 to 0.78 | 0.89 to 1.00 | -0.14 to -0.02 | 0.12 to 0.17 | -0.68 to -0.68 | -0.30 to -0.30 | -0.41 to -0.41 |
| Jump | -0.17 to -0.17 | -0.02 to 0.90 | 0.15 to 1.07 | -0.15 to -0.05 | -0.04 to 0.19 | -0.73 to 0.03 | -0.36 to -0.09 | -0.44 to -0.00 |
| Landing_Heavy | -1.99 to -0.16 | 0.04 to 1.13 | 0.12 to 1.57 | -0.14 to 1.02 | 0.12 to 1.35 | -1.02 to 0.17 | -0.65 to 0.03 | -1.26 to 0.00 |
| Landing_Light | -0.53 to -0.16 | 0.04 to 0.79 | 0.16 to 1.43 | -0.14 to 0.11 | 0.12 to 0.53 | -0.68 to -0.09 | -0.34 to -0.01 | -0.41 to -0.01 |
| Landing_Medium | -1.01 to -0.15 | 0.04 to 0.78 | 0.16 to 1.03 | -0.14 to 0.18 | 0.12 to 0.96 | -0.68 to 0.02 | -0.38 to 0.11 | -0.41 to 0.12 |
| Idle | -0.16 to -0.15 | 0.03 to 0.05 | 0.15 to 0.17 | 0.01 to 0.02 | 0.16 to 0.17 | -0.09 to -0.09 | -0.04 to -0.03 | -0.04 to -0.03 |
| Idle_1 | -0.18 to -0.16 | 0.03 to 0.05 | 0.15 to 0.19 | 0.01 to 0.05 | 0.16 to 0.19 | -0.11 to 0.39 | -0.80 to -0.03 | -0.05 to -0.02 |
| Idle_2 | -0.24 to -0.16 | -0.09 to 0.17 | 0.13 to 0.25 | -0.02 to 0.09 | 0.17 to 0.28 | -0.06 to -0.06 | -0.10 to 0.00 | -0.12 to -0.03 |
| Run_1 | -0.57 to -0.25 | -0.21 to 0.83 | -0.24 to 1.54 | -0.31 to 0.81 | -0.32 to 1.46 | -0.28 to 0.48 | -0.35 to -0.18 | -0.35 to -0.18 |
| Run_2 | -0.39 to -0.21 | -0.50 to 1.05 | -0.11 to 1.79 | -0.50 to 1.05 | -0.11 to 1.74 | -0.28 to 0.45 | -0.46 to -0.35 | -0.46 to -0.35 |
| Run_Stop | -0.58 to -0.08 | -0.53 to 0.62 | -0.33 to 0.69 | -0.10 to 1.14 | -0.04 to 1.07 | -0.25 to 0.42 | -0.19 to 0.00 | -0.54 to -0.00 |
| Slide_Into | -2.33 to -0.46 | -0.17 to 0.18 | 0.08 to 0.72 | 0.20 to 0.56 | 0.28 to 1.05 | -0.41 to 0.02 | -0.10 to 0.24 | -0.27 to 0.28 |
| Slide_idle | -2.27 to -2.23 | -0.06 to 0.02 | 0.47 to 0.65 | 0.44 to 0.50 | 0.75 to 0.79 | -0.44 to -0.41 | 0.24 to 0.36 | -0.00 to 0.08 |
| Slide_out | -2.23 to -1.00 | -0.08 to 0.53 | 0.48 to 1.27 | 0.31 to 0.59 | 0.75 to 0.96 | -0.89 to -0.41 | -0.50 to 0.24 | -0.08 to 0.08 |
| Swim | -0.08 to 0.20 | -0.21 to 0.29 | 0.03 to 0.71 | -0.13 to 0.09 | 0.16 to 0.41 | 0.12 to 0.76 | -0.47 to 0.84 | -0.43 to 0.88 |
| Swim_Idle | -0.03 to 0.00 | 0.07 to 0.08 | 0.26 to 0.32 | -0.14 to -0.10 | 0.16 to 0.18 | 0.43 to 0.56 | -0.34 to -0.27 | -0.24 to -0.17 |
| Walk_1 | -0.29 to -0.16 | -0.09 to 0.44 | -0.10 to 0.39 | -0.09 to 0.44 | -0.10 to 0.39 | -0.21 to 0.26 | -0.16 to -0.02 | -0.16 to -0.02 |
| Walk_2 | -0.26 to -0.15 | -0.39 to 0.63 | -0.07 to 0.42 | -0.39 to 0.63 | -0.07 to 0.42 | -0.19 to 0.18 | -0.17 to 0.00 | -0.17 to 0.00 |
| Walk_Back | -0.28 to -0.15 | -0.40 to 0.60 | 0.01 to 0.36 | -0.40 to 0.60 | 0.01 to 0.35 | -0.16 to 0.18 | -0.17 to -0.06 | -0.17 to -0.06 |
| Walk_BackLeft | -0.28 to -0.15 | -0.28 to 0.36 | -0.10 to 0.41 | -0.23 to 0.40 | -0.09 to 0.52 | -0.19 to 0.18 | -0.17 to -0.00 | -0.17 to -0.00 |
| Walk_BackRig⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​