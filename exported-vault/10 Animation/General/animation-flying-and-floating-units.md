---
status: research
type: research
tags: [research, animation, flying-units]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 14
---

# Flying and floating units (bats, dragons, balloons, ghosts, minions)

Scope: air units in your game seen from a fixed, steep top-down camera on a phone. Covers wing and hover timing, banking, dives, shadows as altitude cues, flocks, Luau-driven versus authored motion, Roblox flight movement (anchored CFrame versus physics constraints), balloon bomb drops and death falls.

Builds on, and does not repeat: [[animation-many-units-npcs]] (swarm budgets, LOD, client-side visuals), [[animation-top-down-readability]] (what survives foreshortening, telegraphs, team discs), [[animation-procedural-locomotion-luau]] (offset layers in PreSimulation, replication of inputs). Death ragdolls are covered in [[animation-ragdoll-and-physics-death]].

Evidence quality: this is the weakest of the animation notes on hard numbers. The web search budget ran out after 12 successful searches (6 more were refused), and only two official Roblox pages were fetched (AlignPosition and AlignOrientation reference, which list properties without descriptions). Most Roblox movement guidance below comes from DevForum threads and background knowledge. Anything marked **(estimate)** is a starting value to test in Studio, not a sourced figure. Anything marked **(bg)** is from background knowledge and was not re-checked this session.

## Key rules (TL;DR)
- Flap rate falls as body size grows. A small bat or minion flaps faster than a dragon. Use a flap period per unit type, not one global value (estimate: bat 8 to 10 Hz visual, dragon 1 to 2 Hz, minion 6 to 8 Hz).
- From straight above, a wing flap is a change in span and shape of the top silhouette. Animate wing span and tip height, not feather detail. The flap must be large enough to read at phone size.
- Downstroke is faster than upstroke for most animal flight. The first flap after a launch or dive can be faster, with the second easing out (source-level critique, see below).
- Bank into turns with a body roll that leads the turn by a few frames, then holds, then rolls back. Roll is a motion; bank is a held attitude. Animate both.
- Hover bob: vertical sine on the visual root only, with a random phase per unit. Keep amplitude under about 0.2 studs (matches [[animation-procedural-locomotion-luau]]).
- Use a ground shadow (a flat, transparent disc) for every airborne unit. Its distance from the unit, and its size, is the main altitude cue from above. Offset the shadow with altitude; never place it exactly under the body (a Spring RTS forum user called this wrong).
- Telegraph dives on the ground, not on the flying unit. A ground ring or line under the target shows where the dive lands.
- Keep flocks readable: cluster and offset the flock, not a random swarm. Limit tier-1 motion to one unit group at a time.
- Movement: for many units, drive position with one client loop (PivotTo or CFrame per frame) rather than per-unit physics constraints. Constraints are for a few heroes or player-owned flyers.
- Death falls: use a short, fixed-time fall (drop plus spin plus shadow shrink), not a full physics fall, for swarm units.
- Balloon bombs: the bomb has its own short drop and a ground marker. The balloon itself does not need a separate death animation beyond a sink and pop.

## Details

