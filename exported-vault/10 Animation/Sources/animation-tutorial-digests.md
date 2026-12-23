---
status: research
type: research
tags: [research, animation, walk-cycle]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 18
---

# Walk, run, idle and weight tutorial digests (24 fps walk focus)

Digests of the walk-cycle, run-cycle, idle and weight tutorials that could be opened or read in this pass. Each recipe is the author's own frame plan, reduced to numbers. Where a source gives no number, the entry says so. Companion to [[animation-learning-resources-catalog]], which ranks the same resources; this note adds the step lists. Blender-side bake steps are in [[blender-bake-master-process]].

## Key rules (TL;DR)
- Four poses per step (contact, down, passing, up) at a 3-frame spacing gives 12 frames per step and 24 frames per full cycle. Almost every source agrees on this.
- Blender sources number from frame 1 (contact at 1, 13; down at 4, 16; passing at 7, 19; up at 10, 22). Roblox's tutorial numbers from frame 0 (contact at 0, 12; low at 3, 15; passing at 6, 18; high at 9, 21). Same spacing, offset by one frame.
- Roblox's own walk tutorial sets the clip to 24 fps. The Roblox Animation Editor docs say the timeline runs at 30 fps. Check which one your Studio build uses before you time anything.
- Loop closure: a copy of frame 1 at the last frame plus an End frame of 25 can hold one pose for an extra frame. The Tuts+ source ends its 41-frame cycle at frame 40 for this reason. (Inference from that source; not stated in the others.)
- Key the feet and hips first. Arms and head come after the lower body is correct.
- Pose the planted leg with a small knee bend at contact. A fully straight leg pops (iRendering DT Puppet).
- Use linear interpolation on the foot height curve so toes do not sink between keys. Ease the hips and arms.
- Copy poses to the second half with Paste Flipped Pose instead of keying from scratch (iRendering, Wikibooks, Garagefarm).
- For forward travel, animate in place and move the root at a fixed stride. The NLA source gives stride = grid squares between the toes in pose 1 x grid scale x 2.
- Roblox: key every limb, including hands and head. A DevForum thread found that missing hand and head keys let default walk bobbing show through.
- Roblox locomotion should play at Movement priority. Default walk and idle sit at Core, the lowest.

## Details

### Tutorial digests

Each entry: recipe (numbered), link, verdict.

