---
type: analysis
status: working
tags: [animation, locomotion, walk, reference-copy, cycles, r6, scorecard]
created: 2026-11-07
updated: 2026-12-07
sources: 1
---

# cycles.mp4 walk A: exact reconstruction, measured pass 1

**Summary.** The creator asked for an exact copy of walk A in [[anim-video-cycles]] (front view, 64-frame loop at 60 fps), following a strict reconstruction brief: phases, spatial and temporal accuracy, intersection classes, at most 5 iterations a cycle, revert on regression (the feedback log, 2026-11-07). It is a study copy only; walk v22 stays in the game ([[player-walk-run-v6-howto]]). Pass 1 measured the closest existing copy, v17 as traced before the creator's reach cut ([[player-walk-v17-howto]]), against the reference. Verdict: the **timing matches, the poses do not**, and a camera mismatch must be fixed before any pose can be scored by numbers. **Pass 2 was rejected (3/10: legs slide, arms too low; see [[cycles-walk-a-hyb5-failure-analysis-2026-11-08]]). Pass 3 (g7, below) is the rebuild.** Pass 2 (2026-11-08): camera solved exactly, hybrid fit on our real R6 rig (female blocky torso, FRONT/BACK labels); arm error down by about 60% (centre 13.6 to 5.8 px, width 15.2 to 7.6 px). Critic REVISE, lowest legs 7: an R6 leg cannot bend at the knee, so the back-swung foot shows.

## Reference loop (checked)
- 8.0 s to 9.07 s of cycles.mp4, crop `700x700+677+200`, no camera cut inside (largest frame-to-frame change 1.25 vs median 0.99).
- Loop length confirmed 64 frames: mean difference f vs f+64 is 0.41, against 1.19 at 63 and 1.26 at 65.
- Files: `cycles_walkA` (`ref/`, `ref_sheet.jpg`, `pair_sheet_v17.jpg`, `phase8.jpg`, `track_both.json`), video `units/melee_clips/v4/previews/cycles_walkA_ref_vs_v17.mp4` (reference left, v17 right, phase offset 44).

## Phases (a walk has no attack: the brief's five phases map onto the step)
| Brief phase | In this walk | Frames (per step of 32) |
|---|---|---|
| Idle / initial | contact pose, feet apart, arms opposite | f0 (and f32) |
| Anticipation | the 2-3 frame slow-in at the plant | f5-8 (f37-40) |
| Impact | weight lands on the front foot (lowest head point, f5-8) | f6-7 |
| Follow-through | passing pose, body over the planted foot, widest arm silhouette | f12-20 |
| Recovery | swing leg reaches forward, next contact | f20-32 |

## Discrepancies, in the brief's priority order
1. **Camera and framing (blocks all numeric scoring).** Our reference camera sits higher and closer than the real one: our legs read about 0.6 of the torso height, the reference's about 1.0, and our figure fills more of the frame. Pixel trackers on our render also caught the checkered ground. Correlation of the arm-drop curves was only 0.41, so the numbers are not trusted yet. Fix first: solve the reference camera with `research/anim_copy/calib.py`, then render with it.
2. **Arm silhouette (largest pose error).** The reference arms hang almost straight beside the torso, front faces to the camera, measured tilt about 0 to 3 degrees on average, swinging mostly toward and away from the camera. v17's arm axes tilt only about 5 degrees, but its **22-degree arm twist** turns the side faces to the camera, so the arms read wide and splayed ("wings"), and at f24 and f56 the back arm's top rises above the shoulder line, which never happens in the reference.
3. **Torso.** The reference torso stays nearly square to the camera with a small side sway; v17 yaws about 6 degrees and leans more, so the chest shows a turned face.
4. **Legs.** In front view the reference feet stay under the hips and the lifted foot rises little; v17's swing leg reaches further forward (it was traced in side view; this cannot be confirmed until the camera matches).
5. **Timing.** Matches: 64-frame loop, step 32, slow-in at each plant (from the v17 trace).

## Intersections
- **Intentional (keep):** the reference arms overlap the torso edge slightly at the passing pose (f12-20, f44-52); the hair covers the face.
- **Unintended (fix if they appear):** none seen in v17 at this view.