### 1. Wing flap cycles and timing
**Flap rate versus body size.** A 2024 PLOS ONE study proposed a universal scaling for flapping and fin-beat frequency. Its summary says frequency is proportional to the square root of body mass divided by wing area, and that data for 414 animals, from blue whale to mosquito, fall on one line ([Scimex summary](https://www.scimex.org/newsfeed/a-universal-equation-can-predict-the-flapping-frequency-of-birds-insects-bats-and-even-whales); [Phys.org](https://phys.org/news/2024-06-frequency-birds-insects-whales-body.html)). The same summary gives about 0.7 Hz for the pterosaur Quetzalcoatlus. Practical reading: big wings on a large body flap slowly. Bats were included in the dataset, but I did not retrieve bat-only values.

The bat figure I did find is a popular-science rough value: about 8 flaps per second at cruising speed ([Cosmos: flapping frequency](https://cosmosmagazine.com/science/mathematics/equation-flapping-flying-frequency)). Treat it as one example, not a table.

Also from a soaring-birds study: flapping frequency scales with body mass by a power law close to the biomechanical prediction (mass^-1/3 and mass^-1/6 for two regimes). The authors used this to argue about a size ceiling for soaring animals ([PLOS/PMC summary via search](https://pmc.ncbi.nlm.nih.gov/articles/PMC2670537)). For your game, the useful takeaway is the direction: double the wing and body scale, and the flap period grows.

**Your game starting values (estimate, to tune on a phone):**

| Unit type | Flap period (full cycle) | Wing span swing | Notes |
|---|---|---|---|
| Bat (small, fast) | 0.10 to 0.14 s | 60 to 75 percent of max span | Use a fast cycle; a slow bat looks like it is struggling |
| Minion (air, round body) | 0.14 to 0.18 s | 40 to 60 percent | Keep the body bob slightly faster than the flap |
| Balloon | no flap | none | Sway and sink instead |
| Ghost or spirit | no flap | none | Pulse of opacity or a tail wisp instead |
| Dragon (large) | 0.7 to 1.1 s | 30 to 45 percent, plus body rise | Slow, heavy; the body rises on the downstroke |

Check against the phone: a bat cycle faster than about 8 Hz may blur into a single shape at small size. Test first.

**Stroke shape.** Source-level advice from a Polycount critique of a dragon animation: keep the wings close until the apex pose, then spread them out so the vertical movement reads. Let the first flap after a takeoff be faster than the second, and ease the second out to the end ([Polycount dragon critique](https://polycount.com/discussion/comment/2178615)). A student dragon project found that as the wings go down, the body and head rise, which matches albatross and condor flight ([same source](https://polycount.com/discussion/comment/2178615)).

A stylized bird breakdown from a Lynda course gives a useful pattern for keys: up pose on frame 1, down pose on frame 5, back to start by frame 9 at 24 fps (about 0.33 s), with feathers spreading on the downstroke and folding on the upstroke, and a secondary body motion moving opposite to the wings ([Lynda: 2D flying creatures](https://origin-www.lynda.com/3D-Animation-tutorials/Small-birds/501129/602246-4.html)). That is a 2D stylized reference, so treat it as a rhythm guide only.

**Authored loop versus procedural flap.** Authored Blender flap loops (4 to 6 keys, matching start and end pose) are the default for bats and minions, since they carry the silhouette well. Procedural flap (a sine on the wing bone's Y rotation driven in Luau) is good for swarm variation: one clip per unit type, phase and speed jittered per unit. This follows the same split as [[animation-many-units-npcs]]: authored clip for the base, a single client loop for offsets.

**Animation timing note (bg).** Keep the flap loop a whole number of cycles. Use a timescale or playback speed to match flight speed rather than re-keying.

### 2. Hover bob and float
- A hover is a vertical oscillation on the visual root. Sine with an amplitude of about 0.15 to 0.25 studs, period 1.2 to 2.0 s (estimate). Balloons can use a slower, larger period.
- Random phase per unit, as in [[animation-procedural-locomotion-luau]] section 7. Do not bob every unit in unison.
- A plain sine reads as floating. A rectified sine (abs of sin) reads as bouncing, which suits minions and bats. A balloon wants the plain sine plus a slow side sway (about 0.1 studs, period 3 to 4 s).
- Forum evidence for a balloon in Roblox is weak. A DevForum balloon tool script uses a timed upward force and resizes the balloon by height, with no sine bob ([DevForum: balloon script](https://devforum.roblox.com/t/need-help-with-balloon-script/2229811)). The common pattern (offset Y by amplitude times math.sin(os.clock() times speed) each frame on a base height) is background knowledge, not verified against a source here.

### 3. Banking into turns
- A bird banks by tilting the body so part of the lift points inward, pulling it into the turn. Gameplay takeaway: roll the body into the turn direction, and let the path curve follow the roll ([Bird flight turns, gna.it](https://gna.it.com/how-do-birds-turn)).
- Roll is a motion; bank is a held attitude. An aviation dictionary separates the two terms, which is a useful split for animation: a roll-in phase (ease in over about 0.2 s), a held bank while turning, and a roll-out when the heading settles (estimate; the glossary page was not opened, so the terminology split is from a search snippet only).
- Lag: an aviation-animation article argues a turn needs built-in lag so it does not look like a rail ([search result, aviation animation article](https://gna.it.com/how-do-birds-turn)). For a unit, let the roll lag the heading change by 2 to 4 frames.
- Max bank for a cartoon unit (estimate): 20 to 30 degrees for bats and minions, 10 to 15 degrees for dragons. Stay under 35 degrees or the silhouette tilts too far from above.
- Implementation split: heading from the path (lookAt the next point), roll as a spring on the turn rate, clamped. Keep the spring damping near critical, as in [[animation-procedural-locomotion-luau]] section 3.

### 4. Dive attacks
- Anticipation: pull up or hover briefly (0.2 to 0.3 s), then the dive. Per Polycount critique, keep the wings close until the apex, then spread them. Keep the apex pose for 2 frames minimum so the eye reads it.
- Dive path: a quadratic Bezier from the hover point through a control point above the target, ending on the ground marker. A DevForum slime thread shows the quadratic Bezier stepped by CFrame each frame ([DevForum: slime enemy movement](https://devforum.roblox.com/t/slime-enemy-movement/3148699)).
- Dive timing (estimate): hover to target 0.5 to 0.8 s for a bat, 1.0 to 1.4 s for a dragon. The ground ring under the target appears at dive start, not at impact.
- Pull-out: after impact, a short sweep up (0.3 s) back to the hover altitude, with the shadow returning to its hover offset.
- Commitment: as with the ground attacks in [[animation-top-down-readability]], the attack should land even if the target moves during the dive. Decide the target point at dive start.

### 5. Shadow blobs and altitude readability
- A flat, semi-transparent disc under each airborne unit is the main altitude signal from above. Its size grows as the unit gets closer to the ground ((estimate) shadow radius = base + k times altitude, with the shadow alpha dropping as altitude rises).
- Do not place the shadow exactly under the unit. A Spring RTS forum user said flying units looked wrong with their shadow directly underneath, and the original blob-shadow widget was built for flying units with a line to the ground point ([springrts forum](https://springrts.com/phpbb/viewtopic.php?p=331867)).
- Blob shadows also help at landing: one developer used a blob shadow with a ring to show where a jump or glide will land, and swapped out the realistic shadow while airborne to avoid two shadows ([simonschreibt.de write-up](https://simonschreibt.de/page/3/)). For your game: a unit's ground shadow is its only ground-plane cue, so keep it visible at all altitudes.
- Super Mario Odyssey projects the shadow straight down from above rather than along a light direction ([same write-up](https://simonschreibt.de/page/3/)). A fixed top-down camera with a straight-down shadow is the simplest option here.
- Tie visibility to altitude: a Core Games tutorial exposes a setting for the distance at which the shadow appears, because judging landings from height is hard ([Core Games learn](https://learn.coregames.com/?p=8144)).

Starting values (estimate): sh⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​