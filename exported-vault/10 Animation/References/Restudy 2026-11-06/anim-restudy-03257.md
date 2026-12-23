---
type: research
status: current
tags: [animation, reference-video, measured, restudy]
created: 2026-11-06
updated: 2026-12-16
sources: 1
---

# 03257: R6 flail emote, two returns to neutral (restudy 2026-11-06)

Measured restudy (2026-11-06) of clip `03257`: corrections and numbers on top of [[anim-video-03257]]. Recovery focus per the creator. Summaries: [[recovery-rules-measured-2026-11-06]], [[vfx-restudy-2026-11-06]], [[cutscene-grammar-restudy-2026-11-06]]. Scratch images: `img`. Angles are by-eye estimates with confidence marked.


Source: `<project folder>/03257.mp4`, 2032x1080, 60 fps, 371 f. Blender, "DEFORMATOR" watermark, camera orbiting slowly (front at f0, side about f120, back from f228). Old page: `anim-video-03257`. Scratch: `restudy/img/t03257_all.jpg` (every 4th frame), `t03257_204.jpg` (f204-237 every frame), `t03257_308.jpg` (f308-347 every frame).

## 1. Delta

The old beat table is shifted and misses the two real recoveries:
- **The "straight pop" hold is 6 f (f118-123), not 12.** The pop up to it takes 12 f (f106-117), not 2-3.
- A **second return to neutral** happens at f204-236: the lunge leg slides in, the body turns, and it snaps square. The old page had "back-view flails" there.
- **The final recovery** is a bent-over hold (f284-312), then a rise with the arm lagging 13 f, then a **dead-still end hold of 26 f (f345-370, motion 0.0)**. The camera stops too.
- The long holds are **U-shaped moving holds**: speed drops to near zero mid-hold, then picks up again before the next move (f62-105: 2.9 → 0.3 → 2.6).

## 2. Beat table (60 fps; motion is the mean per-frame change)

| Beat | Frames | Len | Motion | Notes |
|---|---|---|---|---|
| Rest | 0-13 | 14 | 0 | Standard R6 stand |
| Sink and twist | 14-29 | 16 | 2 → 8.4 | Ease-in |
| Arm rise | 31-43 | 13 | about 4 steady | Left arm up overhead, torso tilts |
| Fold-over (big move) | 44-61 | 18 | 3 → 10 (peak f57-59) → 6.5 | Arm whips over, torso folds forward |
| Bent-over moving hold | 62-105 | 44 | 2.9 → 0.3 (f79-80) → 2.6 | U-shaped: ease-out then ease-in |
| Pop up to straight | 106-117 | 12 | 3-5.8 | |
| Straight "zero" hold | 118-123 | 6 | 2 → 0.9 | |
| Bend, arm fling, overhead | 124-163 | 40 | 4-8 | |
| Swing and drop to lunge | 164-178 | 15 | 13.2 at f164, then 9-4 | |
| Lunge moving hold | 179-203 | 25 | 0.4-0.9, U-shaped | Side leg flat along the floor |
| **Recovery A part 1: leg slide** | 204-219 | 16 | 2.7-3.4 constant | Linear: the leg block slides in along the floor |
| **A part 2: gather and turn** | 220-226 | 7 | 3.3-6.9 | Feet come together, body yaws about 70° |
| **A part 3: snap square** | 227-228 | 2 | 8.6, 7.2 | Arms to sides, torso square |
| **A settle and hold** | 229-236 | 8 | under 2 (orbit only) | Neutral stand |
| Hip and arm shifts | 237-260 | 24 | 3-9 | |
| Big fold, arms up | 260-283 | 24 | 3.4-8.9 | Torso pitches about 75° forward, left arm laid over the top |
| **Recovery B part 1: bent hold (recoil)** | 284-312 | 29 | 1.1 → 0.4 → 1.6 | U-shaped moving hold |
| **B part 2: rise (transition)** | 313-324 | 12 | 2.0-2.4 constant | Linear torso un-pitch |
| **B part 2b: pop** | 325-328 | 4 | 4.4, 5.0 | Torso snaps to about 15° |
| **B part 3: settle** | 329-339 | 11 | 3.0 → 1.7 | Arm still falling |
| **B settle tail** | 340-344 | 5 | 2.8 → 0.5 | Arm reaches hanging |
| **Dead hold** | 345-370 | 26 | 0.0-0.3 | Fully still, camera stopped |