## Plan for the iterations (max 5, one category each, revert on regression)
- A. Solve and match the reference camera; re-measure everything (no pose change).
- B. Arms: twist down to what the reference shows, arms hanging close and vertical, swing toward and away from the camera; no arm top above the shoulder.
- C. Torso: yaw and lean down to the reference's square, swaying chest.
- D. Legs: stride and lift from the front view against the matched camera.
- E. Timing and interpolation check at normal speed.
Stop rule: three iterations without measurable gain means stop and report why.

## Pass 2 (2026-11-08): matched camera, real rig, hybrid fit
**Camera, solved from the reference.** Roblox vertical FOV 70 (f = 771.2 px at 1080p), pitch 19.4 degrees down, camera at (0.82, -10.31, 7.22) studs looking at the origin, rendering exactly the 700x700 crop (principal point at crop (350, 340)). Check: sleeves measure 69 px per stud in both, and the arm bottoms line up. File `cam_walkA.json`.

**Rig.** The creator's rig `bases/r6_anim_rig/fancy_ducc_r6_rig_v2_5.blend`, body type **FBlocky** (the female blocky torso in the video), with FRONT and BACK on the torso, white sleeves and a dark body like the reference, thin cyan outline. Renderer `render_rig.py`.

**Hybrid method.** A per-frame free fit fails from the front (a leg pitched toward the camera barely changes the outline), so the from-scratch part is a symmetric gait (left and right half a cycle apart, period 64) with 14 numbers: arm swing, centre, phase and outward roll; leg swing, phase and second harmonic; lean; yaw, roll and sway; depth. The tracing part fits those numbers to all reference frames at once through the solved camera, scored by sleeve overlap plus outline distance below the hair (`fit_global.py`, `r6proj.py`). The loop is then rebuilt from 3 harmonics (`build_loop.py`) and checked on the real render, part by part (`compare_rig.py`, `eval_pose.py`).

**Fitted gait.** Arm swing +-17.6 degrees, arm roll out 6 degrees (arms hang close, front faces to the camera); torso yaw +-1.8, roll +-0.7, lean 0.1 (square, as the creator asked: "the torso turns too much"); leg swing +-54 degrees with the arms opposite (phase gap 188 degrees).

**Iterations** (mean sleeve error in px at zero lag, centre / bottom / width; fit cost):
| # | Category | Change | Result | Kept |
|---|---|---|---|---|
| 1 | arms + torso | hybrid fit replaces v17 | centre 10.2, bottom 10.7, width 7.8; cost 4.30 (v17: 13.6 / 15.1 / 15.2) | yes |
| 2 | legs | stride x0.35 | cost 4.30 to 4.98, worse | reverted |
| 3 | timing (arms) | arms 5 frames later | centre 10.6, worse | reverted |
| 4 | height | whole body 0.1 stud lower | centre 8.1, bottom 8.4 | yes |
| 5 | timing (whole loop) | everything 5 frames later | centre 5.8, bottom 6.7; cost +1.6% (noise) | yes |
Five of five iterations used. The legs keep the fitted swing, which agrees with the creator's "the legs and the timing match".

**Critic (animation, preview):** arms 8, torso 8, legs **7**, timing 8, camera 9: REVISE. In the creator's voice: "Arms are right now, close and straight, and the torso doesn't turn. But when the leg goes back, you see the foot kick up behind; hers just bends at the knee." No rule hits (ANIM-03 torso steady: yaw 1.8 degrees; PROC-12 overlay done). Prediction p-2026-11-08-001: 7, REVISE.

**Files.** Video `units/melee_clips/v4/previews/cycles_walkA_ref_vs_hyb5.mp4` (reference left, ours right, 60 fps, 3 loops); points `walkA_hyb5.json`; strip `walkA_hyb5_strip.jpg`; reports `cmp_hyb*_report.json`.

**Limit and next.** R6 legs are rigid blocks, so a bent knee can only be faked: lower the back-swung leg's lift (cap backward pitch, push the leg slightly forward and down at that phase) or accept it. That is the next round, if the creator wants it.

## Pass 3 (2026-11-08): rebuild g7 after the 3/10
**Read first:** [[cycles-walk-a-hyb5-failure-analysis-2026-11-08]], [[animation-whole-body-rules-2026-11-08]] (never-do ANIM-50 to 59), [[r6-reference-whole-body-mechanics-and-our-gap-2026-11-08]], [[animation-copy-failure-diagnosis-2026-11-06]] (scorecard first, one change per version, revert on regression).

