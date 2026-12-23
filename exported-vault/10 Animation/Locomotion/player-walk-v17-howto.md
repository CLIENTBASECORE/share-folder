---
type: concept
status: current
tags: [animation, locomotion, walk, player, r6, howto, approved]
created: 2026-11-06
updated: 2026-12-07
sources: 2
---

# How the player walk v17 was made (approved, in the game)

**Summary.** The player walk in your game is gait v17, traced from the creator's reference [[anim-video-cycles]] (cycles.mp4) and refined over six creator reviews (v12 to v17). The creator called it "perfect" on 2026-11-06. It is installed as the **Walk** row of `ReplicatedStorage.BRUnits.PlayerMoves` at the reference tempo, 64/60 s (1.07 s) a loop, with the torso lowered 0.1 after the creator noticed the upper body floating above the legs. It is a **smooth-style** animation. Why smooth and not snappy: [[smooth-vs-snappy-animation-styles]]. Review history: [[player-run-reference-discrepancies-2026-11-06]] and [[stylised-run-howto]].

## 1. Study the reference first
1. **Find one clean loop.** Step through cycles.mp4 at 60 fps in a cut-free window: side from 21.2 s, front from 8.0 s. One loop is 64 frames; confirm it by finding matching frames in both views.
2. **Tile the frames.** Crop (`crop=700:700:677:200`), take every 4th frame of one loop, and tile side and front sheets.
3. **Measure, don't guess.** A pixel tracker on the head top gave a bob of about 0.25 studs, twice a loop. Side travel was about ±0.26 studs. The lowest points (frames 7 and 39) line up with the side extremes (12 and 42).
4. **Copy motion shapes before numbers:** the twist curve, the two-part leg swing and the tempo. v9 to v11 failed by inventing shapes and only nudging numbers.

## 2. Compare like with like
- Render the preview with cameras matched to the reference (`PREVIEW_REFCAMS=1`): side `(-12.4, 2.6, 5.0)` looking at `(0, 0, 2.4)`, front `(0, -13, 4.6)`, ground still so it walks in place.
- Make a 2x2 video: reference side, mine side, reference front, mine front. Offset my frames by 44 (at 60 fps) so the phases line up.
- Use the **R6 preview look**: a revolved round head with outward normals and a flipped outline hull, the default face, and FRONT and BACK printed on the torso. A wrong camera made the arms read as wings.
- Track my own head the same way as the reference and compare the numbers.