#### 1. iRendering: Creating a walk cycle in Blender (Sep 2024, DT Puppet rig)
1. Rig: DT Puppet body-mechanics rig (linked file DT_Puppet_Rig). Work in Pose Mode.
2. Scene: 24 fps, frame range ends at 25 (author's setting; frame 25 is a copy of frame 1).
3. Keying: set keying channel to LocRotScale, turn on auto-keying (red record button).
4. Frame 1: contact. One heel planted, that leg almost fully stretched with a small knee bend. Select all (A) and key.
5. Frame 13: copy the frame-1 pose, paste at 13, flip so the back foot is forward (duplicate the planted foot's location and rotation values).
6. Frame 25: copy frame 1, paste at 25 (loop close).
7. Frames 4 and 16: down. Body at its lowest, weight on the support leg. Back toes fixed, back heel lifted. Head and upper chest rotated slightly back.
8. Passing and up poses: no frame numbers given. Passing is the halfway point with the back leg off the ground and its knee bent; arms at the sides. Up is the highest hip point, slightly above the contact hip height.
- Mistakes: straight leg at contact pops; lifting the whole back foot in down pose (lift the heel only); putting the up pose at contact hip height; forgetting Pose Mode.
- Link: https://irendering.net/creating-a-walk-cycles-animation-in-blender-with-irender/
- Verdict: good numeric start for contact and down; the passing and up timing is missing. Use with entry 2.

#### 2. iRendering: Advanced tips for walk cycles (Jul 2025)
1. Film yourself or use reference (BVH or FBX mocap) and note hips, shoulders, arms and head.
2. Block five poses on a 24-frame cycle: contact 1 and 13; down 4 and 16; passing 7 and 19; up 10 and 22. Work pose to pose in the Dope Sheet or Action Editor.
3. In the Graph Editor, ease in and out. Legs can stay snappier; hips and arms should flow.
4. Add overlap on arms, hair and clothing. No frame offset given.
5. Clean up tangents: Ctrl+T to flatten or auto-smooth, then Clean Channels or Simplify F-Curves to remove jitter.
6. Drive the pelvis: side-to-side weight shift, small tilt and rotation each step, hips slightly ahead of the body.
7. Counter-rotate the shoulders (contrapposto). Head follows with a small delay (no value given).
8. Loop: last frame matches the first; apply the Cycle modifier to the F-Curves if needed.
9. Animate in place, then move the root or use a path constraint for travel.
10. Play and scrub the loop, checking contact timing and rhythm.
- Mistakes: legs only with no pelvis; linear interpolation (robotic); abrupt follow-through; stiff neck; mismatched first and last frame; sliding feet; unsimplified jitter.
- Link: https://irendering.net/advanced-tips-for-walk-cycles-in-blender/
- Verdict: best general checklist for the 24-frame plan. No numeric handle or delay values.

#### 3. Wikibooks walk cycle (German; Blender 2.42a era)
1. Action name WalkCycle. Keys: frame 1 contact (right front), 4 down, 7 passing, 10 up, 13 contact (left, flipped from 1), 16 down, 19 passing, 22 up, 25 contact (copy of 1, loops).
2. Animated channels: Foot R/L (LocRot), Ankle R/L (Rot), Toes R/L (Rot), Hip (LocRot).
3. Key with I, then Avail, so only existing channels get keys.
4. Arrow keys jump 10 frames by default; the Steps value in the playback buttons changes this.
5. Lower the Hip in contact so the feet touch the floor.
6. At frames 8-9 and 20-21 the knee bent too far. Fix: a Limit X rotation constraint on the left leg bones.
- Mistakes: FollowPath constraint makes feet slide; a stride bone is needed.
- Link: https://de.wikibooks.org/wiki/Blender_3D/_Tutorials/_Armatures/_Walk-Cycle
- Verdict: clear frame table and channel list. Very old (2.42a) and the menus are gone. Use the frame plan, not the UI steps.

#### 4. Tuts+ (Karan Shah): Walk cycle with Rigify (older article; the page summary dates it to about 2012)
1. Meta-rig: Add > Armature > Human Meta-Rig. Enable X-Ray. Scale in Edit Mode with pivot at 3D cursor (period), then back to median (comma).
2. Enable X-axis mirror (T panel). Keep knees slightly forward-bent.
3. Generate Rigify. Skin with Ctrl+P > Automatic Weights. Check all major bones in weight paint including fingers.
4. Turn both legs to IK in the N panel. Disable Inherit Rotation on the head bone.
5. Action Editor, record on. Frame 1 base pose: left foot forward, arms opposite, hips twisted, shoulders counter-rotated. Copy pose.
6. Frame 4: foot flat on ground; main torso bone pulled down slightly.
7. Frame 11: half-step, torso up, foot lifted.
8. Frame 21: flip-paste frame 1. Frame 24: frame 4 tweak on the other side (flip-paste). Frame 31: flip-paste frame 11. Frame 41: duplicate of frame 1.
9. Set End to 40, so frame 41 does not hold. Scaling the cycle to 28 frames (End 27) moves every key; re-check poses after scaling.
- Mistakes: automatic weights need cleanup; version terms are old.
- Link: https://design.tutsplus.com/tutorials/create-an-animation-walk-cycle-in-blender-using-rigify--cg-17812
- Verdict: the only source that explicitly fixes the End frame to avoid a held loop frame. Good Rigify rig steps, old menu names.

#### 5. Trinity NLA walk cycle (older Blender manual copy, NLA based)
1. Clear the armature's active action before adding NLA strips (keys override strips).
2. Make a nearly straight PATH on the ground plane; parent the character to it.
3. Key contact at 1, recoil at 11, high at 21 (10-frame spacing). Let Blender generate passing. Paste Flip Pose for the mirror.
4. Add WALKCYCLE as an NLA strip, press N, Use Path, enter STRIDE.
5. STRIDE = grid squares between toes in pose 1 x grid scale x 2 (example 7.5 x 1.0 x 2 = 15 BU).
6. Path Speed curve: two points at the same Y create a pause. Pause at frames 40-60 for a speed curve, frames 78-112 for a STAND_STILL strip (34 frames).
7. Overlap a WAVE_HAND strip last in the stack so it overrides arm keys.
- Mistakes: wrong STRIDE makes the character slide; without lifting the feet the cycle looks like a slide; a pause freezes one foot in the air unless STAND_STILL covers it; erasing NLA keys is permanent (convert to strip first).
- Link: https://cs.trinity.edu/~jhowland/blender-documentation/x6045.html
- Verdict: best stride formula. Use it for travel distance, not for posing.

#### 6. Garagefarm: Walk cycle, easy steps (beginner)
1. Contact poses at frames 0, 12 and 24.
2. Down, passing and up poses at 3-frame spacing between them (inferred: down 3, passing 6, up 9).
3. Block key poses first, then mirror to the second half with Blender pose mirroring.
4. Refine in passes: arm sway, head bounce, weight.
5. Use reference footage for timing.
- Link: https://garagefarm.net/blog/walk-cycle-easy-steps-to-animate-walking-animation-for-beginners
- Verdict: a 0-based version of the same plan. Use it as a cross-check.

#### 7. Roblox official: Create character animations (R15, Rthro)
1. Clip Editor: Avatar tab > Clip Editor, select the rig, name the animation, Create.
2. Gear icon > Frame Rate: 24 fps.
3. + > Add All Body. Right-click the top bar under the timeline > Add Keyframe.
4. Contact (frame 0 implied, not stated): upper torso slightly forward, left leg bent with foot slightly raised, right leg bent with toes on the ground. Arms slightly bent, opposite.
5. Low (frame 3): torso sharply bent forward, head down. Left leg near 90 degrees with foot flat. Right leg nearly straight behind, sole angled up. Lower torso down until the left foot is level. Arms closer to the waist.
6. Passing (frame 6): torso about 90 degrees to the ground. Left leg nearly straight, foot flat. Right leg about 45 degrees. Lower torso up. Arms fall to the sides.
7. High (frame 9): torso slightly back, head up. Left leg nearly straight, foot almost perpendicular. Right leg near 90 degrees in front. Lower torso slightly up.
8. Right step: contact 12, low 15, passing 18, high 21 (mirror of 0-9).
9. Test: loop button; play; gear > Playback Speed 0.25x or 0.5x; View > Show View Selector (14 faces).
10. Publish: ellipsis > Publish to Roblox; copy the asset ID from the copy icon.
- Warnings: unpublished animations live only in the place file. Saving the animation does not save the game. Smooth is not always right; a clumsy character may need choppier motion. Poses are a first pass.
- Link: https://create.roblox.com/docs/en-us/tutorials/use-case-tutorials/animation/create-an-animation
- Verdict: the Roblox-native walk recipe with real numbers. Use it as the Studio baseline.

#### 8. Roblox Animation Editor reference (not a tutorial, but the settings source)
1. Timeline: 30 fps shown as seconds:frames. Default clip length 1 second (1:00).
2. Easing style: Linear (default), Constant, CubicV2, Elastic, Bounce. Easing direction: In (default), Out, InOut.
3. Optimize Keyframes: automatic when 3 or more consecutive keys share a value (middle keys removed). On demand via ellipsis > Optimize Keyframes, then a slider and OK.
4. Looping: duplicate the first keyframes and place them at the end. Looping does not interpolate from the last key back to the first.
5. Set Animation Priority (ellipsis): Action4 > Action3 > Action2 > Action > Movement > Idle > Core (highest to lowest).
6. Save stores a KeyframeSequence in ServerStorage. Move to ReplicatedStorage for clients.
7. Replacing a default animation: rename the final key to End (case-sensitive).
8. Publish: ellipsis > Publish to Roblox; enter title; choose group in Creator if needed; Submit.
- Link: https://create.roblox.com/docs/animation/editor
- Verdict: required reference for every number above. Conflicts with the 24 fps setting in entry 7 (see Open questions).

#### 9. Cascadeur Roblox R15 lesson (vi⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​