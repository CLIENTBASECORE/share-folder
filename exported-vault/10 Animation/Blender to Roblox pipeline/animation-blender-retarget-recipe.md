---
status: research
type: research
tags: [research, animation, retarget]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 15
---

# Blender retarget recipe: humanoid clip to blocky R15 (Blender 5.x)

Scope: how to take an existing humanoid clip (FBX or glTF from a CC0 or licensed library, or a Mixamo clip you are allowed to use) and retarget it onto a blocky R15 armature in Blender 5.x, then bake, clean, scale and export for Roblox. It covers free tools, a bone map, rest-pose and proportion handling, foot contact, key cleanup and a constraint or script outline. Licence rules for the source clip are in [[animation-reference-mocap-retargeting]]. R15 joint and naming rules are in [[animation-r15-rig-structure]]. Export settings are in [[animation-blender-to-roblox-pipeline]]. Python patterns are in [[animation-blender-python-automation]].

**Evidence quality.** This run was tool-limited. Only one add-on page was read in full (the Retarget extension on extensions.blender.org). The Rokoko support article returned HTTP 403. The Blender manual pages for Copy Rotation and Graph Editor editing were too long to reach the relevant sections through the fetch tool. Most tool claims below therefore come from search summaries and the existing wiki notes. Items marked **(unverified)** need a test in Blender before relying on them. Items marked **(est.)** are my own engineering judgement.

## Key rules (TL;DR)
- Pick one retarget route and keep it. Two free options exist for Blender 5.x: the KBS-DEV **Retarget** extension (Blender 5.0+ only, GPL-3.0, Mixamo and UE presets) or a constraint-based setup you write yourself. Rokoko's free retarget panel is not confirmed for 5.x (see Tool survey).
- Map every R15 bone to exactly one source bone. Mixamo and UE-style skeletons have spine and neck chains that R15 does not have. Fold the spine into two torso bones and the neck into Head.
- Retarget the rotation delta relative to each bone's rest pose, not the raw local rotation. Raw copy is the usual cause of twisted arms.
- Match the rest pose first (T or A) and set each R15 bone's roll so its local axes match the stock R15 export before any key is copied.
- Scale the hip-to-foot path and the forward root travel by the ratio of R15 leg length to source leg length. Do not scale the whole rig, and apply transforms before export.
- Fix floor contact in the bake, not in the export. Key the foot position at contact frames with an IK target, then bake Visual Keying with Clear Constraints.
- Clean in this order: bake, Clean Channels, then Decimate (Error Margin, small tolerance). Compare to the baked original by playing both.
- Stylise after cleaning: hold extremes, shorten the cycle, reduce micro-motion, and reshape stride.
- Export with Bake Animation on, NLA strips off, All Actions off, Simplify 0, Apply Scalings to FBX Unit Scale, Add Leaf Bones off. Test in the Animation Editor.
- Every clip in the Blender file has one source action and one output action. Keep the source untouched.

## Tool survey (free first, then reference paid tools)

