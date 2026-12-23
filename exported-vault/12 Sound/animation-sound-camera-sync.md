---
status: research
type: research
tags: [research, animation, sound-camera-sync]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 36
---

# Animation, sound and camera sync for weight

Goal for your game: make characters feel heavy by tying each animation beat (footfall, landing, hit, sprint) to a matching sound, camera reaction and FOV change. Lobby is walkable, matches use a fixed camera, so the camera work here mostly targets the lobby and the hit/landing feedback in matches.

Source quality note: most Roblox-specific answers below come from DevForum threads, which are opinions and often untested. Official Creator Hub pages were found for animation markers, AnimationTrack, Sound roll-off, SoundGroup, EqualizerSoundEffect and HumanoidStateType. Anything marked **(my synthesis)** is my reasoning, not something a source states.

## Key rules (TL;DR)
- Trigger footstep sounds from animation markers (keyframe markers or timeline animation events), not from a per-frame timer. Markers line the sound up with the foot plant, which matters most for a heavy feel.
- Connect each marker signal once per track. Duplicate connections (or duplicate marker names) make one step play twice.
- If you need the floor material, do one downward raycast or read `Humanoid.FloorMaterial` at the marker event. Don't raycast every frame.
- Pick the sound by material, and scale volume and playback pitch by speed, with a short pitch variation per step so repeats don't sound identical.
- Keep the footstep Sound under the character's HumanoidRootPart (or the foot) so it is 3D positional. Set RollOffMinDistance and RollOffMaxDistance so distant steps fade out.
- Play footsteps on the client for the local player. To hear them for other players, have a server-side step replicate them (a RemoteEvent relay or a server-created Sound). Test this; the sources disagree and do not fully confirm it.
- Use a damped spring (stepped with delta time) for camera shake and landing bounce. Don't just randomise values each frame. Apply shake as an offset after the default camera has run.
- Landing: trigger the thud and a short, low-amplitude camera dip only on a real landing (Humanoid state Landed from a Freefall), not on every state change.
- Sprint FOV: lerp FieldOfView toward a target each frame with delta time, or use TweenService with one tween at a time (cancel the old one). Never read the current FOV as the default.
- Hit-stop: freeze or slow only the two tracks involved for a few frames, using AdjustSpeed, then restore. Do it on the client that scored the hit, and keep it short.
- Mobile: cap concurrent footstep sounds (debounce + a small pool), keep audio files small, and avoid per-frame Touched handlers on many floor parts.

## Details

### 1. Footsteps: animation markers vs state or raycast

