---
status: research
type: research
tags: [research, animation, weight-and-character]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 24
---

# Conveying weight, power and personality through movement

Scope: how animators make a character read as heavy, dominant and commanding (battlefield commander, knight, giant) versus light and nimble (rogue, mage), and how one skeleton can read as several different units. Written for your game: R15 lobby characters, fixed-camera matches, units and castles, Blender-authored and imported to Roblox Studio, semi-realistic and slightly cartoonish, with a demand for heavy, intentional movement and no stiff or floaty motion.

Evidence quality: most of what follows is practitioner advice from student blogs, forums and tutorial pages. GDC Vault pages (Overwatch pipeline, Skullgirls bootcamp) were login-gated, so their content is not confirmed here. Numbers are starting points to tune in play, not standards.

## Key rules (TL;DR)
- Weight comes from timing first: fewer steps per second, longer ground contact and slower transitions read as heavy. Slowing a cycle until it feels ponderous is a valid tuning move ([Brian Lemay, walk cycle analysis](https://www.brianlemay.com/Pages/animationschool/animation/1stsemesteranimation/walks/walkcycle1a.html)).
- Use a 24-drawing-equivalent walk (about one step per second on twos) for giants and commanders. A 16-drawing cycle reads as a stroll, a 12-drawing cycle on twos as a natural walk, and an 8-drawing cycle as fast and light (same source).
- Linger on the contact (foot-down) pose and let the hips drop into the passing pose. A held, dropped contact reads as heavy or tired. Compressing the vertical bob reads as bouncy and light ([Animost, walk cycle tips](https://animost.com/tutorials/tips-for-animating-walk-cycles/); student notes via [Arts London, Week 5 weight shifts](https://barbaradelpino.myblog.arts.ac.uk/?p=96)).
- Shift the centre of mass over the planted foot. Torso tilt, a slight head dip and opposite shoulder counter-rotation sell gravity. Walks with no side-to-side transfer look floaty ([Polycount critique thread](https://polycount.com/discussion/comment/1430991); [BlenderNation, How to Fix Bad Walk Cycles](https://www.blendernation.com/2026/05/28/how-to-fix-bad-walk-cycles/)).
- Heavy figures should show less arm activity in the body and more lag. A slower, heavier arm swing reads as age, sadness or burden; snappy wide swings read as excitement or agility.
- Add a stronger anticipation (wind-up) and a settle after the impact for heavy attacks. A weapon that stops dead feels weightless; one that overshoots and settles feels heavy (see [[#Impact, hit-stop and follow-through]]).
- Heavier attacks get longer hit-stop. Starting bands from community sources: about 2-4 frames for light, 6-10 frames for heavy at 60 fps; a Godot tutorial suggests 0.04-0.08 s for light and 0.10-0.18 s for heavy hits.
- Keep screen shake brief (about 0.1-0.3 s), small and eased out. Reserve it for big events. Under a fixed camera, large shake is a comfort and nausea risk.
- Make archetypes read by silhouette first: wide and blocky with a low centre for brutes and commanders, angular and forward-leaning for rogues, slimmer with less vertical bob for mages.
- Make one R15 locomotion set serve many units by varying gait timing, hip tilt, arm carriage and equipment, not by making a new rig for each unit.
- For a top-down, fixed camera, test every unit as a solid black silhouette at the real zoom. If the type is unclear, the pose or silhouette needs work, not more detail.

## Details

### 1. Timing is the main weight dial
- **Steps per second.** Brian Lemay's walk analysis gives the reference ladder: 8 drawings on twos is about 3 steps per second ("pretty fast paced"); 10 drawings is 2.5 per second; 12 on twos is 2 per second ("natural human walk"); 16 is 1.5 per second ("a stroll"); 24 is 1 per second ("slow walk"). The same source says a giant animated on 24 drawings creates a "feeling of great size," while an 8-drawing giant "would look ridiculous" (so the cycle is slowed to read as "very heavy and ponderous").
- **Four key poses.** The same source notes that four key poses on twos give about 6 steps per second (run-like), and on threes about 4 per second. Changing the hold length of the poses, not adding poses, is the cheapest way to change weight.
- **Odd frame counts.** One animator used a 47-frame cycle for a heavier build so the two halves do not mirror perfectly ([Animost](https://animost.com/tutorials/tips-for-animating-walk-cycles/)). This is an informal tactic that breaks symmetry, which helps avoid a robotic loop.
- **Slow in, fast out (and slow in, slow out).** Weight is commonly shown by spacing: more drawings near the start and end poses, fewer in the middle. One source frames slow-in and slow-out as the fingerprint of mass, since heavier things start and stop more slowly ([UIC course notes](https://www.evl.uic.edu/datsoupi/251_15/docs/12AnimationPrinciples.pdf) and forum notes; see the Polycount threads on heavy walks).
- **Easing as a weight class.** Community pages summarise it as heavy characters ease slowly for a tank feel, light characters snap for agility ([Dylan Tarre animation principles, via playbooks.com](https://playbooks.com/skills/dylantarre/animation-principles/game-development)). Treat as a heuristic.
- **Heavy lingers, light compresses.** A tired or heavy walk holds on the contact pose; a bouncy sneak compresses the up-down distance ([student blog summarising Alan Becker's walk video](https://barbaradelpino.myblog.arts.ac.uk/?p=96)).
- **Critique pattern.** A Polycount critique of a heavy walk said the timing was "pretty off" and the motion "kinda linear," and advised filming yourself and pushing the poses. A second thread suggested putting the heel down more because the character was walking on its toes. Both are common faults.

### 2. Centre of mass, planted feet and balance
- The centre of gravity must stay over the base of support. When a foot plants, the body's mass should travel over it, not lag behind it. A Unity thread on NPCs "floating" when animated ([Unity forums](https://forum.unity.com/threads/how-to-properly-set-up-my-npcs-so-they-dont-float-when-animating.1413951/)) describes the same error: feet locked while hips drift forward, causing a snap when the loop restarts.
- On FK or IK rigs, the centre of mass is not controlled directly. Moving limbs shifts it as a side effect. Key the hips and chest deliberately to move mass, and check the feet at contact.
- A forum critique notes that faster walkers lean forward and slower walkers keep weight on the back leg. Compare fast and slow reference to set the lean ([Polycount](https://polycount.com/discussion/comment/2631518/)).
- An Esoteric Software forum reply on a "floaty" run said the upper body's weight did not affect the feet on landing. The suggested fix was an extra contact keyframe before the passing pose, plus hip and torso bob, letting the upper body shift onto the landing foot ([Esoteric Software forum](https://ar.esotericsoftware.com/forum/d/1897-gretchens-wrathfirst-title/19)). This is the most direct description of the "floaty" fault the user dislikes.
- Practical workflow from the same sources: key every frame where something happens (foot plant, COG peak, hand pose, rotations) and avoid leaving large gaps for software interpolation to fill.

### 3. Hips, shoulders and torso
- Hips and shoulders counter-rotate. One reviewer states that side-to-side motion is needed for weight transfer and that without it the walk looks floaty ([Polycount](https://polycount.com/discussion/39727/animation)).
- A BlenderArtists user found that exaggerating shoulder rotation while toning down hip and chest rotation read more naturally ([Blender Artists thread](https://blenderartists.org/t/basic-walk-cycle-what-do-you-think/669614)). For a heavy commander, lower hip wiggle and more shoulder counter-turn is the likely direction. This is a hypothesis to test, not a rule.
- Animost suggests that when one foot moves forward, the opposite hip tilts slightly to sell weight ([Animost](https://animost.com/tutorials/tips-for-animating-walk-cycles/)).
- Brian Lemay lists the adjustable walk traits: stride length, foot lift height, distance between feet, leg length, hip position, hip tilt ("amount of hip wiggle"), arm length, arm swing and hand attitude. A signature walk is a set of these values ([Brian Lemay](https://www.brianlemay.com/Pages/animationschool/animation/1stsemesteranimation/walks/walkcycle1a.html)). For a heavy unit: narrower hip wiggle, lower foot lift, shorter and wider-based stride.
- Stride width: a wider stance sells a stable, planted, heavy character; a narrow stride with high lift reads as quick and light. A separate student blog notes longer strides look smoother and shorter ones choppier (source not retained). Stance width is a stance-width inference, not a sourced figure.

### 4. Arms and load
- A heavier, slower arm swing reads as age or sadness; snappier, wider swings read as excitement ([student notes via Arts London](https://barbaradelpino.myblog.arts.ac.uk/?p=96)).
- A Polycount comment on heavy sword arms: the weapon arm should stay relatively still while the other arm works harder, and the heavy figure needs hold time and a weighted landing ([Polycount](https://polycount.com/discussion/comment/2247349)).
- Knights Province devlog: unit walks can be distorted (arm poses, gait) so a unit visibly carries a heavy load, while the base walk is reused ([kromster80 devlog](https://kromster80.itch.io/knights-province/devlog/614383/in-house-animations-for-every-home)).
- Follow-through: heavier appendages drag further behind and settle later. For capes, hair and shoulder plates, tune lag and settle time by weight rather than using one fixed delay ([UIC principles](https://www.evl.uic.edu/ralph/508S99/follow.html); [Toon Boom, follow-through principle](https://learn.toonboom.com/modules/animation-principles/topic/follow-through-principle)). Toon Boom describes a cape that keeps moving after the feet stop, until it reaches the limit of its extension.

### 5. Impact, hit-stop and follow-through
- **Anticipation.** A short arm pull-back and body tension of a few frames amplifies the strike that follows. Too subtle reads as weak; too long removes urgency. Enemy wind-ups double as player dodge windows; player responses should never be delayed ([game design guide, via playbooks.com](https://playbooks.com/skills/dylantarre/animation-principles/game-designer)).
- **Hit-stop by weight.** A community forum explains that heavy moves get longer freezes so they feel strong, since a heavy move that goes straight from startup to recovery "wouldn't exactly feel strong" ([Ultra-Combo forum](https://forums.ultra-combo.com/t/why-isnt-hitstop-duration-standardized/24838)). Real reference: The King of Fighters XIII wiki lists 7 frames of hitstop for light attacks and 11 for heavy ones ([KOF XIII wiki](https://srk.shib.live/w/The_King_of_Fighters_XIII/Character_States/Hitstun_Blockstun_state)).
- **Starting bands.** A pixel-art combat guide suggests about 2-4 frames of full freeze for light hits and 6-10 for heavy hits at 60 fps ([gamineai, 2026](https://gamineai.com/blog/pixel-art-combat-fx-hitstop-smear-frames-impact-timing-2026)). Another guide suggests 50-100 ms for heavy hits ([wayline.io game feel](https://www.wayline.io/learn/game-feel/1)). A Godot 4 tutorial gives 0.04-0.08 s (light) and 0.10-0.18 s (heavy) and recommends slowing time rather than fully pausing, because a naive `time_scale` freeze can leave the timer slowed too, so the freeze never ends ([Godot forum, hit-stop tutorial](https://forum.godotengine.org/t/tutorial-hit-stop-and-screen-shake-in-godot-4-autoload-trauma-camera-mit/145240)).
- **Impact frame.** One guide calls the impact frame the most important part of a melee animation and suggests squashing th⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​