---
status: research
type: research
tags: [research, animation, polish, overlap, secondary-motion, cleanup]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 14
---

# Polish passes: from a correct walk, run or idle to a great one

Scope: the order of polish passes, the specific techniques with numbers, how to review each pass, beginner fixes for "stiff", "robotic", "floaty", "swimmy", "jittery" and "sliding feet", time budgets, and how to map them onto a blocky R15 with few joints. Context: animation playbook your game (the walk v3 plan), [[animation-default-r15-keyframe-data]] (measured Roblox default ranges), [[animation-tutorial-digests]] (blocking recipes, 24 fps plan), [[animation-heavy-walk-breakdowns]] (weight and heavy-walk breakdowns).

**Evidence quality, up front.** The web budget ran out after 8 searches (target was 15 to 30), and only the first 8 returned results. I did not open pages in full; everything below comes from search snippets, plus the four vault notes. Several search results were vendor blogs, a Scribd upload, or playbook-skill pages (low authority). Items marked **(S)** are sourced from a snippet or vault note. **(E)** is my estimate and needs a Studio or Blender test. Nothing here is verified in Studio.

## Key rules (TL;DR)
- **Order: block, spline, offset and overlap, secondary, exaggerate, clean up.** Polish does not come before the big poses and timing are right. Fix timing before arcs, because arcs have to be redone if timing moves (S, Ostergar talk summary).
- **Keep tangents stepped or constant only during blocking.** Switching to smooth tangents after a block can make inbetweens differ from what you planned (S, Polycount thread). Spline in the graph editor with Bezier, auto clamped handles (S, Blender manual).
- **Spline the centre of mass (waist / LowerTorso Y and the root) first**, since it drives everything else (S, art-school blog).
- **Arms, hands and feet travel on arcs, not straight lines.** Joint rotation makes every attached point move on an arc around that joint (S, arc sources). Straight-line arm paths read as mechanical.
- **Use a 1 to 3 frame lag for each child in a chain** (waist, then chest, then neck, then head; shoulder, then elbow, then wrist). Hair and tails get the longest lag (S, student offset project and Animation Mentor method; E on exact frame numbers).
- **Break symmetry.** Left and right should not do the same thing with the same timing (S, Williams book contents on twinning). Vary the second step, the arm swing amount, and the head timing.
- **Holds need small motion.** A still pose reads dead, so add a slow drift or breath (E, no fetched source; see gaps).
- **Clean up last, and keep the fewest keys that give the effect.** Simplify or Clean Channels at the end (S, Blender manual and art-school blog). Roblox auto-removes runs of 3 or more identical keys, so test holds after cleanup (vault, Roblox Animation Editor docs).
- **Review each pass with a black silhouette and a loop**, not only in colour. One change per pass, then re-check (S, Lango checklist summary and diagnostic guide).
- **On a blocky R15, the lag and overlap live on waist, neck, shoulder, elbow and wrist.** Those are the joints that carry life (E, mapping in the last section).

## Details

### 1. Pass order
| Pass | Goal | What to check before moving on | Source |
|---|---|---|---|
| 0. Reference | Gather a reference clip or film yourself | Know the weight and the timing you want | (S) Viggle and Ostergar summaries |
| 1. Blocking | Key poses and timing, rough, stepped or constant tangents | Loop reads correctly as a silhouette; contact, down, passing, up present (see [[animation-tutorial-digests]]) | (S) |
| 2. Splining | Switch to smooth interpolation, COG first, then limbs | No inbetween pops; no unwanted slow-ins that feel dead | (S) |
| 3. Arcs | Curve hands and feet, and the knees and elbows, on their paths | Arms and feet trace curved paths, not straight segments | (S) |
| 4. Offset and overlap | Stagger children behind parents | Chain order is correct: waist, chest, neck, head | (S) and (E) for numbers |
| 5. Secondary | Small motion on held or passive parts: breath, weight shifts, twist, knee flop, toe lift timing | Motion stays small and does not fight the main read | (S) Williams walk tips |
| 6. Exaggeration | Push the read (lean, arm swing, bob) only where it helps the silhouette | Black-silhouette and phone thumbnail still read | (E) |
| 7. Cleanup | Simplify keys, check holds, check loop seam | Frame 1 and last frame match; no tiny jitter; no lost holds | (S) |

Notes on the order:
- Some sources (Ostergar) say polish comes after the acting is settled. Lango's checklist (per its summary) says to preview on a loop, note every issue, fix, and repeat until nothing new shows up (S).
- For Roblox, the Animation Editor's Optimize Keyframes may remove middle keys automatically. Run cleanup on the final version only (vault, [[animation-editor-and-plugins]]).

### 2. Splining and arcs
- **Switch interpolation, not the keys.** Blender: Bezier with Auto Clamped handles is the default and gives smooth curves; Automatic handles only where you want overshoot (S, Blender manual). Constant is for blocking only (S).
- **Hips and arms ease; legs can stay snappier.** (S, iRendering advanced tips; this is the walk-specific version of the pass.)
- **Arc types** (S, arc sources): circular arcs for elbows and knees pivoting; parabolic arcs for jumps and throws; S-curves for spine and whip motion; figure-eight for hands in a walk, with feet following a flatter version. The vault's walk notes already use a figure-eight-like arm path in [[animation-armored-commander-gait]].
- **Hand and foot arc, rough numbers** (E): a forearm swing in a walk should pass a few centimetres (about 0.1 to 0.2 studs at the wrist on a 5.4 stud rig) outside a straight line at mid-swing. Check it with a motion path, not by eye.
- **Bezier handle curvature is hard to control by hand** (S, forum). Easier method: keep a few extra keys near the peak and adjust timing rather than handles.

