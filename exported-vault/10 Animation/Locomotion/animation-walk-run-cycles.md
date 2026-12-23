---
status: research
type: research
tags: [research, animation, walk-run-cycles]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 25
---

# Walk and run cycles (R15, weighty and readable)

## Key rules (TL;DR)
- Build every walk and run from four key poses per step: contact, down, passing, up. A full walk cycle is two steps (eight key poses, left and right mirrored). Animate the hips first, then legs, then torso, arms and head. ([Ulster walk notes](https://blogs.ulster.ac.uk/b00887991-bdes-animation/2023/11), [Polycount critique thread](https://polycount.com/discussion/comment/2443032))
- Frame counts at 24 fps (sources): 8 frames per cycle is a very fast run, 12 frames per step is a natural walk or brisk run, 16 per step is a slow run or cartoon walk, 24 per step is a natural walk. Film-style walk: 16 frames per step, 32 per full cycle. ([Monmouth handout via search](https://animation.monmouth.edu/instruct/wp-json/wp/v2/posts/351), [SIGGRAPH walking exercise](https://education.siggraph.org/static/HyperGraph/animation/character_animation/walking/walking_excercise.htm))
- Roblox's animation editor runs at 30 fps (timeline shown as seconds:frames). Convert counts before authoring: 12 frames per step at 24 fps is 0.5 s per step, which is 15 frames per step at 30 fps (derived). ([Roblox Animation Editor docs](https://create.roblox.com/docs/animation/editor.md))
- Stance is about 60% of the gait cycle and swing about 40%. Use this as the timing reference for the planted-foot hold in a walk. ([Univ. of Missouri normal gait deck](https://medicine.missouri.edu/sites/default/files/pm-r/Normal_Gait.pdf), [AAPMR normal gait](https://now.aapmr.org/biomechanics-normal-gait/))
- Arms swing opposite the legs and lag the legs by about 2 to 5 frames. This lag is the main anti-stiffness lever. ([SIGGRAPH walking exercise](https://education.siggraph.org/static/HyperGraph/animation/character_animation/walking/walking_excercise.htm))
- Shoulders counter-rotate against the hips, with the hips leading. Pelvis side-to-side sway and rotation read better than large vertical pelvis bounce. ([Ulster run/walk blog](https://blogs.ulster.ac.uk/b00812104/2022/01/07/walk-run-and-mechanics-run-cycle), [Polycount critique](https://polycount.com/discussion/comment/2443752))
- Keep the head mostly vertical with eyes forward, and give it its own small motion so it is not a copy of the hips. ([SIGGRAPH walking exercise](https://education.siggraph.org/static/HyperGraph/animation/character_animation/walking/walking_excercise.htm), [Blender Artists walk thread](https://blenderartists.org/t/walk-animation-cycle/1530228))
- Runs need a crouch on the down pose, a push-off, and a real flight phase: the body never touches the ground between the up and contact poses. ([Ulster run blog](https://blogs.ulster.ac.uk/b00812104/2022/01/07/walk-run-and-mechanics-run-cycle))
- Use cubic easing on body keys and keep easing direction consistent across one continuous motion. Mixed In and Out on the same swing reads as separated. ([Roblox Animation Editor docs](https://create.roblox.com/docs/de-de/animation/editor), [DevForum easing thread](https://devforum.roblox.com/t/need-help-with-an-animation/3150099))
- Match stride to ground speed. A planted foot that drifts means step length and playback rate disagree. ([Blender Artists 459061](https://blenderartists.org/t/how-to-use-stide-bone-with-a-four-legged-creature/459061))
- Loop cleanly: the last frame must equal the first (shifted by one stride), with symmetrical arcs and even key spacing on the Graph Editor. ([Adobe run cycle page](https://www.adobe.com/uk/creativecloud/animation/discover/animation-run-cycle.html), [SIGGRAPH walking exercise](https://education.siggraph.org/static/HyperGraph/animation/character_animation/walking/walking_excercise.htm))

## Details

### Walk: key poses and their jobs
- **Contact** (SIGGRAPH walking exercise, frames 1 and 17 in its 33-frame exercise): hips and shoulders are rotated in opposite directions, legs at maximum extension from the side view, and the arm on the front-leg side is forward. Copy these keys to the loop end.
- **Down** (frame 5 in the same exercise): the lowest point. Hips drop, the front shin rotates forward, the knee bends.
- **Passing** (frames 9 and 25): hips and shoulders are parallel from the top view. The hip on the moving leg is higher. The leg is fairly extended with a slight knee bend, and the heel lifts as weight moves to the ball of the foot.
- **Up** (after passing): the body is highest because the trailing leg rises on its toes to push the body forward. ([Blender Nation fix tutorial](https://www.blendernation.com/2026/05/28/how-to-fix-bad-walk-cycles/) and [Blender Artists thread](https://blenderartists.org/t/walk-animation-cycle/1530228) describe the same high and low points.)
- Frame count example: one exercise uses 16 frames per step, a 32-frame cycle, and a 33rd frame as the loop target. Target of 200 units per step, 400 per cycle, so stride length is double the step (ratio 1:2). ([SIGGRAPH walking exercise](https://education.siggraph.org/static/HyperGraph/animation/character_animation/walking/walking_excercise.htm))

### Frame counts and fps
- Natural walk: 24 frames per step, or 12 per step for a brisk walk (Monmouth, 24 fps). Some sources give 12 frames for a two-step cycle at 24 fps, roughly 1 cycle per second. Unverified by a primary source.
- Stylized or cartoon walk: 16 frames per step, or 8 for a very fast cartoon run (Monmouth, 24 fps).
- Run: 8 frames per cycle is a common fast run, about 3 foot strikes per second at 24 fps (Lynda). A highend3d tutorial uses 20 frames at 24 fps, 10 frames per stride, keys on frames 0, 5, 10, 15, 20. ([Lynda run eights](https://origin-www.lynda.com/Animation-tutorials/Animating-run-cycle-eights/434465/485703-4.html), [highend3d run cycle](https://www.highend3d.com/tutorials/animating-a-run-cycle))
- Frame rate changes the frame count, not the timing: the same motion at 30 fps stretches to 15-frame steps where 24 fps uses 12 (Lynda 12s note). Pick the duration you want in seconds first, then count frames.

### Stride length vs ground speed and foot sliding
- Sliding comes from a mismatch between how far the foot travels per step and how far the body moves. Fix by matching the two, either by changing the body's speed to fit the stride or the stride to fit the speed. ([Blender Artists 459061](https://blenderartists.org/t/how-to-use-stide-bone-with-a-four-legged-creature/459061))
- Unreal's distance matching adjusts playback rate to stop skating, and its default clamp is 0.75 to 1.25 (`play_rate_clamp`). Beyond that, use stride warping: stride scale = locomotion speed / root motion speed (1 = no change, 0.5 halves the stride, 2 doubles it). This is Unreal, not Roblox, but the math carries over. ([Epic distance matching API](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/AnimationLocomotionLibraryRuntim-/UAnimDistanceMatchingLibrary), [Epic pose warping](https://dev.epicgames.com/documentation/en-us/unreal-engine/pose-warping-in-unreal-engine))
- Plan for your game: keep clip-based speed scaling inside about 0.75x to 1.25x of the authored speed. Outside that, author a separate clip rather than stretch one.
- Foot locking: lock the foot control while it is planted until lift-off. A blog reports this fixes many surface issues, including apparent speed. ([ecopeland blog](https://ecopeland.myblog.arts.ac.uk/2020/11/10/polish-pass-constraining-props/))
- Derived for Roblox (not from a source): the default Animate script divides speed by 16 to set playback rate. The clip reads correctly only when its authored stride matches 16 studs per second at rate 1. If your R15 character is scaled or has a different HipHeight, stride changes and so does slide.

### Roblox: how animation speed scales with WalkSpeed
- `AnimationTrack:AdjustSpeed(speed)` sets a playback multiplier (default 1). Duration = Length / Speed. Speed 0 freezes the track. Negative values are not documented. No fade parameter (fade belongs to Play, Stop, AdjustWeight, default 0.1 s). ([Roblox AdjustSpeed docs](https://create.roblox.com/docs/reference/engine/classes/AnimationTrack/AdjustSpeed))
- The stock Animate script's `onRunning(speed)` divides the measured speed by a fixed 16 (default WalkSpeed) and applies it as playback rate. Community reports say the threshold and scale value have changed between script versions, and that a `scale` variable may no longer exist. Verify in the Studio copy you have. ([DevForum: Animate script walk/run threshold](https://devforum.roblox.com/t/2452000), [DevForum: AdjustSpeed not working on default animations](https://devforum.roblox.com/t/adjusting-the-speed-of-an-animation-is-just-not-working/3886584))
- A DevForum reply reports that Roblox's default animations can ignore AdjustSpeed if the animation ID is swapped. Test with your own IDs.
- Setting WalkSpeed to a value far from 16 makes the default walk look fast-footed (high rate) or floaty (low rate). This is the core reason heavy characters look wrong on the stock script.
- Walk-to-run switching follows the speed threshold in `onRunning`. Forum reports of flicker during fast side-to-side input come from velocity dipping below the threshold. ([DevForum: R15 strafing run/walk threshold](https://devforum.roblox.com/t/r15-strafing-runwalk-threshold-change/3020381))

### Arm swing
- Arms swing opposite the legs (counterbalance). Drive the swing from the shoulder: the shoulder moves ahead of the arm before a forward swing, and the arm rotates back in advance of a backward swing. ([Alice quick reference via search](https://www.alice.org/wp-content/uploads/2019/03/BipedWalkCycleQuickReference.pdf) for the opposite-swing principle; [Arts walk-cycle blog](https://xhong.myblog.arts.ac.uk/?p=108) for shoulder-leads-arm)
- Walk: elbow bends on the forward swing and straightens on the backswing. ([Autodesk 3ds Max walk help](https://download.autodesk.com/us/3dsmax/2011/help/files/WS1a9193826455f5ff-40ceff981229d6a8d2c-5e0e.htm))
- Run: arms stay bent at the elbow (not outstretched). Elbows bend out when the opposite leg is far back, and bend forward when it is far forward. Arms are opposite the legs at contact and up poses, close to the body at down, and straighten a little at the break. ([Adobe run cycle](https://www.adobe.com/uk/creativecloud/animation/discover/animation-run-cycle.html), [Ulster run blog](https://blogs.ulster.ac.uk/b00812104/2022/01/07/walk-run-and-mechanics-run-cycle))
- Arm swing lags the legs by about 2 to 5 frames (SIGGRAPH). For a heavy character, lag more.
- No source gave a degree value for elbow or shoulder swing. Keep this an open question and tune by eye.

### Hip and shoulder counter-rotation
- Hips lead the motion; shoulders mirror hips. Hip rotation is around Y (top view) and Z (front view), opposite direction in each half of the cycle. ([SIGGRAPH walking exercise](https://education.siggraph.org/static/HyperGraph/animation/character_animation/walking/walking_excercise.htm))
- The torso's Z rotation runs opposite to the hips to offset the body's imbalance. ([Ulster walk notes via search](https://blogs.ulster.ac.uk/b00887991-bdes-animation/2023/11))
- Run: exaggerate hip bends and have hips and torso twist in time, with the chest animated early. ([Ulster run blog](https://blogs.ulster.ac.uk/b00812104/2022/01/07/walk-run-and-mechanics-run-cycle))
- Pelvis side-to-side sway works; large vertical pelvis bounce looks "stompy" (Polycount, Blender Artists). ([Blender Artists walk thread](https://blenderartists.org/t/walk-animation-cycle/1530228))

### Vertical bob
- The lowest point is at the down or passing pose, the highest on the up pose when the body rises on the trailing toes. Keep it subtle. ([Blender Nation](https://www.blendernation.com/2026/05/28/how-to-fix-bad-walk-cycles/))
- Too little bob reads stiff; too much reads stompy. Reduce the range and smooth the bottom w⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​