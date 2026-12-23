---
status: research
type: research
tags: [research, animation, pose-design]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 26
---

# Animation pose design and silhouette

Scope: how to pose a character so it reads clearly, with a focus on blocky R15-style bodies and custom units seen from a top-down camera and from a third-person lobby camera. Companion notes (not repeated here): [[animation-weight-and-character]], [[animation-making-r15-look-good]], [[animation-stylization-and-style-choice]].

Note on evidence: most sources are animation-school blogs, course pages and tutorial sites. Few are primary (Disney, Valve, GDC). Practitioner thresholds below are conventions, not standards.

## Key rules (TL;DR)
- Build every key pose so its outline reads with no color, texture or interior detail. Fill the character solid black and check it.
- Put the action in the outer silhouette. Move a hand, forearm, jaw or weapon outside the torso outline rather than inside it.
- Keep a visible gap (negative space) between arms, legs and torso. Tiny gaps look like mistakes; widen them or close them completely.
- Break symmetry on purpose. Offset one arm height, tilt the head, angle the hips. Mirrored arms and legs ("twinning") look flat.
- Use one clear line of action per key pose, and let it run through the limbs toward the extremities.
- Put one key pose per beat that is clearly the most extreme, and use fewer strong poses rather than many weak ones.
- Show weight: the pelvis drops or shifts over the supporting foot, and the shoulders counter-tilt. A stance with no weight shift looks stiff.
- Test every key pose from the actual camera angle the player will see, not only from the front. Top-down and third-person views show different silhouettes.
- Use the mirror (flip) test. If the flipped pose reads as a different or better pose, the original was lopsided; keep the stronger version.
- Use the thumbnail test: shrink the frame to the size a player sees it on a phone and check the pose still reads.

## Details