**Fixes, in order:**
1. **Skeleton checked against the rig (ANIM-53).** `r6proj.py` now hangs the arm centre 0.5 below the shoulder pivot (the old file is kept as `r6proj_v1_armbug.py`). A rest render on the FBlocky rig shows arm tops level with the torso top and the feet on the reference ground line.
2. **Scorecard defined before the build (ANIM-54).** `compare_rig.py` now prints these feet rows next to the sleeve rows:
   - foot height error;
   - frames with one foot up;
   - whether the planted foot is the same one as in the reference;
   - planted-foot ground error;
   - maximum lift.
   The foot split was corrected to the body centre (the midpoint of the sleeves). The old median split put the planted leg's inner edge on the lifted foot's side, and it had misread the reference too.
3. **Root pinned (ANIM-52).** The depth is solved so a standing foot lands on the reference ground line (y 570, ty 0.18). The height comes from the planted foot, and no fit may move either.
4. **A stepping gait (ANIM-50, 55, 56).** In `gait2.py`, each leg has a stance phase (planted, height 0) and a swing phase. The swing leg lifts as a block (the R6 knee) to the traced reference foot height on every frame. The planted foot is the lower reference foot. The leg pitch is kept small (8 to 30 degrees, fitted 8.9). Every swing clears at least 0.3 stud.
5. **Arms (ANIM-51, 57).** Shoulder inset 0.39 stud, because the reference arms overlap the torso edge (an intentional intersection; arm centres 175 px apart in the reference against 210 px for a plain R6). Arm roll out is clamped to 2 degrees.
6. **Render.** The hard sun shadow is gone: under a lifted foot it drew a black box on the floor that read as a planted foot.

**Iterations, one category each:**
| # | Category | Change | Result | Kept |
|---|---|---|---|---|
| g3 | legs + skeleton | stepping gait, fixed arms, pinned root | foot error 44 to 7.1 px, planted foot correct 100%, lift 37 px against the reference's 42 | yes |
| g4 | arms | arm roll swing | arm tilt 8.3 to 8.8, centre 11.7 to 12.6, worse | reverted |
| g5 | legs | sharper foot curve (12 harmonics) | no gain | reverted |
| g6 | legs | minimum swing clearance 0.3 stud (ANIM-50) | clearance R 0.35, L 0.30 (was 0.12); foot error 7.5 | yes (rule) |
| g7 | arms | arm roll out at most 2 degrees (ANIM-57) | within noise (tilt 8.6, width 8.3) | yes (rule) |

**Final g7 scorecard against the reference:**
- Foot height error 7.4 px.
- One foot up on 52 frames (reference 42).
- The planted foot matches the reference 100% of the time.
- Planted-foot ground error 9.1 px (the reference measures 6.5 against its own line).
- Sleeve bottom error 7.7 px.

**Critic:** arms 7, feet 8, torso 8, timing 8, ground and camera 9. REVISE. ANIM-50 to 59 all pass.
- **Lowest, arms:** ours are white from the true shoulder line, but the reference's white sleeves start about 0.3 stud lower, where its hair and black top cover the shoulders, so ours can read as bunched up. The step is also subtler than the reference's.
- **Prediction:** p-2026-11-08-002, 6, REVISE.

**Files:**
- Video: `units/melee_clips/v4/previews/cycles_walkA_ref_vs_g7.mp4`.
- Points: `walkA_g7.json`.
- Feet plot: `walkA_g7_feet_plot.png`.
- Strip: `walkA_g7_strip.jpg`.
- Build: `G2_MINCLEAR=0.3 G2_ARMOUT=2 python -I gait2.py build walkA_g7.json`.

## Pass 3b (2026-11-08): sleeve start matched (g10)
The creator chose to match her sleeve start. The arm stays at the true shoulder line (ANIM-51). In `render_rig.py`, `ARM_CAP` (studs) colours the top of each arm in the shirt colour; a cap also darkens the arm's top face, which the camera sees from above.

| Cap | Sleeve top, ours vs her 319 px | Arm centre error |
|---|---|---|
| 0 (g7) | 299 | 12.0 |
| 0.3 | 337 | 6.7 |
| 0.⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​