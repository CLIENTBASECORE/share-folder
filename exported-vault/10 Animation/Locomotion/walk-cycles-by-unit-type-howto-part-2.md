---
type: concept
status: current
tags: [howto, animation, research-sweep, walk, locomotion, units, flyers, 60fps]
created: 2026-11-19
updated: 2026-12-07
sources: 8
---

# Walk cycles by unit type, part 2: lanes, blending, body size, flyers and stride (how-to)

Second part of [[walk-cycles-by-unit-type-howto]], added by the 2026-11-19 research sweep: lane movement for match units, stop-and-attack blending, cycle time by body size, flyer flaps and shadows, mirrored halves, fixed-stride root travel and heavy footfalls. The creator's rules win: feet never slide (2026-11-14), the unit speeds follow Clash parity (2026-11-19), WalkSpeed 16 for players. Frames at 60 fps.

## Numbers

| Item | Value | Source |
|---|---|---|
| Infantry turn rate | about 360 deg/s (slower for heavy units) | [[animation-npc-movement-sync]] |
| Corner smoothing | direction smoothed over about 1 stud | [[animation-npc-movement-sync]] |
| Replication | lane id, distance s, state, HP at 6-10 Hz | [[animation-npc-movement-sync]] |
| Stop before attack | about 0.3 s; fade into Attack 0.15 s | [[animation-npc-movement-sync]] |
| Walk playback | AdjustSpeed(speed / referenceSpeed), clamped 0.2-2.5 | [[animation-npc-movement-sync]] |
| Cycle time by height | x sqrt(height / 5.5): a 14-stud giant about 1.6x (40-48 f becomes about 64-77 f before stylising) | [[animation-giants-golems-siege]] |
| Swing time by weapon mass | x sqrt(mass ratio): 3x heavier about 1.7x longer | [[animation-physics-of-weight]] |
| Froude number | Fr = v^2 / (g l); walks under about 0.5; a 5-stud figure at speed 16 is Fr 2.65 (physically a run) | [[animation-physics-of-weight]] |
| Flap rate | bat 8-10 Hz, minion 6-8 Hz, dragon 1-2 Hz; downstroke faster than upstroke | [[animation-flying-and-floating-units]] |
| Bat shadow offset at hover | about 3-4 studs from the body | [[animation-flying-and-floating-units]] |
| Swarm flyer death | scripted 0.5 s drop, spin and shadow shrink, no physics | [[animation-flying-and-floating-units]] |
| Stride per cycle | toe distance at contact x 2; speed = stride / cycle time | [[animation-tutorial-digests]] |
| Heavy footfall shake | one per plant, 0.1-0.3 s, eased out, under 0.3 stud; large units only, never the lobby camera | [[animation-heavy-walk-breakdowns]] |

## Steps: lane movement (match units)

1. Each unit stores its lane id and its distance s along a precomputed lane polyline, plus a fixed sideways offset. Move by arc length; do not use PathfindingService.
2. Smooth direction over about 1 stud at polyline corners. Limit turning to about 360 deg/s for infantry and move along the current heading.
3. Use PathfindingService only when a unit must route around a building ([[luau-services-quick-reference]]).

## Steps: stop, attack, walk

1. Slow to a stop over about 0.3 s before attacking; fade into Attack in 0.15 s.
2. Measure speed from distance moved per tick, and call AdjustSpeed after Play().
3. Start and stop the walk track only on state changes (walk, attack, idle), never at each waypoint; waypoint Running events cause restarts and stutter.
4. On target loss, return to Walk with the same 0.15 s fade.

## Steps: size and weight

1. Before stylising, scale step and fall times by sqrt(height / 5.5). Check giant walks (14+ studs) against it.
2. Scale a heavier weapon's swing by sqrt(mass ratio). Tip speed from a drop of height h is sqrt(2 g h) whatever the mass; spring settle time grows with mass.
3. A heavy walk at WalkSpeed-like speeds needs a lower speed or a stylised cheat.
4. One shake per stomp on large units only, with one dragged-sole sound; towers use a squash or shake on the impact marker instead of a hit-reaction clip ([[animation-weight-and-character]]).

## Steps: flyers

1. Give each flyer its own flap rate scaled to size, with a faster downstroke.
2. From above a flap reads as a change in wing span and tip height, so animate span.
3. Offset the ground shadow by altitude, not straight below. Show a dive with a ground ring at the landing point.
4. Move all air units from one client PivotTo loop; AlignPosition only for a player-controlled flyer. Keep the float bob and roll from the main table.

## Steps: building the cycle

1. Animate in place.
2. In Blender Pose Mode, select all bones on the contact key, Ctrl+C, go to contact + half cycle (for example +18 f on a 36 f run), Ctrl+Shift+V (Paste Flipped Pose). Repeat for down, passing and up. Needs .L/.R bone names.
3. Break the symmetry: weapon arm damped, free arm counters.
4. Move the root at a fixed stride from the contact pose. Set WalkSpeed or clip rate from stride / cycle time, so the planted foot moves under 0.01 stud during contact (ANIM-135) (corrected 2026-11-20, research critic).

## Checks

- Units follow lanes with no waypoint stutter.
- The walk track restarts only on state changes.
- Giant cycle within about 10 % of the sqrt rule before stylising.
- Flyer shadows move away from the body as altitude rises.
- Planted foot under 0.01 stud of travel during contact (ANIM-135) (corrected 2026-11-20, research critic).

## Related
[[walk-cycles-by-unit-type-howto]] · [[player-locomotion-blending-howto]] · [[stylised-run-howto-part-2]] · [[standing-rules-animation-locomotion]]

## Sources
[[animation-npc-movement-sync]] · [[animation-giants-golems-siege]] · [[animation-physics-of-weight]] · [[animation-flying-and-floating-units]] · [[animation-tutorial-digests]] · [[animation-heavy-walk-breakdowns]] · [[animation-weight-and-character]] · [[animation-jump-land-and-reactions]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​