### Free / usable in Blender 5.x
- **Retarget (extension), by KBS-DEV.** Listed on extensions.blender.org at version 5.2.0, published 2025-12-19. The page says it is "compatible only with Blender 5 and higher versions." Licence GPL-3.0 or later. It is a fork of Expy Kit and Animaide. Presets include Mixamo, Unreal, VRoid, MMD, Daz and Auto-Rig Pro, and custom presets can be added in the N panel. Features that matter here: "Apply As Rest Pose" with mesh alignment to the new rest pose, bone renaming, Bind to Active Armature, Align Bones, mirror support, and Bake Constrained Actions (with "Include similar actions" to batch). Open the right-click menu in Object or Pose mode. Source: [Retarget, Blender Extensions](https://extensions.blender.org/add-ons/retarget/) (read this run). A search summary cited about 22,500 downloads and a 5.0 rating from 14 reviews; not checked. Use it as the first try on 5.x. The Mixamo preset's exact bone map was not visible (unverified).
- **Mixamo Rig (extension).** A guide says the Mixamo Rig extension on the Blender Extensions platform is the route for Blender 4.2 and later. It generates a control rig from the Mixamo FBX skeleton and can apply extra Mixamo clips to it. One existing wiki note says a guide reports it does not work on 5.5+ (vendor claim, unverified). Source: [search summary, Mixamo guides](https://app.cinevva.com/guides/mixamo-to-blender-2026) (vendor, via [[animation-rigging-tools-for-games]]).
- **Rokoko free retarget (Blender plugin).** Rokoko's support says the retargeting feature is free and needs no premium account. Its steps: enable automatic bone orientation on FBX import, open the Retargeting panel, pick source and target armatures, build the bone list, fix wrong pairs, use Auto Scale for size differences, and make both rigs share a pose. Blender 5.x support is not confirmed. A third-party review said the add-on had not yet been updated for the latest Blender and suggested an older Blender if Python errors appear (undated). Sources: [Rokoko support, install](https://support.rokoko.com/hc/en-us/articles/4410463492241-How-to-install-the-Blender-plugin), [Rokoko retarget steps](https://support.rokoko.com/hc/en-us/articles/4410463481489-Retarget-an-animation-in-Blender) (403, not read; steps as summarised in [[animation-reference-mocap-retargeting]]), [Rokoko Studio Live plugin repo](https://github.com/Rokoko/rokoko-studio-live-blender) (this is the live plugin, not the retarget panel; do not confuse them). Note: the built-in Rokoko Studio Live plugin is not the retarget tool and is not used here.
- **Bone Animation Copy Tool (extension).** Handles bone-axis differences when copying between rigs. Source: [Blender Extensions](https://extensions.blender.org/add-ons/bone-animation-copy-tool/) (listed in [[animation-reference-mocap-retargeting]]; not read this run).
- **BVH Motion Retargeter (GitHub).** Lists a Mixamo Standard profile alongside UE5 and VRM with FBX export. Not checked for licence or 5.x support. Source: [GitHub, BacteriaJun/BVH-Motion-Retargeter](https://github.com/BacteriaJun/BVH-Motion-Retargeter/).
- **Arthur151 retargeting add-on (GitHub).** Mapping rules: mapping any bone twice causes undefined results; the target scale must be (1,1,1). Version support not checked. Source: [GitHub, Arthur151](https://github.com/Arthur151/blender-animation-retargeting) (as cited in [[animation-reference-mocap-retargeting]]).
- **Native method (no add-on).** Constraints plus Bake Action. Built-in in Blender, works in 5.x. Described in the constraint outline below.

### Paid references (for comparison only)
- **Auto-Rig Pro Remap.** Retargets by bone name and orientation, with IK hand and foot support and an offset tool. Export targets Unity, Unreal and Godot, not Roblox. Full package listed at $50 (price may have changed). Needs an ARP rig for the best result. Source: [Auto-Rig Pro, BlenderNation Bazaar](https://bazaar.blendernation.com/listing/auto-rig-pro/) (vendor).
- **RetargetKit (Superhive).** Applies each source bone's rotation relative to its own rest pose onto the target. Method reference for section 3 below. Source: [RetargetKit, Superhive](https://superhivemarket.com/products/retargetkit) (vendor, not read).
- **Mocap Blender (Superhive).** Two-empty copy-rotation pattern. Source: [Superhive docs](https://superhivemarket.com/products/mocap-blender/docs) (vendor, not read).

**Choice for your game.** Try Retarget (extension) on Blender 5.x first. If it fails, use the native constraint route. Use Rokoko only after confirming 5.x support on its page, since it is not confirmed here.

## Bone map: Mixamo and UE mannequin to R15

R15 part names (from [[animation-r15-rig-structure]], confirmed against the Roblox specs summary): LowerTorso, UpperTorso, Head, LeftUpperArm, LeftLowerArm, LeftHand, RightUpperArm, RightLowerArm, RightHand, LeftUpperLeg, LeftLowerLeg, LeftFoot, RightUpperLeg, RightLowerLeg, RightFoot, plus Root and HumanoidRootNode. R15 has no spine chain, no neck joint in the part hierarchy and no finger joints in the standard rig.

| R15 target | Mixamo source | UE mannequin source (est.) | Notes |
|---|---|---|---|
| Root | (none) | (none) | Keep at 0,0,0. Do not key. Do not skin. |
| HumanoidRootNode | (none) | (none) | Keep at identity. Root motion goes on LowerTorso or a helper (see Proportions). |
| LowerTorso | mixamorig:Hips | pelvis | Hips rotation. Hips translation becomes root motion (decide per clip). |
| UpperTorso | mixamorig:Spine1 + Spine2 combined | spine_02 + spine_03 | Fold the spine chain: Spine (lowest) goes into LowerTorso; Spine1 and Spine2 go into UpperTorso. (est.) |
| Head | mixamorig:Neck + mixamorig:Head | neck_01 + head | Fold neck into Head. R15 has no neck part. |
| LeftUpperArm | mixamorig:LeftArm | upperarm_l | Shoulder clavicle is dropped. |
| LeftLowerArm | mixamorig:LeftForeArm | lowerarm_l | Check elbow hinge axis. |
| LeftHand | mixamorig:LeftHand | hand_l | No fingers. |
| LeftUpperLeg | mixamorig:LeftUpLeg | thigh_l | |
| LeftLowerLeg | mixamorig:LeftLeg | calf_l | |
| LeftFoot | mixamorig:LeftFoot | foot_l | ball_l (toe) is dropped or merged into foot. |
| Right side | same pattern with Right prefix | same pattern with _r | |
| (dropped) | LeftShoulder, all finger bones, toe bones | clavicle_l, finger and ball bones | Not used by R15 standard rig. |

Mixamo bone names are background knowledge from its export convention and were not re-read this run (unverified). Confirm names by opening the imported FBX in the outliner.

Rule: each R15 bone has one source bone (or a fixed fold of several). Two source bones driving one R15 bone must be combined with a declared weight, not both copied. A double map is an undefined result in some add-ons (see Arthur151 note).

## Details

### 1. Prepare the two rigs (before retarget)
1. Import the source clip with the FBX importer. Set Automatic Bone Orientation on. Apply scale on the source armature to 1.0 and record its scale; mocap FBX often arrives at centimetre scale.
2. Import or build the R15 armature. Use the stock R15 names from Rig Generator in Studio, or the official R15 Blender template (see [[animation-r15-rig-structure]]). Apply all transforms. Set the R15 armature to rest pose (T or A) with pivots at 0,0,0.
3. Check the R15 bone roll: each limb's local Y should run along the bone and X or Z should bend the joint the expected way. Test by rotating one forearm 45 degrees on X and confirming it bends forward (est.).
4. Put both armatures in the same rest pose class: T-pose for both if possible. Mixamo's default is a T-pose; compare visually at frame 1.
5. Record each rig's rest-bone world orientation in a small table (script output). This is the input for the delta method.

### 2. Retarget with the Retarget extension (Blender 5.x)
1. Install the Retarget extension from Blender Extensions (5.0+).
2. Select the source armature in Object mode, then the target in the right-click menu. Choose the Mixamo preset (or UE if the source is a mannequin).
3. Use Bind to Active Armature so the target receives the action.
4. Use Apply As Rest Pose on the target after matching, then align the mesh to the new rest pose if the mesh is skinned. This makes the rest pose consistent.
5. Check each mapped pair visually on frames 1, mid-stride and extreme frames. Fix any bone that rotates the wrong way by swapping the map entry or adding a sign flip.
6. Bake Constrained Actions with Include similar actions off unless you are batching a set.

### 3. Retarget by hand (constraint and delta method)
Use this when the extension fails. The principle: transfer each source bone's motion relative to its rest pose, then apply it to the target's rest pose.

For each mapped pair (source bone s, target bone t), with rest orientations R_s0 and R_t0 in armature or world space, and source pose orientation R_s(f) at frame f:

    R_t(f) = ⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​