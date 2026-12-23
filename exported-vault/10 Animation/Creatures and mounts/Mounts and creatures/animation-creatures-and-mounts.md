---
status: research
type: research
tags: [research, animation, creatures-mounts]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 28
---

# Animating creatures, mounts and non-humanoid units in Roblox

Scope: quadruped gaits (walk, trot, gallop), horse and rider, flying units, multi-legged creatures, giants and golems, tails and snakes, and how non-humanoid rigs get into Roblox. Context and related notes: [[animation-many-units-npcs]], tiktok lava horse mount.

Confidence note: the Roblox rules below come from official Creator Hub pages. Gait timings and rider-to-horse binding come mostly from tutorials, forum threads and my own knowledge. Those are marked as such. I did not find a published frame count for a horse gallop, so treat any frame numbers here as starting points to check against reference footage.

## Key rules (TL;DR)
- Build non-humanoid units as a rig of Bones or MeshParts joined by Motor6D. The Animation Editor works on these rigs (official docs), so you do not need a Humanoid to author clips.
- Freeze every Blender transform before export: scale 1,1,1 and rotation 0,0,0. The root bone must sit at the origin, and it must carry no vertex weights.
- A vertex can be influenced by at most 4 bones. Use Blender's Limit Number of Deform Weights (default 4) before export.
- Export one animation per FBX. Roblox only accepts a single animation track per export, so make one file per clip (idle, walk, gallop, attack).
- Set AssemblyRootPart deliberately. PrimaryPart does not set it. The root part is the one that stays still while joints move.
- Quadrupeds: animate by diagonal pairs or lateral pairs with a clear footfall order. Use a short walk (about 4 to 8 keys per leg cycle at the animation's frame rate), then a loop. Keep the body bob out of phase with the leg cycle.
- Flying units: loop the wing flap on its own layer. Make the flap cycle start and end on the same pose as the idle hover, so the layer swap has no pop.
- Tails and snakes: use a chain of bones with lagged follow-through (each segment lags the one in front). Use Blender Spline IK with the chain length set to cover the whole tail, not just the tip.
- Giants and golems: exaggerate anticipation (a crouch before the stomp), add squash on landing, and pair the stomp with a short camera nudge. Keep the stomp slow so the impact reads from the top-down camera.
- Readability from a top-down camera: pick a silhouette that works with the head and shoulders, oversized heads or hands, and a strong pose at the key frames. Test the silhouette as a solid black shape before you rig.

## Details

### Quadruped gaits (walk, trot, gallop)
- **Footfall order (sourced, cross-checked):** walk is a four-beat lateral sequence. The sources I found list the order as rear left, front left, rear right, front right, with three feet on the ground at any moment ([Gamedeveloper, "Animating Four-Legged Beasts"](https://www.gamedeveloper.com/art/animating-four-legged-beasts)). Trot is a two-beat diagonal pair: the diagonal pair moves together, then the other pair. Note: the trot pairing is my own knowledge, not a sourced claim.
- **Gallop (sourced):** the rotary gallop on one lead runs right hind, left hind, right fore, left fore, then a suspension phase where all four feet are off the ground. The forefoot that lands last is the lead ([Wikipedia, "Canter and gallop"](https://en.wikipedia.org/wiki/Canter_and_gallop)). The fourth beat separates a gallop from an extended canter. Muybridge's sequences (1878) are the classic reference for this footfall order ([MoMA, Muybridge Plate 634](https://www.moma.org/collection/works/47074)).
- **Frame counts:** the sources disagree or are vague. A student blog suggests about 6 frames per leg step in a 24-frame walk, a Lynda horse trot note uses an 8-frame contact repeat, and a stylized run cycle uses 12 frames ([Arts student blog](https://23038952.myblog.arts.ac.uk/?p=928); [Lynda, horse trots](https://origin-www.lynda.com/3D-Animation-tutorials/Horse-trots-gallops/543001/603900-4.html)). A commercial rigged horse skeleton advertises a 30 FPS gallop with clear push-off, flight and landing phases ([Superhive, Running Equine Skeletal System](https://superhivemarket.com/products/running-equine-skeletal-system-animated-rigged-for-blender)). Practical starting point (my suggestion): walk 24 frames, trot 12 to 16, gallop 12 to 16, at 30 FPS. Check these against Muybridge before locking them.
- **Leg-order conflicts:** one student blog says rear legs lead, while another says the back legs lag. Some sources say the walk should be rear-3/4-delayed. Muybridge footage is the tie-breaker.
- **Weight and timing:** heavier animals need longer ground contact and slower transitions. Rear legs often start lifting before the front legs finish, which gives fluidity ([Gamedeveloper](https://www.gamedeveloper.com/art/animating-four-legged-beasts)).
- **Blender workflow:** a 2026 Politeknik Negeri Batam thesis built a horse walk cycle in Blender with pose-to-pose blocking, splining and polish. It benchmarked a 32-frame horse walk sheet and Muybridge's chronophotography, and it used five principles: timing, arcs, secondary action, follow-through and overlap, and slow in and slow out ([Polibatam repository](https://repository.polibatam.ac.id/items/731c0499-18a9-4913-9c75-412a4b847b43/full)). Use this as the method. The full text has the pose breakdown.

### Horse and rider (mount)
- **Seat weld (official Seat class behaviour):** a Seat welds a character to it with a Weld named "SeatWeld" placed under the seat, and it plays a default sitting animation. The rider sits about 2 studs above the seat origin ([robloxapi Seat reference](https://robloxapi.github.io/ref/class/Seat.html)). Use this only for static or simple seats.
- **Do not weld a rider to a moving horse (community warning):** a DevForum reply says a welded rider on a moving horse looks like riding air. Keep the rider and horse animations separate ([DevForum, Welding Characters for Animations](https://devforum.roblox.com/t/welding-characters-for-animations/883528)).
- **Better binding for a horse:** attach the rider to a saddle or spine bone of the horse, so the rider follows the horse's motion. Parenting a Bone to another Bone makes the child's world position relative to the parent. This is the main lever for a rider that rides the spine ([Roblox Bone class](https://create.roblox.com/docs/reference/engine/classes/Bone)). Check the rider's root placement in Studio, because a rider's animated root translation does not scale with a resized character. Set Transform directly with a scale factor, as one DevForum thread recommends ([DevForum, Animations seemingly impossible to get working](https://devforum.roblox.com/t/animations-seemingly-impossible-to-get-working/4054107)).
- **Custom mount animation:** the default Animate script decides which sit animation plays. A custom sit animation may need a custom or forked Animate script. Use the Humanoid Seated event to start and stop the sit pose, and note that animations replicate to other clients ([DevForum, Custom seating animation issues](https://devforum.roblox.com/t/custom-seating-animation-issues/106733)).
- **Gap:** I did not find a complete tutorial for a horse-and-rider bone rig in Roblox. Build a test in Studio before committing.

### Flying units (bats, dragons, birds)
- **Wing flap loop:** a common pattern is a separate wing layer, with the flap as its own cycle. Wing tips lag the wing root, and the head leads the flap ([Animation Mentor, birds in flight](https://www.animationmentor.com/blog/tutorial-how-to-animate-birds-in-flight/)). A bird flap can be as few as eight keyed wing frames, duplicated to loop ([BlenderNation, 2D bird flap](https://www.blendernation.com/2021/06/12/how-to-animate-2d-bird-wing-flap/)). That is 2D, but the timing idea applies.
- **Hover bob:** the body lifts slightly on the downstroke, so the bob runs out of phase with the wings ([Animation Mentor forum summary, via the bird flight search](https://www.animationmentor.com/?p=87681)). Use a small sine-style bob on the root, offset from the wing cycle.
- **Layered states (dragon example):** a dragon game kept wing flaps in their own state, one-shot reaction flaps started on top of body poses, and idle, soar and walk in the body layer. Each one-shot starts and ends on the same pose as the loop, so the loop stays seamless ([Esoteric Software forum, "Game dragon swoopers"](https://ar.esotericsoftware.com/forum/d/465-game-dragon-swoopers?page=3)).
- **Secondary motion:** after the main flight cycle, add small pivots on the skin, belly and fins. Counter-animate the head so it stays steady, which keeps the direction readable ([The Rookies, dragon breakdown](https://www.therookies.co/blog/breakdowns/animating-a-dragon-for-your-personal-reel-tips-and-techniques)).
- **Loop seams:** switching between a movement loop and an idle loop jerks if the second clip restarts at frame 0. Keep the wing layer running, or blend ([Adventure Game Studio forum, idle animation while talking](https://www.adventuregamestudio.co.uk/forums/beginners-technical-questions/idle-animation-while-talking)). The same fix applies in Roblox animation tracks: fade between tracks rather than cutting.

### Crawling and multi-legged creatures
- **Spiders (8 legs):** use a root bone with independent leg controllers, and name bones with .L and .R suffixes so Blender treats them as mirrored chains ([Blender Wiki, cartoon spider tutorial](https://wiki.blender.jp/%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88:Tutorials/A_cartoonish_spider)).
- **Procedural options:** Blender Studio's Sprite Fright spider rig is a reference for eight-leg IK ([Blender Studio](https://studio.blender.org/blog/rigging-sprite-frights-spider/)). A free add-on, Spider Walker, animates leg stepping from a body bone and independent leg controllers, and it has a bake operator to turn the simulation into keys ([80.lv, free procedural spider walks](https://80.lv/articles/free-blender-tool-for-procedural-spider-walks)). Its Blender version requirement should be checked before use.
- **Roblox option for legs over uneven ground:** a DevForum procedural animation post moves leg anchor parts toward step points with TweenService and uses a flag so a leg does not restep mid-tween ([DevForum, Procedural Animation](https://devforum.roblox.com/t/procedural-animation/4014790)). The code is a rough draft. Treat it as a pattern, not a finished system.
- **Tween-based joints:** you can tween Motor6D C0 values, or Motor6D Transform, to emulate an animation loop. Replicating several blended animations this way is hard. Run joint tweens on the client, because server-set Motor6D transforms may not replicate ([DevForum, Tweening Motor6Ds](https://devforum.roblox.com/t/tweening-motor6ds/1412388)).

### Giants and golems
- **Squash and stretch for weight:** the landing compresses, and the squash scales with the perceived force. Keep the volume roughly constant ([UW animation principles](https://courses.cs.washington.edu/courses/cse457/99au/handouts/lectures/animation-principles.pdf)).
- **Anticipation:** add a small crouch or lift before the stomp, which makes the stomp readable at range ([Animation principles](https://people.wku.edu/joon.sung/edu/anim/3d/theory/principles.html)).
- **Ground shake:** a Unity boss-stomp effect shakes the camera down on each step, with a repeat count and strength setting ([Opsive, Boss Stomp](https://opsive.com/support/documentation/ultimate-character-controller/character/effects/included-effects/boss-stomp/)). Port the idea to Roblox with a short camera offset on a stomp event. The shake code is your own.
- **Slow timing:** giants need slower timing than normal units. My suggestion: 1.2 to 2 seconds per stomp cycle, with the hit frame held briefly. Confirm in Studio from the top-down camera.

### Snakes and tails (chain bones)
- **Spline IK (Blender manual):** add the Spline⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​