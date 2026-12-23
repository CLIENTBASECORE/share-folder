---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-11
sources: 1
---

# 1004: R6 tumble, roll and three-point recovery (restudy 2026-11-06)

Measured restudy (2026-11-06) of clip `1004`: corrections and numbers on top of [[anim-video-1004]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Source: `<project folder>/1004.mp4`, 2032x1080, 60 fps, 511 frames (8.52 s). Blender viewport, Pose Mode, Left Leg selected. Old page: `anim-video-1004`. Scratch images: `restudy/img/t1004_00big.jpg` (f0-31 every frame), `t1004_47.jpg` (f47-94 every frame), `t1004_32big.jpg` (f32-138 every 2nd), `p1004_rec.jpg` (recovery key poses), `p1004_cnt.jpg` (Blender frame counter).

## 1. Delta

The old page got the loop length right (80 f) but treated the start badly. It also missed that this is a **fall and get-up**, not a breakdance freeze. Corrections:
- **The Blender frame counter is visible** in the viewport ("(N) Armature : Left Leg"). Clip f0-5 shows frame -9 with playback paused, so it is **not a 5 f set-pose hold**. Clip f6 = Blender 1, clip f85 = Blender 80, clip f86 = Blender 1 again. Blender frame = clip frame - 5 in loop 1 and clip - 85 in loop 2. Loop = **Blender 1-80 = 80 f = 1.33 s**. Clip frames are real 60 fps time. About 1 frame in 4 is a duplicate where the viewport missed a redraw. The animation does not hold on those frames.
- The set pose (the asymmetric X) is on screen for **1 frame per loop**. It is a pop, not a hold.
- The counter text turns yellow on frames where the selected bone (Left Leg) has a key. Reading the colour per frame gives **keys about every 4-5 frames** (Blender ~6, 10, 15, 21, 26, 30, 35, 38, 41, 45, 49, 53, 56, 58, 61, 65, 71, 73, 76, 80; ±1 f because of duplicate frames). Keys are densest (every 3-4 f) in the get-up and every 2-4 f in the final settle.
- The "freeze crouch" is a **three-point landing** (one hand planted, one knee down, back leg stretched along the floor, head up). The body gets there through all fours and a head dip. It does not fold straight into a pile.
- The camera is still in loop 1. The viewport is orbited by hand from loop 2 on (loops 2-6 add camera motion).

No duplicates of other clips in this set.

## 2. Beat table (loop 1; Blender frames = 60 fps; clip = Blender + 5; 30 fps = half)

| Beat | Blender f | Frames | What happens |
|---|---|---|---|
| Set pose (pop) | 1 | 1 | Asymmetric X: one arm straight up, one leg kicked out, torso tilted. Seen for 1 f |
| Dive (strike 1) | 1-7 | 6 | Torso pitches head-first about 150°. Torso DOWN face to camera by Bl 5-7 |
| Inverted spin (moving hold) | 7-15 | 8 | Upside down, legs in a Y, arms out as spokes. The whole body yaws about 120° while inverted (L faces at Bl 7-9, B faces at Bl 10-15) |
| **Recovery 1: right itself** | 16-22 | 7 | Rolls 180° back upright. The head swings out first (Bl 16), torso follows Bl 18-21 |
| Catch (moving hold) | 22-25 | 4 | Upright, arms flung out, one leg back. Motion about 6/f: it never stops |
| Collapse (strike 2) | 26-33 | 8 | Torso pitches forward and the legs flip up over the head (B faces at top Bl 31-33) |
| Roll over the shoulders | 35-43 | 9 | Inverted on the shoulders. BACK square to camera at Bl 39-43, head on the floor, legs up |
| **Recovery 2, part 1: recoil (roll-out)** | 45-51 | 7 | Legs come over, lands on all fours. Head swings forward and down to its lowest point at Bl 51 |
| **Part 2: transition (rise)** | 52-59 | 8 | Head and chest rise first. Torso goes from about 100° (head below hips) to 45°, front hand plants |
| **Part 3a: settle sink** | 60-66 | 7 | Drops lower again into the three-point crouch (down overshoot). Root falls about 15% of standing height |
| **Part 3b: settle moving hold** | 67-80 | 14 | Drift. Motion per frame 2.6, 1.7, 2.0, 2.2, 2.2, 3.6, 2.0, 2.9, 1.3, 1.0, 0.6: ease-out to nearly still |
| Loop pop | 80 → 1 | 1 | Snaps from the crouch straight to the set pose. Largest jump in the loop (motion 13.8) |

Recovery 2 totals 36 f (recoil 7, transition 8, settle 7 + 14) from a strike-and-roll of about 18 f. The recovery is twice as long as the action it ends.

## 3. Key poses as numbers

Axes: torso pitch + = forward lean, yaw + = turn to its left, roll + = tilt to its right. Arm and leg swing is from hanging, + = forward. "Near" means the side toward camera. Confidence is per pose. The rig is the direction-coded test rig (red F, blue B, green R, yellow L, orange DOWN, light-blue U), so faces can be read but limb identity is sometimes ambiguous.

**A. Set pose (Bl 1), medium confidence**
- Root about 95%, on the near leg. Torso pitch -10 (leans back), yaw +15, roll +25.
- Screen-left arm straight up, swing about +170°, slightly back. Screen-right arm (green R face) out about 45° side raise, angled down.
- Near leg straight under. Other leg kicked out to the side about 40°.
- Head level, slight turn with the torso. Stance on one foot.
- Line: broken X. Silhouette: open star.

**B. Inverted Y (Bl 10-14), medium**
- Root (hips) at about 100% height, but the body is upside down. Head about 0.3 stud off the floor. Torso pitch about 170°.
- Legs split up in a Y, each about 60° from the spine line.
- Arms horizontal as spokes, side raise about 90° each.
- Line: vertical, head-down. Silhouette: starfish, flat to camera.

**C. Catch after righting (Bl 23), medium**
- Root about 90%, a little off the floor. Torso pitch 0, roll -5, faces camera.
- Screen-left arm up about 160° beside the head.
- Screen-right arm out with a 50° side raise and 20° forward swing.
- Near leg straight under. Other leg swung back about 40° (its U face shows).
- Head up. Line: upright with a raised flag arm. Silhouette: wide, open.

**D. Mid-recovery: all fours, head dip (Bl 47-51), medium**
- Root about 35%. Torso pitch about 100°, so the head is below the hips. Seen from its left side.
- Both arms vertical under the shoulders (swing about +90° relative to the torso), hands on the floor.
- Thighs near vertical, knees on the floor, shins back along the floor.
- Head turned down and toward the planting hand.
- Line: a low bridge. Silhouette: table shape.

**E. Rise peak (Bl 59), medium**
- Root about 55%. Torso pitch about 45°, roll about 10° toward the planted hand.
- Front arm straight down to the floor, about 1 stud ahead of the shoulders, angled 15° forward. Back arm lifted behind (about -60°).
- Front leg's knee is up. The back knee is still down.
- Head up about 20°, looking forward. Line: rising diagonal ramp.

**F. Recovery end, three-point crouch (Bl 67-80), medium-high**
- Root about 40% (lower than E: the settle sinks). Torso pitch about 60°, roll about 10°, yaw about -15 (turned toward the planted hand).
- Near arm planted. Swing about +70° relative to the torso, so it is near vertical in world. Hand about 1 stud ahead of the near foot.
- Far arm raised and back. Its U end shows above the back, about -150° from hanging: it trails up behind.
- Near leg folded under: thigh 90° forward, knee on the floor, foot under the hip.
- Far leg stretched back along the floor (about -80°). The shin block lies flat.
- Head lifted about 30° against the torso pitch, so the face looks ahead.
- Weight on the planted hand and the folded knee.
- Line: one low ramp from the back foot to the head. Silhouette: low triangle with one flagged arm, the classic "superhero landing".

## 4. Recovery quality

- **What moves first:** in both recoveries the head leads. In recovery 1 the head appears out to the side at Bl 16, 2 f before the torso turns face-up (Bl 18) and 6 f before the legs are under (Bl 22). In recovery 2 the head dips to its lowest at Bl 51 while the hips are still up, then it is the first part to rise (Bl 53). Hips follow about 3 f later, and the back leg is the last to settle (stretches out at Bl 61-66).
- **Counter-motions:** while the torso rises (Bl 52-59) the back arm swings up and back, opposite to the forward-planting front arm. The far leg goes back while the head goes forward and up, so the line of action is kept long.
- **Weight catch:** the weight is caught three times, each lower and slower: hands at the end of the roll (Bl 47), front hand plus knee at the rise (Bl 59), then a sink of about 15% of height into the final crouch (Bl 60-66). The last catch is a **down overshoot**: the body rises, then settles below the rise peak. That reads as weight.
- **Settle:** 14 f of drift with motion falling from about 2.6 to 0.6 per frame. It is never a dead hold, and keys stay dense (every 2-4 f) so the drift is designed, not interpolation slop.
- **End stance and guard:** a low three-point crouch facing along the roll direction. Head up and eyes forward, the front hand ready to push off. It reads as "ready" even though it is the lowest pose in the loop.
- **Into the next move:** a hard 1-frame pop to the set pose, with no blend. The slow end makes the pop feel like a jolt of energy.
- **Why it looks good:** the get-up never reverses the fall's path. It passes through a new silhouette (table, then ramp, then triangle). Each catch is lower and slower than the last, and the head leads by 2-3 frames. Speed falls in steps: roll about 9/f, rise about 5/f, sink about 5/f, settle about 2/f, then the pop at 13.8.

## 5. Keyframe recipe (60 fps, 80-frame loop; R6 Motor6D)

Root = HumanoidRootPart offset (studs, Y up, Z forward). Torso angles are on the root joint. Limbs are on the shoulder or hip joints, swing X (+ forward), raise Z (+ outward). Values are estimates good for a first key pass.

| Frame | Part | Rotation (deg) | Slide (studs) | Interp |
|---|---|---|---|---|
| 1 | Root | pitch -10, yaw +15, roll +25 | Y +0.0 | constant (pop) |
| 1 | R arm / L arm | R: swing +170 / L: raise 45 | - | constant |
| 1 | R leg / L leg | R: 0 / L: raise 40 | - | constant |
| 4 | Root | pitch 80 | Y +0.3 | linear |
| 7 | Root | pitch 150, roll 0 | Y +0.5 | ease-out |
| 7 | Arms / legs | arms raise 90 both / legs raise ±60 | - | linear |
| 15 | Root | pitch 170, yaw +120 (spin while inverted) | Y +0.5 | linear |
| 16 | Head | turn 40 toward the roll direction (leads) | - | ease-in |
| 19 | Root | pitch 90, yaw +150 | Y +0.3 | linear |
| 22 | Root | pitch 0, yaw +180 | Y +0.2 | ease-out |
| 22 | R arm / L arm | swing +160 / raise 50, swing +20 | - | ease-out |
| 22 | L leg | swing -40 | - | ease-out |
| 25 | Root | pitch 5 | Y +0.15 | linear (moving hold) |
| 29 | Root | pitch 70 | Y -0.5 | ease-in |
| 33 | Root | pitch 160 (legs over) | Y -1.0 | linear |
| 33 | Legs | swing +120 both (flip up) | - | linear |
| 38 | Root | pitch 200 (on the shoulders) | Y -1.6 | linear |
| 43 | Root | pitch 250 | Y -1.8, Z +1.0 | linear |
| 47 | Root | pitch 280 (= 80 forward, all fours) | Y -1.9, Z +1.5 | ease-out |
| 47 | Arms | swing +90 both (planted) | - | ease-out |
| 47 | Legs | swing +90 both, knees down | - | ease-out |
| 51 | Root | pitch 100 (head dip, lowest) | Y -2.0 | ease-in-out |
| 51 | Head | tilt down 20 | - | ease |
| 53 | Head | tilt up 20 (leads the rise) | - | ease-out |
| 56 | Root | pitch 70 | Y -1.6 | linear |
| 59 | Root | pitch 45, roll 10 | Y -1.4 | ease-out (rise peak) |
| 59 | Front arm / back arm | swing +60 planted / swing -60 | - | ease-out |
| 59 | Front leg / back leg | swing +90 knee up / swing +80 knee down | - | ease-out |
| 63 | Back leg | swing -60 (sliding back) | - | linear |
| 66 | Root | pitch 60, roll 10, yaw -15 | Y -1.8 (sinks below the peak) | ease-out |
| 66 | Back leg / back arm | swing -80 (flat on the floor) / swing -150 | - | ease-out |
| 66 | Head | tilt up 30 | - | ease-out |
| 71 | Root | pitch 62 | Y -1.85 | ease-out |
| 76 | Root | pitch 63 | Y -1.88 | ease-out |
| 80 | All | final crouch values (drift under 3° total since 66) | Y -1.9 | constant into the loop pop |

## 6. VFX

No⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​