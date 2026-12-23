---
type: analysis
status: working
tags: [how-to, animal, horse, fur, ears, rigging, mount, animation, blender, roblox]
created: 2026-11-03
updated: 2026-12-07
sources: 0
---

# How to make and rig an animal: the Centennial's horse, and a rider on a mount

The creator said the horse model "looks good" on 2026-11-03, after doubting it could be done. **Follow this for any creature.** The rider's armour is in [[centennial-armour-and-horse-howto]]; gait theory is in [[animation-horse-gait-authoring]]; hair and fur ideas for next time are in [[fur-blade-reference-analysis]].

Files: `sdf_tools.py`, `build_horse.py`, `build_centennial_mesh.py`, `bake_centennial.py`. In Studio: `BRUnits.UnitRig`, `UnitAnim`, `UnitMeshes`, `UnitAnimData`.

## 1. What to get before starting
- **A clean side-view reference.** Everything is traced from it. Measure pixels off it directly. The horse used `horse_2.png` (659 x 583) in `from-chat/`.
- **Front, back and three-quarter views** to set widths, which a side view cannot give.
- **A close view of the muscles,** to know where the outlines go.

Check the reference is what the creator means. They pointed out that the mount should follow the white draft horse, and that horse armour was not needed.

## 2. Why sculpt, not loft
Lofted tubes gave a stiff toy: every join is a hard crease. Animal bodies are overlapping soft masses, so build them with **distance fields** and smooth blending. The first sculpted version looked like a horse on the first render, after the lofted version had failed.

## 3. The sculpting tool (`sdf_tools.py`)
- `Field(lo, hi, h)` is a grid from `lo` to `hi` with spacing `h`. Each cell holds the distance to the surface. Each shape only touches its own bounding box, so hundreds of shapes stay fast.
- `chain(pts, k, sx, carve)`: tapered capsules through (point, radius). `sx` squashes x, which makes a neck deep but narrow.
- `ell(c, r, k, rot, carve)`: an ellipsoid, tilted in the side plane. For a single muscle.
- `k` is softness. **Big masses 0.1 to 0.3. Muscles 0.05 to 0.14. Small details 0.01 to 0.03.** Too low looks like sausages; too high loses the form.
- `carve=True` subtracts, for hollows such as nostrils and ears.
- `crease(pts, width, depth, xmin)`: presses a groove from the side, using side-view points, so one call marks both flanks. Depth 0.02 to 0.04. At 0.06 muscles looked like sausages.
- `surface_nets(d, origin, h)`: pulls a smooth mesh out of the field.

## 4. Coordinates
`P(px, py, xp)` turns side-view pixels into studs: x = `xp * S`, y = `(265 - px) * S`, z = `(555 - py) * S`, with `S = 0.011`. 265 is the saddle's pixel, so y = 0 is under the rider, and 555 is the ground. `xp` is a sideways offset, also in pixels. Radii are in pixels too, through `R(r)`, so the numbers can be read straight off the picture.

## 5. Body order (`horse()`), with pixel values
1. **Trunk:** chain (345,285 r87) to (265,283 r80) to (180,280 r84), k 0.1.
2. **Neck:** chain from the head to the chest, radius 30, 40, 55, 72, 82, k 0.25, squashed 0.72.
3. **Crest and withers:** thin chains along the top, so the top line follows the reference.
4. **Chest:** two ellipsoids, 30 px either side of the centre.
5. **Shoulder:** a soft chain, k 0.14. At k 0.07 it was a sausage.
6. **Upper arm, rump, thigh, stifle:** ellipsoids, soft blends.
7. **Legs:** thin chains, a knee, a tendon line behind the cannon, a fetlock, a pastern.
8. **Head:** section 6.
9. **Creases** between muscles, and a groove down the chest, faded at its ends. A hard box limit on it showed as a square patch.

Compare each render to the reference at the same angle. Top line and belly line first, then legs.

