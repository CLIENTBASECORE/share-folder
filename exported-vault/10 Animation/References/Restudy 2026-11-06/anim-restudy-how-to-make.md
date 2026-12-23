---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-15
sources: 1
---

# how-to-make restudy (YouTube tutorial: R6 greatsword light attack in Blender)

Measured restudy (2026-11-06) of clip `how-to-make`: corrections and numbers on top of [[anim-video-how-to-make]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Source `<project folder>/How-to-make-SnapYT.App.mp4`, 640x360, **30 fps** (60 fps = x2), 230 s. Old page: `anim-video-how-to-make` (with the narration section from `yt3/transcript.txt`, already complete). Sheets reused: `sheets/howto_finished_loop_f0-41.jpg` (every frame of the finished loop), `How-to-make-SnapYT.App_keys.jpg`, `yt3_timeline_*.jpg`. Spoken audio: the existing transcript `yt3/transcript.txt` was used; no new transcription. Not a duplicate of `How-to-Make-SnapYT.App(1).mp4` (that is yt2, a 58 min VFX tutorial).

## 1. Delta
The old page lists recovery as one step, "f30-34 (5 f), back to the shoulder rest", and the narrator says recovery "is just going back to the idol animation" (00:15) and "just put him back to the idle pose" (02:08). Measured, the finished loop's recovery is **12 f at 30 (24 at 60)** in three parts: a 3 f recoil, a 6 f transition where the sword travels **up through vertical in front of the face and over the head** to the shoulder (an arc the narrator never keyed on purpose: it is what Bezier interpolation between the follow-through and idle keys produces), and a 5 f settle that is the start of the loop. The method the tutorial teaches is unchanged and still valid.

## 2. Beat table (finished loop f0-41 at 30 fps; 60 fps in brackets)
| Step | Frames @30 | @60 | What happens |
|---|---|---|---|
| Idle | 0-1 (2) | 0-3 | sword on the right shoulder pointing back and up |
| Anticipation travel | 2-3 (2) | 4-7 | torso turns away, sword lifts off the shoulder |
| Anticipation moving hold | 4-8 (5) | 8-17 | reach-back extreme: back to the target, arm out to the side, sword hanging point-down; tip starts forward at 7-8 |
| Strike | 9-12 (4) | 18-25 | one flat arc over and forward |
| Contact | 13 | 26 | arm extended forward, sword level |
| Follow-through moving hold | 13-27 (15) | 26-55 | lunge; the sword drifts about 10 deg further and the arm creeps back |
| Recovery: recoil | 28-30 (3) | 56-61 | arm pulls in, body squares, sword still horizontal |
| Recovery: transition | 31-36 (6) | 62-73 | sword rises to vertical in front (32-33), passes behind the head (34), drops to the shoulder (35-36) |
| Recovery: settle | 37-41 (5) | 74-83 | shoulder rest with a 2-3 deg drift; this is the loop's idle |
Ratio: anticipation 7 : strike 4 : follow-through 15 : recovery 9 (+5 settle).

## 3. Key poses as numbers (direction colours used to read facing)
| Pose (frame @30) | Root | Torso P/Y/R | Sword arm (R) | Free arm (L) | Legs | Head | Weapon | Line | Conf. |
|---|---|---|---|---|---|---|---|---|---|
| Idle (0) | 100 | 0 / +20 / 0 | swing 150 up, elbow-less arm bent back over the shoulder | hanging 10 | stride, R back | level | on shoulder, tip back-up 30 | relaxed S | med |
| Reach-back (6) | 95 | +10 / +100 (back to target) / -25 (leans away from the sword) | side raise 90 out | forward-across 40 | wide stride, weight back | turned to the target over the shoulder | hanging point-down behind | diagonal lean | high |
| Contact (13) | 92 | +20 / -10 / 0 | forward 90, straight | back -30 | lunge: front +30, back -30, slid 0.4 apart | forward | level, pointing at the target | long forward line | med |
| Follow-through end (27) | 92 | +25 / -20 / 0 | forward 85, adduct 10 | back -35 | the same lunge | forward | tip 10 above level | the same, a bit more twist | med |
| Mid-recovery (33) | 97 | +5 / 0 / 0 | forward 120, raised | hanging | stride closing | level | vertical in front of the face | tall column | med |
| Recovery end (37) | 100 | 0 / +20 / 0 | back on the shoulder | hanging | idle stride | level | on shoulder | relaxed S | med |

## 4. Recovery quality
- **What moves first:** the arm (recoil 28-30) while the legs stay in the lunge; the legs close only during the transition (31-36).
- **Counter-motion:** the body rises while the sword goes up and over (same direction), then the sword drops onto the shoulder while the root settles down (2-3 percent).
- **Overlap:** the narrator's rule (arm ends about 5 scene frames after the torso, 03:15-03:49) applies to the recovery too: the torso is square by 31, the arm lands on the shoulder at 36.
- **Weight:** the lunge is held through the follow-through and released only in the recovery, so the weight shift back reads.
- **End stance:** the idle; for a light attack this is right (it loops), but it is the weakest part of the clip: the over-the-head sword path is incidental.
- **Improve for us:** key the recovery deliberately: recoil 3, a lower arc to the shoulder (no pass in front of the face) 6, settle 5 with a 1 f pop; offset the arm 2 f after the torso.

## 5. Keyframe recipe (whole attack, 60 fps)
| frame | part | rotation (deg) | slide (studs) | interp |
|---|---|---|---|---|
| 0 | Torso / root | Y +20 | 0 | Sine InOut |
| 0 | R arm | swing 150 (sword on shoulder) | | Sine InOut |
| 8 | Root | P +10, Y +100, R -25 | y -0.15 | Quad Out |
| 8 | R arm | side raise 90, sword hanging | | Quad Out |
| 16 | Root | Y +90 (the narrator's extra rotation toward the strike) | | Sine Out (moving hold) |
| 18 | R arm | starts arc | | Linear |
| 26 | Root | P +20, Y -10 | y -0.25, front leg z +0.4 | Constant into contact |
| 26 | R arm | forward 90 | | Quad Out |
| 30 | R arm | arrives 2-4 f after the root (lag) | | Quad Out |
| 55 | Root | Y -20 (10 more twist) | y -0.25 | Quad Out (moving hold) |
| 61 | R arm | pulled in, forward 70 | | Quad In (recoil) |
| 67 | R arm | swing 120, sword vertical | | Quad InOut |
| 73 | R arm | swing 150, on shoulder | | Quad Out |
| 73 | Root | P 0, Y +20 | y 0, legs slide back | Quad Out |
| 74 | Root | y -0.03 then 0 | | Constant (settle pop) |
| 83 | loop | | | |

## 6. VFX
None (old page confirmed). A flat sword arc 18-25 is the plane a slash would sit on.

## 7. Cutscene / camera
Screen capture; the viewport orbits in f0-13 and f30-41, so the poses there are approximate. No cuts in the finished loop.

## 8. Copy value
- **The method** (from the narration): key only the extremes, copy the anticipation and follow-through keys later and push them further (moving holds), lag the arm behind the torso. The recovery needs the same care: three parts, not "back to idle".
- Rig colour coding: **yes, mostly**: FRONT red, BACK blue, L yellow, R green, plus a cyan U (up) face; letters on every face. Usable for pose tracking from this clip's finished loop.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-09222]]: shared topics: restudy, med, quad
- [[anim-restudy-08182]]: shared topics: restudy, med, quad
- [[anim-restudy-0503-1]]: shared topics: restudy, med, adduct
- [[anim-restudy-make-your-roblox]]: shared topics: restudy, snapyt, anim
- [[anim-restudy-animation-practice-2]]: shared topics: restudy, med, recovery
- [[anim-restudy-0727]]: shared topics: restudy, med, quad
- [[anim-restudy-greatsword]]: shared topics: restudy, greatsword, snapyt
- [[anim-restudy-1004]]: shared topics: restudy, recovery, delta

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​