### Silhouette first
- Silhouette is the outer shape of a pose and should read without color or detail. Disney-era guidance, quoted secondhand in a University of Washington posing reading, says to work in silhouette so everything can be seen clearly and to keep hands away from the face so the action stays visible ([UW posing reading](https://courses.cs.washington.edu/courses/cse459/10wi/reading/posing.pdf)).
- The black-fill method: fill the character solid black, remove interior lines, color and texture, then view it at the smallest size it will appear. Failed tests point to where limbs merge into the torso or props vanish into the body ([anim.works, Skill Booster: Mastering your silhouette](https://anim.works/?p=28648)).
- Practical rule from the same tradition: if the pose reads in silhouette, the viewer understands it faster; but silhouette cannot rescue a pose with weak intent or no weight ([Animator Island, Perfect Posing 2](https://www.animatorisland.com/perfect-posing-2-appealing-and-readable/)).
- Block poses in simple shapes first and add detail only after the silhouette works ([Binus, The Power of Silhouette](https://binus.ac.id/bandung/dkv/2025/11/04/the-power-of-silhouette-designing-readable-characters-in-motion/)).

### Mirror (flip) test
- No source found tests pose asymmetry by flipping a 3D pose directly. The closest verified tool is Blender's Pose Library, which has a Flip Pose operator that mirrors a pose left to right, including asymmetric poses. Use it to create the mirrored version and compare the two side by side ([Blender Manual, Pose Library](https://docs.blender.org/manual/en/4.2/animation/armatures/posing/editing/pose_library.html)).
- Flipping 2D artwork horizontally is a long-standing check for errors that the eye gets used to; in animation, the same idea shows which version of a pose reads better ([Toon Boom, About Mirror View](https://docs.toonboom.com/help/harmony-20/premium/drawing/about-mirror-view.html)).
- Unity's documentation shows that mirroring a state swaps left and right limbs, which is a useful mental model for checking that a mirrored pose still tells the same story ([Unity, AnimatorState.mirror](https://docs-alpha.unity3d.com/ScriptReference/Animations.AnimatorState-mirror.html)).

### Line of action
- The line of action is the flow of energy through a pose and guides the viewer's eye to the main idea. Extend it through the limbs and extremities ([AnimSchool, line of action](https://blog.animschool.edu/tag/line-of-action/)).
- A curved line reads as energetic and alive; a stiff or vertical line reads as rigid. Draw it first, before the figure ([AnimSchool and related course material](https://blog.animschool.edu/tag/line-of-action/)).

### Negative space and tangents
- The gaps between limbs and body are shapes in their own right and should be designed, not left over ([Lynda, Silhouette and negative space](https://origin-www.lynda.com/Animation-tutorials/Silhouette-negative-space/385692/430195-4.html)).
- Small, awkward gaps draw the eye. Either move the offending limb or enlarge the gap so it clearly reads as intentional ([Lynda, Animation Foundations](https://www.lynda.com/Animation-tutorials/Silhouette-negative-space/385692/430195-4.html)).
- Tangents (edges that just touch) muddle a silhouette; AnimSchool warns that overlapping shapes make poses harder to read ([AnimSchool, posing tips](https://blog.animschool.edu/tag/posing-tips/)).
- Where a limb cannot sit in the outer silhouette, make sure it at least sticks out from whatever it overlaps ([Renderosity, Animation Alley: The Art of Posing](https://www.renderosity.com/amp/article/10238/animation-alley-the-art-of-posing)).

### Asymmetry, contrapposto and twinning
- Twinning means both arms or both legs doing exactly the same thing; artists often do it without noticing ([Animator Island, Defining the Art: Twinning](https://www.animatorisland.com/defining-the-art-twinning/)).
- Remedies: raise one arm, move one toward the camera, or tilt the head or hips. In the Mickey example from The Illusion of Life, the head goes forward while the hips go back ([Animation Mentor, solid drawing principles](https://animationmentor.com/blog/solid-drawing-the-12-basic-principles-of-animation)).
- Contrapposto test: cover everything above the pelvis and look only at legs and feet. If you can tell which leg carries weight, the stance works ([contrapposto summary from pose-guide sources](https://vaia.com/en-us/explanations/art-and-design/art-and-design-theory/contrapposto)).
- Subtle weight shifts often beat dramatic ones. A slightly shifted pelvis, tilted shoulder or repositioned foot can add credibility and readability ([anim.works](https://anim.works/?p=28648)).

### Torso twist, shoulder offset and head tilt (for limited-joint blocky rigs)
- Counterpose (also called torque): rotate hips and shoulders against each other so the pose spirals. Even a little counterpose makes a standing pose feel more believable ([Lynda, Counterpose and torque](https://origin-www.lynda.com/Animation-tutorials/Counterposetorque/385692/430196-4.html)).
- When one hip moves forward, the opposite shoulder usually moves back; this is the basis of walks and of most stylized poses ([Lynda, Counterpose](https://origin-www.lynda.com/Animation-tutorials/Counterposetorque/385692/430196-4.html)).
- Tilt, rhythm and twist: a slight lean of head or hips softens a stiff pose; tilting head and shoulders against the hips creates a Z-shape through the body; turning body parts in different directions adds depth ([AnimSchool, Rhythm, Tilt and Twist](https://blog.animschool.edu/tag/twist/) and [Artnerds, Rhythm, Tilt, and Twist](https://artnerds.substack.com/p/rhythm-tilt-and-twist-an-animators)).
- For a rig with few joints (Roblox R15 block-style bodies have roughly one bend per limb and a stiff torso), most of the readable gesture comes from: hips tilt, shoulder counter-rotation, head offset, and hands and feet placed outside the body outline. Hands carry expression, so keep them clear of the torso.
- Roblox's own documentation notes that the rig choice changes how you should animate, because a block character carries its mass differently ([Roblox Create docs, creating character animations](https://create.roblox.com/docs/en-us/tutorials/building/animation/creating-an-animation)).

### Key poses, extremes, breakdowns and holds
- Key poses carry the main physical or emotional beat of a scene. Extremes are the farthest points a part reaches before changing direction. Breakdowns sit between them and set timing and easing. In-betweens add smooth detail ([Animation Mentor, animation vocabulary across student and school sources](https://animationmentor.com/blog/solid-drawing-the-12-basic-principles-of-animation)).
- Common planning order: keys, extremes, breakdowns, in-betweens. Most teams use a layered mix of pose-to-pose and straight-ahead ([AnimSchool, posing and keys](https://blog.animschool.edu/tag/animation-poses/)).
- Plan one pose per scene that is clearly the most extreme. Slow in and out around that pose, so the hold reads as the point of emphasis ([UW animation lecture notes](https://courses.cs.washington.edu/courses/cse457/13sp/lectures/animation.pdf)).
- Holds: a short hold at the extreme lets the silhouette register before the next move. This matters most in fast top-down fights, where a unit may only be on screen briefly.

### Appeal, readability and intent
- AnimSchool's CRAISINS framework lists Complexity, Readability, Asymmetry, Intent, Silhouette and Negative space as aspects of appeal ([AnimSchool, appeal framework](https://blog.animschool.edu/tag/animation-readability/)).
- Readability means the viewer understands what is happening in a single frame. Intent means the pose's purpose is clear ([Binus, The Power of Silhouette](https://binus.ac.id/bandung/dkv/2025/11/04/the-power-of-silhouette-designing-readable-characters-in-motion/)).
- Animation Mentor's 2026 tutorial (Anthony Wong) shows a pose with the action inside the body versus a revision where the hand and jaw read outside the silhouette; it also urges asking "if I drew this, would I draw it this way?" ([Animation Mentor, Anthony Wong tutorial](https://www.animationmentor.com/?p=96066)).
- Cascadeur (a physics-based posing tool) has a Silhouette Mode that renders the character as silhouettes to check key poses ([Cascadeur help, drafting poses](https://cascadeur.com/help/animation_pipeline/drafting_creating_poses)).

### Evaluation checklist
1. Black-fill silhouette: solid black, no detail, at the real camera distance. Can you name the pose?
2. Thumbnail (squint) test: shrink to the phone size. Is the strongest limb still obvious?
3. Mirror test: flip the pose. Which version is more interesting? Keep that one and fix the other.
4. Top-down test: view the pose from above. Do arms and legs overlap the torso and disappear?
5. Weight test: cover the upper body. Which leg holds the weight?
6. Intent test: name the emotion or action in one word. If you can't, simplify.
7. Hold test: freeze on the key pose for a second in motion. Does it still read?

### Stance vocabulary for heroic, menacing, relaxed and triumphant
- Heroic: feet shoulder-width apart, chest and head up, one forward shoulder, strong line of action rising from the feet.
- Menacing: lower center of gravity, shoulders forward, head tilted down, one hand hanging loose or fists closed. A reference exists as a free 3D pose ("Menacing Walk") in Clip Studio Paint's asset store ([Clip Studio Assets, Menacing Walk](https://assets.clip-studio.com/en-us/detail?id=1855259)).
- Confident versus intimidated: confident stance is tall and upright; defensive or intimidated stance crouches or leans back ([battle-pose reference article, via search](https://mojo.iimu.ac.in/2026/unleash-your-inner-warrior-mastering-the-art-of-battle-pose-reference.html)).
- Triumphant: one arm raised with the other side open, ⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​