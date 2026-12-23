---
type: analysis
status: current
tags: [animation, reference-study, self-analysis, timing, balance, alley-cat]
created: 2026-11-06
updated: 2026-12-07
sources: 6
---

# Golden-standard restudy: what the R6 clips do right, what I do wrong, and how to fix it

**Summary:** the creator asked for a restudy after Alley Cat v4 (round 4w): "close", but the run is too fast, the timing is too inconsistent and jittery, the knee "just puts the leg out", and some hits land sideways. This page compares the four Blender R6 clips (08181, jumpkick, 032591, 0325141), plus real photos of a knee strike and a galloping cat, with my v4. Evidence pages: [[anim-video-08181]], [[anim-video-jumpkick]], [[anim-video-032591]], [[anim-video-0325141]]. Balance rules: [[biomechanics-and-balance-master-sheet]].

## 1. What the references do right

### Timing: a steady, readable rhythm
- **Every attack has the same four-part shape, and the parts are long.**
  - 08181 (lunge punch): wind-up 8 f, moving hold 14 f, strike 5 f, **held contact about 30 f**, pull-back 5 f, recoil 8 f, settle 13 f. That's about 85 f (1.4 s) for one blow.
  - jumpkick: anticipation 16 f, attack 16 f, follow-through 15 f, recovery 30 f. About 77 f for one kick.
- **Only the strike is fast.** It's 5 f, not 1 to 2, and it covers a huge distance (a 180° body turn plus a lunge). The speed comes from distance per frame, not from cutting frames.
- **The contact pose is held long enough to read**: 20 to 30 f of moving hold that creeps forward 1 to 2° a frame.
- **Recovery is the slowest part** (13 to 30 f) and eases out. A small recoil (a lean back past the guard) comes before the settle.
- **The spacing is regular.** Beats repeat at similar lengths; nothing lands at random gaps.

### Poses: balanced, clear, facing the target
- **The line of action flips** from a C leaning away (wind-up) to a straight diagonal toward the target (strike). The diagonal runs from the back foot through the fist or foot.
- **Every strike lands square to the target.** The 08181 lunge, the 032591 knee and the jumpkick contact all put the striking line straight at the target, and the hips face it. Spins happen *before* contact, not during the held hit.
- **Stances are wide** (feet 1.5 to 2 widths apart), the knees are bent, and the back leg is straight behind in lunges.
- **The knee (jumpkick f30-f34, 032591 at 13.5 s):**
  - The body stacks up tall and upright, or leans slightly back.
  - The knee leg drives forward and up to horizontal or above, its end pointing at the target's chest.
  - The other leg hangs straight under the hips, often just off the ground (a hop).
  - The arms fling out wide or pull the target down.
  - It is compact: the leg is folded *up* into the target, not stuck *out*.
- **The real knee-strike photo** (Muay Thai pad drill, Wikimedia Commons) agrees:
  - The torso leans back about 20° and the hips thrust forward.
  - The thigh drives up past horizontal into a chest-high pad.
  - The standing leg is straight, up on the ball of the foot.
  - One arm swings down and back as a counterweight; the other guards up front.

### Running (Muybridge, galloping cat)
- **Two shapes alternate.**
  - Extended: front legs reach far forward, hind legs stretch far back, the body long and flat.
  - Gathered: hind legs land up under the chest near the front paws, the back curled.
- **The stride is long:** 1.5 to 2 body lengths per cycle, with a clear flight phase. The cadence is low next to the distance covered.

### General
- **Moving holds everywhere:** nothing freezes, but nothing jitters either. Changes are smooth, except the 1-frame pops that start a wind-up.
- **Grappling (0325141):** low, wide bases with constant contact. Bodies stay connected through the move.

## 2. What I do wrong (v4 against the above)
| Reference does | v4 does | Effect the creator saw |
|---|---|---|
| ~75 to 85 f per attack, contact held 20 to 30 f | 5 hits in 69 f (240 to 309), contact held 0 to 4 f | "too jittery", hard to read |
| Regular beat lengths | Hit gaps of 15, 11, 17, 26 f | "the timing is too inconsistent" |
| 5 f strikes covering big distance | 2 f strikes | Snaps that read as twitches |
| Strike lands square, spin before contact | The upswing lands at yaw 40, the swipes at ±28 | "the hit lands... sideways" |
| Knee folded up (thigh above horizontal), torso upright or leaning back, small hop, arms flung or pulling | Thigh straight out at -102, torso hunched forward 22°, both hands clinching, flat-footed | "you just kind of put the leg out" |
| Gallop: about 2 strides a second, 1.5 to 2 body lengths each | 4.3 strides a second (a 14 f cycle), 2.1 studs each | "too fast... there should be more strides" |
| Pillar-style effects with layers, a core and black accents | The roar aura: flame tongues and spirals | "still needs an upgrade" |

## 3. Reflection: why, and what changes
- **I optimised for "snappy" by cutting frames.** The references get snap from distance per frame and from holds *around* the strike. Fix: strikes 3 to 5 f, contact held 6 to 10 f, and a consistent beat.
- **I built the knee from a word, not a picture.** Fix: the creator's new rule, a real photo first ([[standing-rules]]). The knee is now built from the photo and jumpkick f30-f34: torso back 14°, thigh up to -120°, a 0.45-stud hop, one arm back and one forward, the standing leg twisted out.
- **I let the body's yaw run through contact,** so the spin and the hit share frames. Fix: the facing is square (within about 15°) on the contact frame, and the turn happens in the wind-up and the follow-through.
- **I tuned the gallop for speed, not stride.** Fix: a 28 f cycle with the same ground speed, so each stride is twice as long. Extension and gather go to the extremes in the Muybridge photo.
- **I made the roar effect up instead of copying a proven breakdown.** Fix: the creator's choice, [[golden-pillar-cutscene-vfx-breakdown]], toned down and recoloured per skin:
  - crawling lightning in the charge;
  - a 2-frame white burst;
  - a column with a core, streaks that change every 2 f, dark burn marks, tilted swirl crescents, outward zigzags and single-frame black spindles;
  - then a fade.
- **Process:** check the beat spacing numerically before rendering (list the hit frames and the gaps), as the balance check already does for poses.

## Related
- **Hub:** [[hub-job-animation]] (start list, and the groups "Make an attack" and "Snappy study"). Come back here before any attack, idle or run.
- **Read with:** [[stylised-snappy-animation-study-2026-11-05]] (the master style page), [[biomechanics-and-balance-master-sheet]] (balance), [[smooth-vs-snappy-animation-styles]] (runs and loops), [[snappy-showcase-animation-howto]].
- **Applied in:** alleycat attacks howto (v5 and later).
- **Rules from it:** [[standing-rules]] ("Real photo first", "Face the target on contact", "Balance in every pose").
- **Range of motion and the posing formula (round 4x, the creator's R6 stills):** [[r6-range-of-motion-formula]].

## Sources used
[[anim-video-08181]] · [[anim-video-jumpkick]] · [[anim-video-032591]] · [[anim-video-0325141]] · [[golden-pillar-cutscene-vfx-breakdown]] · the feedback log (round 4w) · Wikimedia Commons: Muay Thai knee-strike pad photo; Eadweard Muybridge, *Animal Locomotion*, galloping cat plates.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​