## 6. Head and ears
- **Skull and face:** a chain (470,118 r34) to (528,185 r19), squashed 0.8, so it is long and fine. A forehead ellipsoid. A small soft muzzle ellipsoid. A small soft chin: at first it was a ball and looked like a droopy lip.
- **Cheek:** a flat round ellipsoid each side, with a crease tracing the jaw.
- **Brow and eye:** small brow ellipsoid, eye hollow carved beneath it, tilted -30 degrees.
- **Nostrils:** a small flare added, then a smaller ellipsoid carved out of it.
- **Ears:** each is two chains. Outside: (482,90 r13), (492,66 r14), (503,36 r1.2), offset 21 px sideways, k 0.035, squashed 0.85, so it is a leaf with a sharp tip. Hollow: a thinner chain carved from it, (486,82 r6.5), (494,62 r7), (501,44 r0.8), offset 30 px, so it opens outward and forward. Narrower ones looked like spikes from behind.
- **Paint:** eye and nostrils are dark by position. The ear's hollow is a quiet grey.
- **Grid:** spacing 0.014, the finest on the animal after the legs.

## 7. Fur and hair
Three kinds, and they work differently.

**Feathered hair over the hooves (`feathers`).** Two rows of strands round each leg, each a chain of four points:
- Upper row 13 strands, from just below the knee to the fetlock. Lower row 20 strands, reaching over the hoof.
- Each strand starts on the leg, stays close, then spreads: radius `r0 + (reach - r0) * t^2.6`. Thickness along it: 0.25, 0.7, 0.62, 0.1 x base, so it starts thin, swells, ends in a point. Starting thick made a boot shape.
- Longer at the back: `back = 0.5 - 0.5 * cos(angle)`, used to lengthen and spread it. It also follows the leg's forward slant.
- Random start angle and length, from a seeded generator, so each leg differs.
- Blend k 0.022, so strands stay separate.
- Grid spacing 0.0125, needed to hold them.

**Tail (`tail`).** A soft dock chain, then 5 overlapping locks, each with its own offset and length, k 0.016.

**Mane (`mane`, in `build_centennial_mesh.py`).** Built after the body exists, because it must lie on it:
- A soft crest chain over the top of the neck.
- Locks every half station along the crest, both sides. Each starts on the crest and goes through points found by **ray-casting onto the neck** (`body_side`), lifted 0.16 so they stand proud, ending in a point.
- Drop and sweep are random per lock.
- White on white hides detail, so stand it off the surface.

**Next time:** the creator's fur reference points to separate creased blades over a dark core. See [[fur-blade-reference-analysis]].

## 8. Cutting into moving parts
1. Sculpt each part on its own grid, fine where the detail is. Each part's grid evaluates the whole horse, and shapes outside it are skipped.
2. **Cut the finished mesh with planes** (`cut`, `bmesh.ops.bisect_plane`). Do not clip inside the field: that made flat caps, pale bands from smooth shading, and jagged holes.
3. Cuts overlap by 0.03 each side, so nothing opens up at rest.
4. A child part sits 0.012 proud of its parent at the cut (`near`), like one muscle lying on another, so the two surfaces do not fight.
5. Small balls sit inside joints to fill gaps when they turn.
6. **Decimate** to a budget with Decimate modifier and `new_from_object`. Keep the dense sculpt in `horse_high/*.npz` for painting.

**Where to cut:** on a natural crease. Head: a sloped plane behind the jaw. Front legs: z from py 362, under the elbow line. Hind legs: py 378. Knee py 432, hock py 448. Do not cut the neck: a seam on a big smooth surface shows, and only the head needs to nod.

**Scale:** 1.2 x at assembly, on the mesh data. Measure tack against the scaled surface.

## 9. Painting
**What failed:**
- Colour from curvature **per part** gave blotches, blue patches and hard colour changes at every joint, because curvature is wrong at a cut's edge and differs per mesh.
- Blue creases: the creator asked why they were blue, and asked for thin black lines.
- Anything computed per part will show at joints.

**What works, in two layers:**
1. **Coat** (`paint`): painted on the dense sculpt, baked to the low mesh with selected-to-active (cage 0.07, ray distance 0.2). White (250, 250, 252), going to soft grey (204, 207, 216) on undersides only. It depends only on surface direction, which is continuous across joints. Hair gets thin dark strand lines from fine curvature, faded out in the top 0.3 of each part.
2. **Muscle outlines** (`LINES`, `draw_lines`): drawn into the finished map by **world position**. Bake a position map per mesh (float image, Emission from Geometry Position, type EMIT), then for every texel find the distance to each traced line. Near-black (33, 34, 42), width 0.007 to 0.015 stud, tapering at both ends, opacity 0.35 to 0.85. A soft grey beside each line suggests form. Because it uses world position, a line crosses a joint unbroken.