### 3. Offset and overlap: frame numbers
- **Offset in time, not by moving keys one by one.** Offsetting curves in time keeps the shape and changes the lag (S, Maya curve-offset tutorial).
- **Children lag parents by 1 to 3 frames.** A student project offset keys by one or two frames for overlap (S, tapatalk offset thread and the squash/stretch project). The vault playbook uses 2 to 5 frames for arms (S, animation playbook your game). Conflict: see the conflicts section.
- **Drag hierarchy:** parts farther from the root lag more; fingers and hair get the most drag (S, playbook skill). Mass, flexibility and surface area change the amount (S).
- **Suggested lag stack for a biped walk** (E, based on the S ranges): pelvis and LowerTorso lead; UpperTorso +1 to 2 frames; shoulders +2; upper arm +3; forearm +2 more; hand +1 more; neck +2; head +2 to 3 (the vault's head lag of 2 to 3 frames is consistent).
- **Stop overlap before it floats.** Too much overlap reads floaty; too little reads stiff (S, Animation Mentor method summary).

### 4. Secondary action and successive breaking
- **Successive breaking:** each joint moves slightly after the one before it (S, art-school blog). Examples in the Williams book's "Breaking Joints to Give Flexibility" section (S, table of contents only).
- **Walk-specific tips from Williams (via a course sheet)** (S, secondary notes, not the book text): lean the body; twist the body with shoulders and hips opposed; flop the knee in or out; delay the foot and toe leaving the ground until the last instant.
- **Overlapping action** (S, Williams section): after the main action stops, parts keep moving for a short time before settling. Keep the settle short for a light character and longer for a heavy one (E, pairs with [[animation-weight-and-character]]).

### 5. Breaking symmetry
- Vary the second step: a different knee bend, a different lean, slightly different timing (E). Williams' section on "Symmetry or twinning" is the cue (S, table of contents).
- Vary arm swing side to side by 10 to 15 percent (E). Keep the rig symmetric in the rest pose so the asymmetry is an animation choice.
- Use an odd total key count (for example 25 frames at 24 fps including the loop frame) only if you have checked the loop seam (E, see the conflict on loop endings below).

### 6. Micro-motion on holds
- A held pose needs small motion: a breath, a slow shoulder drift, a weight shift (E). Example for a blocky R15: UpperTorso Z drift 1 to 2 degrees over 2 seconds, Head Y drift 2 to 3 degrees, waist Y bob of a few hundredths of a stud. The vault's idle note gives breath at 4.0 to 4.5 s with chest pitch 1.5 degrees (E from animation playbook your game, section 6).
- The Roblox default idle has asymmetric legs and head look-arounds up to 44 degrees left and 56 right (S, [[animation-default-r15-keyframe-data]]). That is the baseline for "not dead".

### 7. Easing choices
- Roblox: CubicV2 is the smooth option; Linear is the default and reads mechanical (S, vault and Roblox Animation Editor docs).
- **In/Out direction conflict** (see conflicts). Test a two-pose bar before using a table.
- Pattern from the playbook (S): CubicV2 InOut on torso and pelvis; knees In on lift and Out on contact (soft landing); arms InOut with lag.
- Floaty fix: more ease-in at the start, stronger ease-out at stops, short settle oscillation (S, playbook skill and Lottie bouncing-ball tutorial).

### 8. Exaggeration
- No fetched source gave numbers for exaggeration on a game character. The vault's default walk data is the baseline (S, [[animation-default-r15-keyframe-data]]): thigh about -57 to +102 degrees, knee to -118, torso lean 13 to 26 degrees, bob 0.66 studs.
- Rule (E): exaggerate only the joints that define the silhouette (thigh, torso lean, head counter-pitch, arm swing). Leave the hands alone.
- Test: the black-silhouette and phone-thumbnail check from animation playbook your game (rule 14).

### 9. Review per pass
| Pass | How to review | Pass criteria |
|---|---|---|
| Blocking | Scrub the loop at 0.25x and 0.5x (Roblox Clip Editor) | Each pose reads; timing reads as weight |
| Splining | Play at full speed; toggle smooth and stepped | No new pops; no lost contact poses |
| Arcs | Show motion paths for hand and foot | Curved paths; no straight segments |
| Offset | Turn each child joint off and on | Child clearly follows parent; no more than 3 frames behind |
| Secondary | Freeze the frame at peak and at hold | Motion is visible but small |
| Exaggeration | Silhouette and thumbnail | Read holds at phone size |
| Cleanup | Loop seam and holds; screenshot before and after | No seam pop; no jitter; holds survive |

Review rule (S): record the loop, note every issue, fix them, and repeat until nothing new shows up (Lango checklist summary). Then take the self-review screenshot the global rules require.

### 10. Beginner fixes for common faults
| Fault | Likely causes | Fix (first things to try) |
|---|---|---|
| **Stiff** | No arcs; linear easing; all joints same timing; no overlap; no secondary (S, diagnostic guide) | Add arcs; CubicV2 on all joints; 2 to 3 frame lag on arms and head; add elbow flex and knee bend |
| **Robotic** | Linear or constant interpolation; twinning (both sides identical); no micro-motion | Spline all curves; break symmetry; add holds with drift (S, forum thread) |
| **Floaty** | Too much ease-in on falls; no ground contact; long hang time; no weight | Ease-in on fall, ease-out at stops; shorter hang; heavier contact holds; reduce overlap (S, playbook skill) |
| **Swimmy** | Too much lag on arms and head relative to the body; root drift; upper body moves with no feet grounding it (E) | Cut lag to 1 to 2 frames on hands and head; lock the waist bob to the contact frames; check the root path is straight |
| **Jittery** | Noise on keys; overshoot from auto-tangents; too many key⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​