**Animation markers (preferred for timing).** Roblox supports two ways to put events on an animation, and both are read with `AnimationTrack:GetMarkerReachedSignal()`:
- **Timeline animation events** placed in the Animation Editor. The event track is hidden by default and turned on through the timeline settings (Show Animation Events). Each event has a name and an optional parameter string. Connect in a LocalScript. ([Roblox Creator Docs, Animation events](https://create.roblox.com/docs/animation/events.md))
- **KeyframeMarker instances** parented to a Keyframe (or added with `Keyframe:AddMarker()`). The marker name identifies the event and its `Value` can carry a value. Several markers with the same name all fire, so use unique names per foot (for example `FootL`, `FootR`). ([Roblox Creator Docs, KeyframeMarker](https://create.roblox.com/docs/reference/engine/classes/KeyframeMarker))

Sample pattern (my synthesis, follow the official docs for exact syntax):
```
local track = humanoid:LoadAnimation(walkAnim)   -- humanoid's Animator
-- connect ONCE per track, e.g. when the character loads
track:GetMarkerReachedSignal("FootL"):Connect(function(paramString)
    playStep("L")
end)
```

DevForum threads report that connecting the marker signal more than once makes each step play several times. The usual fix is to connect once and store a flag. A "Synced Footsteps" thread also uses this pattern ([DevForum, Synced Footsteps](https://devforum.roblox.com/t/synced-footsteps/2391452)). A "Footstep sounds" thread recommends markers over raycasts and then a downward raycast for material ([DevForum, Footstep sounds](https://devforum.roblox.com/t/footstep-sounds/3140131)).

**Humanoid state (secondary).** `Humanoid.StateChanged` gives old and new state. `Enum.HumanoidStateType.Running` means on the ground and moving, and `Landed` is a brief state entered after freefall ([Roblox Creator Docs, HumanoidStateType](https://create.roblox.com/docs/reference/engine/enums/HumanoidStateType)). Forum posters warn that the Running state fires whenever the character is on the ground, not only when it moves fast, and that `Landed` does not fire from some states (for example PlatformStanding). State events are good for landing and for starting or stopping footstep loops. They are poor for exact foot timing.

**Raycast or FloorMaterial (for material only).** `Humanoid.FloorMaterial` is a built-in property. Several threads use it to swap the Sound's SoundId and Volume per material ([DevForum, Humanoid FloorMaterial footstep](https://devforum.roblox.com/t/2221267)). A downward raycast from the foot is the alternative when you need the hit Part. Forum replies say a raycast every frame is laggy. One thread reports a lag spike when a `Touched` handler fired for several floor parts at once ([DevForum, mobile lag spikes](https://devforum.roblox.com/t/function-causes-massive-lag-spikes-on-mobile/4011560)).

Recommended hybrid:
1. Marker fires (foot plant).
2. Read `FloorMaterial` (cheap) or do one raycast from the foot (more accurate, for mixed terrain).
3. Look up the material's sound set, pick a random variant, set volume and pitch, play.

Caveat from a forum thread: when a raycast-based system switched material on a fast-moving character, the default footstep rate felt too fast and the steps seemed doubled. Tying the timing to animation markers avoids this ([DevForum, Walk sound effects sound really off](https://devforum.roblox.com/t/walk-sound-effects-sound-really-off/2337955)). Animations that players can replace (user-made animations) cannot be relied on for markers, which forces a raycast-only path in that case.

### 2. Footstep variation: volume and pitch by speed and material

- **Material sets.** Keep a table: `material -> { sounds = {...}, volume = x }`, with a fallback (one forum example falls back to 0.5 when a material has no entry) ([DevForum, Footstep system](https://devforum.roblox.com/t/2221267)).
- **Variants.** Use 3 to 5 recorded variants per surface and pick one at random, avoiding the last one played. This is the main way to stop steps sounding robotic.
- **Speed scaling.** One forum approach scales step interval inversely with WalkSpeed (base 14 studs/s with base interval 0.4 s). Another sets PlaybackSpeed from WalkSpeed. Use real velocity (`AssemblyLinearVelocity` magnitude) rather than the speed argument of the Running event; one thread found the argument always equals WalkSpeed and thus always passes a threshold check ([DevForum, footstep system](https://devforum.roblox.com/t/2221267)).
- **Heavy character.** For a heavier feel, lower the pitch slightly (about 0.85 to 0.95 playback speed, my suggestion), raise the low-band gain, and make the sound slightly longer. Test by ear.
- **Playback speed replication.** Changing PlaybackSpeed on the client does not reach other clients by itself; a RemoteEvent is needed ([DevForum, My footstep system does not work changing playbackspeed](https://devforum.roblox.com/t/my-footstep-system-does-not-work-changing-playbackspeed/2863677)).
- **Volume.** Relative volume between surfaces matters more than absolute volume. Keep an alert-level default and tune by listening from a fixed camera distance (matches) and in the lobby.

### 3. Sound setup: 3D distance and mixing

- `RollOffMinDistance` is the distance (in studs) where volume starts to drop. `RollOffMaxDistance` is the distance beyond which it stops being heard (used by Linear, LinearSquare and InverseTapered modes). `RollOffMode` sets the curve ([Roblox Creator Docs, Sound objects](https://create.roblox.com/docs/sound/objects), [RollOffMode enum](https://create.roblox.com/docs/reference/engine/enums/RollOffMode.md)).
- Use a small min distance for footsteps (a few studs) so nearby players hear them clearly and far players don't.
- **SoundGroup.** The SoundGroup `Volume` property scales each child Sound from 0 to 10 and keeps relative levels ([Roblox Creator Docs, Sound groups](https://create.roblox.com/docs/en-us/sound/groups)). Put all footsteps in a "Footsteps" group, and all impacts in an "Impacts" group, so each can be mixed separately.
- **Ducking.** A CompressorSoundEffect with a SideChain from a high-priority group can lower low-priority audio when important sounds (landing thuds, hit impacts) play ([Roblox Creator Docs, Sound groups](https://create.roblox.com/docs/en-us/sound/groups)).
- **EQ for weight.** `EqualizerSoundEffect` has LowGain, MidGain and HighGain. Bands are roughly 0 to 400 Hz (low), 400 to 4000 Hz (mid) and above 4000 Hz (high). Each gain runs from -80 to 10 dB, default 0 ([Roblox Creator Docs, EqualizerSoundEffect](https://create.roblox.com/docs/reference/engine/classes/EqualizerSoundEffect.md)). Add it to the Footsteps SoundGroup to add weight or to the landing Sound. Lowering High and Mid gains gives a muffled, distant feel, as one forum answer suggests ([DevForum, How could I make muffled audio](https://devforum.roblox.com/t/how-could-i-make-muffled-audio/350312)). I found no source for LowPassFilter, so I did not verify its properties.

### 4. Sound design for heavy steps (general practice)

- **Layers.** Build a step from 2 to 4 layers: a low thump (body weight), a mid "shoe or boot" contact, a surface layer (gravel, wood, stone), and an optional small scuff or cloth layer. Impacts are commonly built from several layers and then EQ'd and mastered so each layer stays clear ([student sound-design research page](https://digitalspace.bradfordcollege.ac.uk/10666980/?p=649)).
- **Low end.** Stacking heavy gravel or Foley with other low sounds can make the middle of the mix muddy ([forum post on Foley mixing](https://polycount.com/discussion/comment/2604439) reports something similar). Use a high-pass filter on the surface and scuff layers below about 100 to 150 Hz, and keep the sub-thump as the only very low content. (my synthesis, general audio practice; not sourced in these searches).
- **Restraint.** An essay argues that over-layered footsteps can distract; a clean, simple step can work better ([essay on overengineered footsteps](https://001.arktimes.com/?p=19989)). Keep it to 2 or 3 layers for a phone speaker.
- **Phone speakers.** Small phone speakers roll off below roughly 150 to 200 Hz (my synthesis). A weighty step on a phone depends on mid-range "click" and "thud" content, so the mid layer matters as much as the sub.
- **Reference.** A GDC 2024 session on Foley for Marvel's Spider-Man 2 covers adapting Foley to interactivity, including footsteps ([GDC schedule, Adapting Foley Techniques](https://schedule.gdconf.com/session/adapting-foley-techniques-for-interactivity-lessons-learned-on-marvels-spider-man-2/900248)). I did not find a free recording. A tutorial by Asbjoern Andersen covers game footstep sound effects ([asoundeffect.com](https://www.asoundeffect.com/?p=723733)); I did not open the page in full.

### 5. Camera bob, head bob and shake

**Head-bob (walking).** Roblox's official camera tutorial covers first-person setup. Setting `StarterPlayer.CameraMode` to `LockFirstPerson` keeps the camera on the head, and the scripted approach updates the camera from a LocalScript ([Roblox C⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​