**Lines are traced in the same side-view pixels** as the sculpt: neck and shoulder, shoulder front and rear, elbow, flank, belly, haunch, thigh, jugular, jaw, forearm, gaskin, knee, hock, a few short rib strokes. Each has an `xmin`, so it only draws on the outer surface. Centre lines down the chest and rump use `|x|` instead.

**Maps:** 1024 for body, head and upper legs, so thin lines stay thin.

**Hooves:** darker low, lighter at the top.

## 10. Tack
Fit to the animal with ray casts (`BVHTree.FromObject`):
- `body_point(y, phi, lift)` for the barrel: blanket, hems, girth, saddle flaps.
- `body_side(px, py, s, lift)` for the flanks: mane, breast strap.
- `on_head(y, z, s)` for the bridle: noseband, cheek strap, throat latch, brow band, bit rings.
- Reins run from the bit to the rider's left hand, and stirrups to the feet, both computed from the riding pose. So work out the pose before building those.

## 11. The rig: two creatures as one unit
**Idea:** the sim moves one thing, the HumanoidRootPart (HRP). Everything hangs from it, in two chains.

```
HRP (anchored; the sim moves it with PivotTo)
 |- RootJoint -> Torso (rider, lifted by RiderLift 2.85)
 |    |- Neck -> Head
 |    |- Right/Left Shoulder -> arms
 |    |- Right/Left Hip -> legs
 |    |- AxeMotor -> AxeRoot (the lance)
 |- Horse_Body
      |- Horse_Head
      |- Horse_ManeL, Horse_ManeR
      |- Horse_Tail1 -> Horse_Tail2 -> Horse_Tail3
      |- Horse_FL_Up -> Horse_FL_Low  (same for FR, BL, BR)
```

**Rider.**
- A normal R6 rig, so existing systems (hit timing, clips, cards) all work.
- `RiderLift` multiplies into RootJoint's C0: `C0 = CFrame.new(0, lift, 0) * C0`, and parts move up to match.
- Seated by pose, not by rebuild: legs spread, turned -20 degrees, offset to clear the barrel. Clips carry that in every frame, with an offset on the hip.

**Mount.**
- `UnitMeshes[look].Mount` lists parts: Name, Parent, Joint (in HRP space), Meshes. The first mesh takes the motor; the others weld to it.
- Every horse mesh is exported around the HRP (Blender z = 3), so all use one placement: `hrp.CFrame * Angles(0, pi, 0) * Angles(0, 0, pi) * Angles(-pi/2, 0, 0)`.
- Motor: `at = hrp.CFrame * CFrame.new(joint)`, `C0 = parent:ToObjectSpace(at)`, `C1 = main:ToObjectSpace(at)`. So the joint's axes match the HRP's, and rotation is simple: **+X swings a leg forward and lifts a nose.**
- Joint position from pixels: HRP space = (-x, z - 3, y), with S scaled.

| Joint | Pixels | HRP space |
|---|---|---|
| Body | centre | (0, 0.59, 0) |
| Head | (450, 118) | (0, 2.768, -2.442) |
| Tail 1 | (112, 222) | (0, 1.396, 2.02) |
| Tail 2 | | (0, 0.5, 2.47) |
| Tail 3 | | (0, -0.4, 2.55) |
| Mane halves | (400, 115) | (0, 2.81, -1.78) |
| Front upper | (360, 362) | (±0.594, -0.452, -1.254) |
| Front knee | (356, 434) | (±0.594, -1.403, -1.201) |
| Hind upper | (180, 378) | (±0.66, -0.664, 1.122) |
| Hock | (116, 450) | (±0.66, -1.614, 1.967) |

Blender +x is the character's left, which is -x in the rig.

**Why two systems:** the rider's clips use `UnitAnimData`, baked frames shared by all units. The horse uses `UnitAnim.HorsePose`, computed, since legs in a known gait are simple maths and need no stored frames. `HorseStep` is called straight after the rider's pose, using the rider's loop clock, so they bob together.

**Keep them in step:** rider and horse use the same formula and period: Walk bob `|sin a| * 0.13`, 0.8 s. Run bob `0.05 + cos a * 0.16`, 0.55 s.

## 12. Gaits (`HorsePose`)
- Per leg, `x = a + phase`. Upper leg: `amount * sin ⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​