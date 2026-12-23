---
status: research
type: research
tags: [research, animation, testing-iteration]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 27
---

# Testing, debugging and iterating animations

Scope: how to find out why an animation looks wrong in game when it looked right in the editor, how to measure and preview it in Studio, how to turn vague feedback ("stiff", "floaty") into parameter changes, and how to keep an iteration loop repeatable. Foundations live in [[animation-principles-for-games]], Blender-side technique in [[animation-blender-workflow-techniques]], and track priority in [[animation-priorities-layering]]. This note goes deeper on the testing loop and does not restate those.

Confidence labels: **[official]** = Roblox Creator Docs or API reference; **[forum]** = DevForum thread or community answer (anecdotal); **[heuristic]** = practitioner advice or my own proposal, not verified in Roblox.

## Key rules (TL;DR)

- Before anything else, check the animation's **Priority** in the Animation Editor. Roblox's default Animate script can reset custom tracks to Core, and Core loses to walk and idle. **[forum]** / **[official]**
- Priority order (highest first): Action4, Action3, Action2, Action, Movement, Idle, Core. Core (1000) is reserved for default and catalog animations; Idle through Action4 are for developers. **[official]**
- Within one priority, tracks blend by weight; a higher priority overrides per joint; evaluation stops once a joint's total weight reaches 1.0. **[official]**
- Every moving part must be joined by a **Motor6D**. Welds do not show in the Animation Editor, so a welded limb will "not move" in the editor or in game. **[official]** / **[forum]**
- Keep the rig's root part (HumanoidRootPart for characters) anchored when posing in the editor. **[forum, old]**
- Test in Studio with the **Client/Server** view and on a dummy using the same rig, not only on your own character. **[official]** / **[forum]**
- Before blaming the animation, check for a second script playing a competing track on the same Animator. **[forum]**
- Easing is per keyframe (style plus direction). Linear is the default; Constant jumps between keys. Direction only matters for non-symmetric styles, and Roblox's In/Out naming is reversed from most tools. **[official]**
- Use Keyframe Optimize only after the motion is final, and play back the result before clicking OK. **[official]**
- Turn vague words into one or two parameter changes, change one thing per iteration, and save a numbered version before each change. **[heuristic]**

## Details

### 1. Why an animation looks wrong in game but right in the editor

Work through this list in order. Most cases are in the first four rows.

| # | Suspect | What you see | Check | Source tier |
|---|---|---|---|---|
| 1 | Priority too low (Core or Idle) | Walk or idle overrides your custom pose; the sword swing or emote only partly plays | Animation Editor priority field; then the Output window and a print of `track.Priority` at runtime | [official] enum; [forum] symptom reports |
| 2 | Default Animate script resets priority | Priority set to Action in editor, but behaves like Core in game | Look in StarterCharacterScripts/Animate for a line that sets the priority to Core. A forum fix is to copy Animate into StarterCharacterScripts and remove that line | [forum] |
| 3 | Competing tracks | Two poses fight or flicker; the pose changes when you start moving | List `Animator:GetPlayingAnimationTracks()` at the moment of the glitch. Stop the extra track, or raise your track's weight | [forum] |
| 4 | Missing or welded joint | One part (often a hand or a hat-attached part) never moves | Confirm a Motor6D exists for every animated part, and that the part names match the R15/R6 layout | [official], [forum] |
| 5 | Editor-only rig assumptions | Pose looks right in the editor but a joint is offset in game | Compare the Motor6D C0/C1 values with a fresh default rig; avoid Transform edits that the Animator overwrites | [forum] |
| 6 | Easing not applied as expected | Motion looks linear or jumps in game | Re-check each key's EasingStyle; Constant removes interpolation entirely | [official] |
| 7 | Speed scaling | Motion looks slower or faster than the reference, or foot timing drifts from movement | Check `AdjustSpeed` on the track and any speed multiplier in your scripts. Speed is a multiplier on the authored timing | [official] (AdjustSpeed exists) |
| 8 | Replication | Other players see a different or no animation | Load and play the track from the owner's side, and verify that the Animator exists on the server before clients load tracks. See the replication section | [official] API note; [forum] |
| 9 | Framerate | Fast keyframe flicker appears on some devices and not others | Avoid single-frame flicker; treat very fast keys as unreliable across platforms. A Roblox staff reply says experiences run at different framerates on different platforms | [forum] |
| 10 | Looping mismatch | Loop works locally but not for other clients | Set Looping in the Animation Editor rather than only in code. This is a forum report | [forum] |
| 11 | Upload changes or third-party plugins | Animation looks different after upload, or after an import from another tool | Re-open the uploaded asset and compare keyframes. A forum report blames a third-party animator plugin for dropping a property it does not understand | [forum] |

**Diagnostic order I recommend:** (1) print the playing tracks and priorities; (2) confirm the Animate script is not overriding priority; (3) confirm all joints are Motor6D; (4) play the same track on a dummy; (5) only then look at timing and easing.

### 2. Priority and weight (what to print when debugging)

- Each track has Priority, a read-only current weight (WeightCurrent), and a target weight (WeightTarget). Changing weight does not apply instantly; WeightCurrent moves toward WeightTarget over a fade time. **[official]**
- `TimePosition` only moves the playhead while the track is playing. If a set position appears ignored, check that the track is playing. **[official]**
- `AdjustSpeed(0)` freezes a track; setting `TimePosition` then lets you inspect one exact frame in game. **[official]**

