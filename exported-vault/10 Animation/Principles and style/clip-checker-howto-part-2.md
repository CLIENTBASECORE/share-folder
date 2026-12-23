---
type: concept
status: current
tags: [howto, animation, research-sweep, clip-checker, qa, metrics]
created: 2026-11-19
updated: 2026-12-07
sources: 6
---

# Clip checker, part 2: speed graphs, silhouettes, gaits and review (how-to)

Second part of [[clip-checker-howto]], added by the 2026-11-19 research sweep: the gold strike speed preset, beat segmentation, the footprint-change check, numeric gait checks, the attack review format and the priority debug order. These are checks to run by script or by review before a clip is shown; the creator-critic gate still decides.

## Numbers

| Check | Pass value | Source |
|---|---|---|
| Gold strike peak (striking limb) | about 35 deg/f (IQR 24.3-47.1) | [[motion-curve-census-2026-11-19]] |
| Gold strike rise and fall | about 7 f each (rise 3.5-15, fall 2.5-13.5); active about 16 f | [[motion-curve-census-2026-11-19]] |
| Beat dip | local speed minimum under 35 % of neighbouring peaks or under 0.3 deg/f | [[motion-curve-census-2026-11-19]] |
| Minimum beat turn | 6 deg | [[motion-curve-census-2026-11-19]] |
| Burst / drive / centred | peak in the first 40 % / last 40 % / between | [[motion-curve-census-2026-11-19]] |
| Strike beat | any beat of the fastest limb reaching max(8 deg/f, half the clip's peak) | [[motion-curve-census-2026-11-19]] |
| Footprint change between adjacent key poses | 1.15x or more at least once (reference p10 1.23, p50 1.43, p90 1.79) | [[limb-positioning-by-situation-2026-11-13]] |
| Gait symmetry index | under 5 % (over 10 % means a limp or a rig error) | [[animation-review-methods-and-metrics]] |
| Heavy unit bob ratio | 0.85-1.0 | [[animation-review-methods-and-metrics]] |
| Attack review speeds | full speed and one-third speed | [[video-references-2026-11-03-analysis]] |

## Steps: speed graph checks

1. Resample the clip at 60 fps with slerp and compute per-limb speed (`beats.py`).
2. Split into beats at the dips; drop beats that turn less than 6 deg.
3. Class each beat as burst, drive or centred before comparing it with a reference beat.
4. For a gold-tier strike, time from 10 % of peak speed to the peak. Expect about 7 f rise and 7 f fall, not a 3 f spike (the whole pool rises in about 3 f, so gold strikes build about twice as long).

## Steps: footprint change

1. For each key pose, remove yaw and measure the bird's-eye footprint (x times y over body height squared).
2. Compute the ratio between each pair of adjacent key poses.
3. Pass if at least one ratio is 1.15x or more (the yaw-free front box gives 1.14 / 1.34 / 1.70 at p10/p50/p90).

## Steps: numeric gait checks (walks and runs)

1. Planted-foot skate: a foot is planted when it is low and slow; measure skate ratio and distance in studs.
2. Loop seam: pose and velocity gap at the seam against the median per-frame step.
3. Pops: second-difference spikes.
4. Symmetry index under 5 %.
5. Froude: Fr = v^2 / (g l). Walks sit well below 0.5; walk-to-run is near 0.5.
6. Any red on skate or seam caps the grade at yellow. Judge smoothness (SPARC, LDLJ-V) only against an approved clip on the same rig. Log the clip version, thresholds and reference file.

## Steps: attack review format

1. Label each hit (for example A1 Overhead, A2 Whirl, A3 Over the top).
2. Render the side view and a "Your camera" view from behind and above, side by side.
3. Play at full speed and at one-third speed.
4. From above, check that each hit ends where the next begins and the blade travels the long way round. A 3-hit combo ran about 1.6 s in the reference.

## Steps: a clip that does not show in game

1. Check Priority first: attacks Action (or Action2), walk and run Movement; Core loses. Order: Action4 > Action3 > Action2 > Action > Movement > Idle > Core; evaluation stops once a joint's total weight reaches 1.0 ([[animation-testing-and-iteration]]).
2. Look for a second script playing a competing track on the same Animator. The default Animate script can reset custom tracks to Core.
3. In Studio only, loop `GetPlayingAnimationTracks()` and print Name, Priority, WeightCurrent, WeightTarget, TimePosition and Speed.
4. `AdjustSpeed(0)` plus `TimePosition` freezes one exact frame for inspection.
5. Welded limbs never animate; they need a Motor6D.

## Checks

- Speed table and beat classes saved with every attack preview.
- Footprint ratio of 1.15x or more reported.
- Gait report shows no red on skate or seam.
- The review video has hit labels, two speeds and the game camera.

## Related
[[clip-checker-howto]] · [[snappy-animation-method]] · [[silhouette-check-howto]] · [[standing-rules-animation-pipeline]]

## Sources
[[motion-curve-census-2026-11-19]] · [[limb-positioning-by-situation-2026-11-13]] · [[animation-review-methods-and-metrics]] · [[video-references-2026-11-03-analysis]] · [[animation-testing-and-iteration]] · [[stylised-snappy-animation-study-2026-11-05]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​