---
type: analysis
status: current
tags: [critic, quality-ladder, calibration, animation]
created: 2026-11-06
updated: 2026-12-07
sources: 2
---

# Quality ladder: Animation

**Summary.** The 10 / 7 / 4 rungs for Animation, each a real piece of the creator's own approved or rejected work, graded by his words in the feedback log (line numbers as of 2026-11-06). Use it with [[quality-ladders]]: "make it a 9 like Player walk v17" means every check on the top rung passes, with at most one small note. Score with taste rubric motion vfx; build with [[player-walk-v17-howto]].

**Gap.** Rungs are player locomotion, the domain with the most rounds. Attack clips have an 8 and a 6 to 7 but no clip the creator called a 10 yet.

## The rungs

### 10: Player walk v17

![[ql-animation-10.jpg]]

Source: `player_v17_run.mp4`

Creator: "yup add that walk animation into the game. its perfect." (the feedback log L5548)

What it has:
- 60 fps, one constant loop: no snap back at the end of a swing
- torso turns only slightly; head and torso bump on every step
- back leg kicks back, not up; legs never form a V
- matched to the reference walk by measurement, not memory

### 7: Player gait v12

![[ql-animation-7.jpg]]

Source: `player_v12_run.mp4`

Creator: "finally... looks normal this time ... you're actually getting closer" (the feedback log L5234, L5235, L5236, L5237)

What it has:
- still frames look close to the 10: the difference is in motion, so watch the video
- arm swing right; side view decently accurate
- too much torso sway; no bump on each step
- front view swings like a pendulum; back leg kicks up

### 4: Player run v11

![[ql-animation-4.jpg]]

Source: `player_v11_vs_reference.mp4`

Creator: "looks nothing like the reference" (the feedback log L5124)

What it has:
- static torso (reference swings one side forward, the other back)
- legs do not turn or detach as they are pulled back
- guessed, not measured

## What moves work up a rung

**4 to 7:**
- measure the reference frame by frame and match torso swing and leg turn
- side view must overlay the reference within a few degrees

**7 to 10:**
- remove pendulum sway; add a bump up the body on every footfall
- smooth graphs at 60 fps: no reversal snap at the ends of a swing
- back leg kicks back; check the front view, not just the side

## Other examples on the same ladder

- **8: Gait v16.** "near perfect" but "too snappy": snaps back like forward-reverse-forward. Video player_v16_run.mp4 (30 fps). (the feedback log L5516, L5517)
- **4: Run v8.** hunched, forearm across the belly: "like someone's trying to hold it in". Video player_v8_walkrun.mp4. (the feedback log L4963)
- **8: Attacks: Berserker v4 and Alley Cat v4.** Berserker v4 "looks good, install it" (8); Alley Cat v4 "the one flowing combo works" but "too inconsistent and jittery" (6 to 7). Videos in the motion-vfx-reference-index. (the feedback log L4873, L5890, L5895)

## Related

- [[quality-ladders]], taste rubric motion vfx, [[creator-critic-howto]], [[golden-images]], [[rejection-log]]
- [[player-walk-v17-howto]], art reference index, motion vfx reference index

## Sources

- the feedback log
- self analysis log

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-quality-gate]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​