Debug overlay idea (not verified as a template): each frame or each second, loop over `Animator:GetPlayingAnimationTracks()`, sort by Priority, and print or draw Name, Priority, WeightCurrent, WeightTarget, TimePosition and Speed. Show it only in Studio (`RunService:IsStudio()`) and remove it before publishing. The method `GetPlayingAnimationTracks` is named in the Animator reference, but I did not confirm its exact behavior from a source, so check the API page before relying on it.

### 3. Preview tools in Studio

- **Animation Editor playback.** Play with the Play button or the Spacebar. The Looping button makes a clip loop. The media bar also has jump-to-first, previous-key, next-key and last-key buttons, plus reverse preview. Keyframe-to-keyframe jumping is the closest official stepping tool. **[official]**
- **Timeline units.** The timeline shows seconds:frames, and animations run at 30 frames per second, so 0:15 is half a second. Use this when you convert a feedback frame range ("frames 12 to 18") into time. **[official]**
- **Scrub while editing.** You can scrub with the slider, but you cannot edit keyframe values or add tracks while the slider is in use. **[official]**
- **Optimize Keyframes.** Under the ⋯ menu. A slider sets the target key count, and playback shows the result before you commit. It removes the least impactful keys first. Use it as the last step, not during blocking. **[official]**
- **Pose and rig preview.** Pose the rig by moving parts; each change creates a keyframe on the current frame. **[official]**
- **Slow motion.** I did not find a documented slow-motion control in the Animation Editor. Use `AdjustSpeed(0.1)` or similar on a test track in a script to slow playback in game, and record the setting in your test notes. **[heuristic]**
- **Client/Server view.** Studio's Play and Play Here modes run a client simulation and a server simulation side by side. Client mode gives you the character controls and camera. Server mode leaves the character uncontrolled and lets you select objects and inspect properties. You can pause the client or the server separately. **[official]**
- **Solar Preview.** A community plugin that previews animations from asset IDs, KeyframeSequence or CurveAnimation objects, with a frame-by-frame scrubber. It is not an official Roblox tool. **[forum/community]**

### 4. Playtest protocol on a dummy

1. Use a dummy with the same rig type as the real character (R15 or R6). Keep the root part anchored when posing in the editor. **[forum]**
2. Play the track alone on the dummy, looping and non-looping. Check every named action at normal speed, then at 0.25 speed with `AdjustSpeed`.
3. Trigger the real movement path (walk, jump, attack) and log which track is playing and its priority during each transition.
4. Repeat in Client view and Server view. Compare what each side shows.
5. Test with a second player in a test server. An analysis thread reports that an animation played on the client did not play for other players, so this step catches replication issues. **[forum]**
6. Capture a screenshot of each key pose. Keep the silhouette test (section 6) on the same frames.

### 5. Measuring foot slide and bob numerically

Roblox does not publish a foot-slide metric. The following is a proposed method, not a verified one.

- **Foot slide.** Record each foot's world position every frame while the foot is marked as planted (contact frames). In contact frames, a planted foot's world velocity should be near zero. Report the mean and the maximum of the planted-foot speed in studs per second. A foot that moves more than about 0.1 to 0.2 studs over a stride is visible on a phone. **[heuristic threshold; not verified]**
- **Contact detection.** Mark a foot planted when its vertical position is near its minimum and its velocity is low, then check the marks by eye on the timeline.
- **Root speed match.** Compare the character's ground speed (HumanoidRootPart velocity projected on the ground) against the stride speed from the feet. A mismatch causes slide. The Unreal and Unity guides on foot sliding use the same idea (match movement speed and animation speed, or pin IK goals during contact). **[heuristic, from non-Roblox sources]**
- **Bob.** Track the HumanoidRootPart or the upper torso height over one cycle. Measure peak-to-trough height and the period. Compare the bob amplitude with the reference clip. A bob that is too large often reads as "hip swing" or "bouncy" in the feedback.
- **Hip swing.** Track the LowerTorso yaw and roll over a cycle. Report peak angle in degrees. Use this number, not the word, when the user says "too much hip swing".

These can be sampled in Luau by reading CFrame and velocity of parts each `RunService.Heartbeat` while a track plays, then writing the samples to Output or a file. Do the sampling in Studio on a dummy only.

### 6. Silhouette and pose readability tests

- **Black-fill test.** Render or view the character as a solid black shape with no detail. If the pose is still readable, it will likely read at distance and on a small screen. **[practitioner consensus; not official]**
- **32x32 thumbnail test.** A character-design guide suggests viewing the silhouette at 32x32 pixels. Treat the size as a rule of thumb. **[heuristic]**
- **Occluded limbs.** When an arm overlaps the torso, the silhouette hides it. Move the limb out of the crowded area, or make it stick out from what it overlaps. **[practitioner]**
- **Line of action.** A weak backbone line makes the whole pose feel soft. Check the spine's line before polishing hands. **[practitioner]**
- **Order.** Block the main shapes, pass the silhouette test, then add detail. **[practitioner]**

In Blender, a flat-shaded or black-li⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​