## 3. The rig
- `locoFrame(p)` in `tools/player_moves/loco_v17_body.lua` builds each frame from the MeleeClips_v6 helpers (`R`, `about`, `armRot`).
- The torso is at `(side, -fwd, rise)`, rotated by `lean, roll, yaw` about the hip.
- Arms: rotation `ra / la` (ra[3] is the twist; `armRot` mirrors the left arm's value) plus offsets `ro / lo`, so an arm can slide off the shoulder.
- Legs live in ground space: angle, splay, slide, side, height, and `l[6]`, the twist about the leg's own length.
- Signs: c = +1 means the right leg is forward. Positive roll moves the top toward +X (the character's left). The right leg is at -X. A negative ra[3] turns clockwise seen from above.

## 4. The gait, part by part (`gaitRef`)
| Part | Shape and curve | Numbers |
|---|---|---|
| Loop | Duty 0.56 (stance share); phase `ph = (t / length) % 1` | 64/60 s in the game walk |
| Stance leg | Linear: the planted foot moves with the ground | Angle +12 to -14; slide +0.7 forward to -0.7 back (**no V legs**: the stride comes from the slide) |
| Pull-back | Hermite from lift-off at the stance speed to a stop at the extreme (40 percent of the swing) | 6 further back, 0.12 more slide, twist 6 |
| Swing forward | Hermite from the stop to the plant, arriving at the stance speed; knee lift `0.22 * sin(pi u)^2`; smoothstep landing over the last 45 percent | Lands at +12, slid 0.7 forward |
| Body bounce | `sin(pi u)` rounded at the plant over about 2 frames: `sqrt(sb^2 + r^2)` | Bob 0.13 each way, round 0.12 |
| Body side | `-cos(pi u)`, toward the planted foot | Shift 0.14, roll 2.2 |
| Torso | Turn on a cosine; pulse = forward `sin^2` hump, then a 0.35 recoil hump | Yaw 6, hips follow 60 percent, lean 9, pulse 4 |
| Torso height | Base rise -0.1 (creator, 2026-11-06: "floating slightly above the legs") | The worst hip gap fell from about 0.18 to 0.08 |
| Arms | `smoothCycle` 3 frames behind the legs | Forward 26, back 28, in 6, out 2 |
| Arm twist | Both arms in sync: clockwise from above with the right leg forward | 22, plus 12 more on the back arm; back arm slides 0.22 back; 0.08 drop at the ends |
| Head | Down 12; counter-turns 70 percent of the torso yaw; bends away from the forward foot; diagonal pitch; gives back a third of the pulse; `smoothCycle`, 3 frames behind | Bend 3, pitch 1.5 |

`smoothCycle(x) = cos(TAU * (x + 0.04 * sin(TAU * 2x) / TAU * 2))` is +1 at 0 and -1 at 0.5, with zero speed at both, leaving slightly faster than it arrives.

## 5. Smoothness checks
- **Measure:** the largest frame-to-frame jump in acceleration over one loop at 60 fps. v17 against v16: hands 0.03 vs 0.20, head 0.04 vs 0.09, feet 0.06 vs 0.39 (only at touchdown).
- **Seam:** the last frame must equal the first. At `t = length`, `ph = 1` used to flip the side direction and the loop popped once.
- **Soles:** the builder prints the lowest sole per frame; keep it within 0.06 of the ground (v17: 0.044 to 0.051).
- **Hip gap:** torso bottom against the lower hip; the top of the bounce must not lift the torso clear of the legs.

## 6. Commands
- **Build** (writes `loco_v17ref_rows.json` and `units/melee_clips/v4/player_points.json`):
  `RUNLEN=64/60 PREVIEW60=1 python build_loco_v17.py`
  (no `RUNLEN` gives the 0.72 s run in `loco_v17_rows.json`; the gait is stored as "Run" in both).
- **Render** (CPU-capped, 60 fps): with `PREVIEW_SEQ=walk` and `PREVIEW_REFCAMS=1` set, run
  `blender_capped.ps1 <abs>/render_preview.py <abs>/player_points.json <abs out dir> both`,
  then `POST_FPS=60 python post.py` for the normal cameras, or ffmpeg `hstack` of `match` and `show` at 60 fps.
- **Install:** run `install_walk_v17.luau` in Studio Edit (execute_luau, Edit datamodel). It backs up `PlayerMoves` and `LocoClips` to `ServerStorage.*_preWalkV17` and replaces only the `Walk = {Step = ...}` line (Step 0.01667, 65 frames). LocoClips keeps `Walk = {Natural = 16, MaxRate = 1.3}`; the Run line is untouched (run v8). Generate installers from a raw Python string so `\n` and `\t` stay Lua escapes.

## 6b. v18 (in game since 2026-11-06)
The creator: the legs "stick out a little bit too much at their peak"; the strides were a little too long. v18 is v17 with the leg reach cut by about 20 percent: `A 9.5` (was 12), `B 11` (14), `P 4.5` (6), `reach` and `slideBack` 0.56 (0.7), `pullSlide` 0.09 (0.12), `knee` 0.2 (0.22). It is built by `build_loco_v18.py` (body `loco_v18_body.lua`) and installed with `install_walk_v18.luau`. The soles are unchanged (0.044 to 0.051). The game blends the baked 60 fps rows linearly (`CFrame:Lerp` in LocoClips). The Alley Cat preview uses it too.

## 7. What each review taught
1. **v12:** trace the reference's shapes and tempo; match the camera before judging.
2. **v13:** the reference is a walk. Only a slight turn; weight shows as a bob and a side shift over the planted foot; the back leg kicks back, not up.
3. **v14:** both arms twist about 22 in sync with the legs.
4. **v15:** no separate head nod. The whole body rides one arcing path; the torso pulses on each plant; feet ease down.
5. **v16:** never a V in the legs (slide them out instead); speed graphs, not plain sines; the back arm pulls back; the head bends and tilts.
6. **v17:** continuous speed through every turnaround; preview at 60 fps.
7. **In game:** lower the torso slightly so the upper body sits on the legs.

## From the research sweep (2026-11-19)
Reference numbers for the next walk. They do not overrule the approved walks; v22 is installed ([[player-walk-run-v6-howto]]).
- **Arm, bob and track** (movement pack Walk 2, [[movement-pack-v2-study-2026-11-08]]): arm swing +20.6/-17.7 deg relative, with +-11 deg twist and a 4 f lag behind the legs; bob 0.10 stud (0.13 is the forward surge), lowest 10 f after contact and highest 3 f after passing; legs about 7 deg in at the plant; torso yaw +-12.7 with the head cancelling 99 %, roll under +-1.4, side sway 0; torso rests 0.16 stud lowered into the legs. The sword walk swings only the weapon arm and parks the other. Our v22 arms (47.5 / 41.5) and the v17 bob (0.26 total) are about double these numbers. (corrected 2026-11-20, research critic)
- **Never both feet airborne in a walk** ([[cycles-walk-a-g10-discrepancy-analysis-2026-11-08]]): give each leg fixed stance and swing frame ranges so no frame has both feet off the ground, and lock stance feet exactly on the ground. Cycles walk A f16: swings screen-left f8-38 and screen-right f44-63; the lifted foot rises slowly and plants in about 3 f. A 40 f swing gave 16 airborne frames, which reads as a run. Carry the foot-lock correction smoothly through the swing so lift-off never kicks.

## Related
[[smooth-vs-snappy-animation-styles]] · [[stylised-run-howto]] · [[player-run-reference-discrepancies-2026-11-06]] · [[player-run-analysis-2026-11-05]] · no-v-legs · [[stylised-snappy-animation-study-2026-11-05]]

## Sources
[[anim-video-cycles]] · the feedback log

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​