## 3. Key poses (estimates)

**Fold-over extreme (f60), medium:** root 70%, knees bent. Torso pitch +70, yaw about -40. Left arm swung over the head to about +200, pointing down past the head. Right arm back -30. Feet 1.5 studs apart, weight on the left. Head tucked. Line: a hooked C.

**Lunge (f190), medium:** root 65%. Torso roll about 30° toward the standing leg, pitch +15. Standing (left) leg straight under. Right leg side raise about 75° (flat along the floor), sliding out about 1.5 studs. Right arm up for counterbalance. Line: big diagonal.

**Mid-recovery A (f222), medium:** root 85%, right leg raise about 30° and sliding in. Torso roll 10°, yaw mid-turn. Arms coming down to about 30° side raise.

**Neutral (f230), high:** root 100%. All rotations 0, arms hanging, feet together. Line: vertical.

**Bent hold (f300), medium-high:** root 100% (legs straight, no knee). Torso pitch about +75 (DOWN face toward the camera behind him). Left arm laid flat across over the top: swing about +165 relative to the torso, so it is horizontal in world, pointing to his left. Right arm hanging. Head down with the torso.

**Rise (f324), medium:** torso pitch +45. Left arm still horizontal relative to the torso (it rides along, with no own rotation yet).

**Pop end (f328), medium:** torso pitch +15. Left arm side raise about 60°. Head back up.

**Recovery end (f345), high:** neutral stand, all 0. Arms at the sides, feet together, facing directly away from the camera at the end of the orbit.

## 4. Recovery quality

- **Recovery B, what moves first:** only the torso. It un-pitches linearly for 12 f, then pops (4 f). The left arm keeps its relative angle through the whole rise, then **falls 13 f behind the torso** (torso done f328, arm done f341). That is the single clearest overlap number in the set.
- **Recovery A, what moves first:** the extended leg slides in first, as a whole block at constant speed for 16 f. Then the torso yaws and the feet gather (7 f), then the arms snap to the sides on the final 2 f. It goes extremity, then core, then snap: the reverse of B.
- **Weight:** the legs never bend in B; the hips stay fixed and only the torso rotates, which is very R6. In A the weight shifts from one leg to two as the side leg slides home.
- **Settle:** B decays from 3.0 to 0.5 over 16 f, then holds completely still. A holds 8 f, then the next move starts.
- **End stance:** a perfect neutral stand ("zero pose"). Its job is contrast: after wild poses, the square stand reads as a full stop.
- **Why it looks good:** the linear-then-pop torso rise reads as effort, then release. The trailing arm makes it feel loose and alive. A dead-still end after constant motion lets the viewer breathe.

## 5. Keyframe recipe (recovery B; frame 0 = f284; 60 fps)

| Frame | Part | Rotation (deg) | Slide | Interp |
|---|---|---|---|---|
| 0 | Torso (root joint) | pitch +75 | - | ease-out |
| 0 | L arm | swing +165, raise 10 | - | ease-out |
| 0 | R arm / legs | swing 0 / 0 | - | constant |
| 14 | Torso | pitch +74 (low point of the U hold) | - | ease-in-out |
| 28 | Torso | pitch +73 | - | ease-in |
| 29 | Torso | pitch +70 | - | linear start |
| 40 | Torso | pitch +45 | - | linear |
| 40 | L arm | swing +165 (still riding) | - | linear |
| 44 | Torso | pitch +15 | - | ease-out (pop) |
| 44 | Head | tilt 0 | - | ease-out |
| 44 | L arm | swing 0, raise 60 (re-expressed as side raise once the torso is up) | - | ease-out |
| 48 | Torso | pitch 0 | - | ease-out |
| 52 | L arm | raise 25 | - | ease-out |
| 57 | L arm | raise 5 | - | ease-out |
| 60 | L arm | raise 0 | - | ease-out |
| 61-86 | All | hold | - | constant (dead hold) |

Recovery A (frame 0 = f204): R leg raise 75 → 30 linear over 0-16, slide 1.5 → 0.4 studs. Then 16-23: leg raise 0, torso yaw +70 ease-in-out, roll 30 → 5. Then 23-24: arms raise 0, torso roll 0, constant snap. Hold 25-32.

## 6. VFX

None.

## 7. Camera

A slow orbit of about 180° over the clip (front, then profile, then back), which stops at about f345. The end hold is still in both body and camera. This is showcase staging; do not copy it into match cameras.

## 8. Copy value

- **The arm lags the torso by 13 f** on a rise from a bend: torso linear 12 f plus a 4 f pop, arm ease-out 13 f after.
- **Two opposite return-to-neutral orders:** extremity-first (slide in, then gather, then snap) and core-first (torso rises, the arm trails). Use the first after lunges and splits, the second after bows and folds.
- **U-shaped moving holds** (speed dips to near zero mid-hold) instead of flat holds.
- **Rig:** direction-coded colours (red FRONT, blue BACK, green R, yellow L, orange DOWN). Trackable.

## 9. From-scratch copy (2026-11-07, working)

The creator asked for an unused reference, studied and rebuilt from scratch, at the 0.85 line-up bar. Scripts are in `anim_copy`:
- `scratch_03257.py`: poses in character terms, the view, the key sheet and the matcher;
- `keys_03257.py`: hand readings;
- `bake_03257.py`: timing;
- `addkeys_03257.py`: breakdown rounds;
- `unclip_keys_03257.py`: clip fixes;
- `view_from_clean_03257.py`: rebuilds the orbit version.

**Camera.** The viewport orbits about 87° over the clip, and the character turns about 70° by himself at f220–228. Together these give the 145–157° measured by `orbit_fit2.py`. The orbit is used only for the overlay. The turn is baked into the animation.

**Method that worked best:**
1. Hand readings at 27 keys.
2. A bounded CMA nudge per key. This reached only 0.50–0.85: the readings were off by more than the bounds.
3. `refine.py`'s per-part search on the key frames only. Keys rose to 0.78–0.94.
4. Breakdown keys at the worst frame of each failing gap (59 keys at v8).
5. Clip fix: take the clip-free pose only when it costs at most 0.05 line-up (11 of 12 keys passed).
6. Foot pin.

**v8 scorecard:**
- Phase means 0.73–0.96. Only the dead hold passes (0.96).
- Recovery B (0.86), recovery A (0.83) and the lunge (0.82) are close.
- Fold-over (0.73), fling (0.77) and big fold (0.77) fail. Their in-betweens lie flat or fold the legs between good keys (f56, f140, f168, f224, f280).

**Lessons:**
- **Hand readings are the weak link.** Reading R6 directions off a turning camera was wrong by 30°+ on most action keys. The per-part search fixes keys in about 40 s each.
- **Slerp between independently solved keys takes odd routes** when two keys flip a limb's solution. Fast beats need a key every 4–6 frames.
- **Measure foot slide on the character-only curves.** The orbit carries the feet round with the camera.
- **Arm lag hurts dense keys.** With keys every 6–8 frames, the reference's overlap is already in the keys, so `LAG` is 0.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

- [[anim-restudy-1004]]: shared topics: restudy, recovery, ease
- [[anim-restudy-jumpkick]]: shared topics: restudy, yaws, recovery
- [[anim-restudy-0325141]]: shared topics: restudy, recovery, ease
- [[anim-restudy-10223]]: shared topics: restudy, recovery, delta
- [[anim-restudy-032591]]: shared topics: restudy, yaws, recovery
- [[anim-restudy-kispykick]]: shared topics: restudy, recovery, fold
- [[anim-restudy-032510]]: shared topics: restudy, recovery, ease
- [[anim-restudy-08182]]: shared topics: restudy, recovery, delta

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​