---
status: research
type: research
tags: [research, ugc, rigid-accessory, props, weapons, helmets, gear, blender, wave2]
created: 2026-10-30
updated: 2026-12-18
team: UGC
sources: 23
---

# How Roblox UGC rigid accessories (props, weapons, helmets, gear) are made in Blender

Subtopic: staffs, swords, wands, helmets, masks, wings, backpacks, shoulder armour, halos, horns, gear. Written for Claude to execute. Official numbers are from create.roblox.com Creator Docs fetched 2026-10-30. Anything from a freelancer, a vendor blog or a community post is labelled as unverified.

Related: [[blender-hard-surface-bevels]], [[blender-stylized-materials]], [[blender-baking]], [[blender-roblox-import-pipeline]], [[blender-optimization-lod]], [[ugc-anime-hair-blender]] (if present in the UGC team folder).

## Key rules (TL;DR)
- A rigid accessory is ONE mesh (one MeshPart) with at least one Attachment. Official: "Rigid accessories must be a single mesh." Do not ship several loose parts; join them and keep the Accessory free of extra Script or Part objects.
- Triangle cap is 4,000 triangles (official). Aim for 1,000 to 3,000 for small pieces (hat, halo, earrings) and keep big pieces (wings, back items, staffs) under about 3,500 so there is headroom. Bevels cost triangles, so plan the budget before you bevel.
- Bounding box is in studs and is centred on the attachment point. Use the table in the Details section. A hat is max 1.87 x 2.5 x 1.87 studs for Normal bodies. A back item (wings, backpack) is max 9.86 x 8.59 x 4.87 studs, with the Z offset noted.
- Attachment names are fixed per slot (HatAttachment, BodyBackAttachment, RightShoulderAttachment and so on). Use the Accessory Fitting Tool to generate them rather than naming by hand. Third-party attachment imports are not supported for rigid accessories.
- Export FBX with Path Mode Copy, Embed Textures on, Transform > Apply Scalings = FBX Unit Scale, and apply or delete every modifier first (official).
- Watertight, no holes, no backfaces. Prefer quads; avoid faces with 5 or more sides (official).
- Textures: Marketplace accessory textures cannot exceed 2048 x 2048 (official). Some third-party guides say 1024; treat 2048 as the ceiling and 1024 as the safe default for small items.
- Materials for Marketplace items: MeshPart.Material = Plastic, MeshPart.Transparency = 0, MeshPart.VertexColor = (1,1,1) (official). This means hand-painted VERTEX COLOUR is not a valid Marketplace route. Paint in the ColorMap texture instead.
- Emissive glow is not confirmed for UGC. The SurfaceAppearance page allows EmissiveStrength 0 to 40 on Marketplace items, but a DevForum thread says emissive UGC is on hold and will fail validation. Treat glow as a gamble; prefer painted bright highlights in the texture.
- Silhouette wins. The best-selling stylised items are readable at phone size from across a room: big shapes, few small details, distinctive colour blocks. A DevForum "stylised over detailed" argument favours a clean 2,000-tri hat over an over-detailed 4,000-tri one (unverified seller claim, but consistent with the budget).
- Validation checks thickness (thin sections can vanish in gameplay) and mesh size against the type box. Build walls and blades thick enough to survive a shrink.
- Test in Studio through the Accessory Fitting Tool and Avatar Setup before any upload.

## Details

### 1. Pipeline overview (official)
1. Model the accessory in Blender as one object. Scale in metres or with the FBX unit scale in mind; 1 Blender unit = 1 stud is the convention used by community add-ons (unverified against Roblox).
2. Keep the mesh centred on its attachment spot. The official validation page says meshes must be centred; reimport with the Roblox 3D importer if not.
3. Export one .fbx (or .gltf). Roblox asks for all avatar components in one file when several are exported together.
4. In Studio, import, then open the Avatar tab > Accessory (Accessory Fitting Tool). Pick the MeshPart in Explorer, Next. Set asset type = Accessory, choose the attachment location (tutorial uses Back). Next.
5. In the viewport preview, use Move, Scale and Rotate inside the bounding box that appears to seat the item. The clothing mannequin does not show rigid attachment accurately, so trust the AFT preview and the default character.
6. Click Generate MeshPart Accessory. The result is a Class.Accessory. The dropdown next to Generate offers the Legacy Accessory option for Marketplace-bound items (official, per the search summary; check the button label in your Studio version).
7. Equip with Avatar Setup or a HumanoidDescription and check fit at every body type you target (Classic, Normal, Slender).

Official tutorial material exists for a sci-fi mask with PBR textures exported from Blender. It is the closest official example to a helmet or mask and is the best reference for the Blender export step.

### 2. Bounding boxes (official, studs, Width X x Height Y x Depth Z)
Values with an asterisk are off-centre; the offset is given in brackets.

Normal body:
| Type | X | Y | Z |
|---|---|---|---|
| Hat | 1.87 | 2.5 | 1.87 |
| Hair | 1.87 | 3.12* (1.25 up, 1.875 down) | 2.18* (0.94 front, 1.25 behind) |
| Face | 1.87 | 1.25 | 1.25 |
| Neck | 2.95 | 3.68 | 2.16 |
| Shoulder (NeckAttachment) | 6.90 | 3.68 | 3.24 |
| Shoulder (collar) | 2.95 | 3.68 | 3.24 |
| Shoulder (ShoulderAttachment) | 2.67 | 4.40 | 3.09 |
| Front | 2.95 | 3.68 | 3.24 |
| Back | 9.86 | 8.59 | 4.87* (1.62 front, 3.25 behind) |
| Waist | 3.94 | 4.29* (1.84 up, 2.46 down) | 7.57 |

Slender body is slightly narrower: Hat 1.78 x 2.5 x 1.78; Back 8.64 x 7.91 x 4.32*; Shoulder (ShoulderAttachment) 2.37 x 3.96 x 2.75.

Classic body (older, larger): Hat 3 x 4 x 3; Back 10 x 7 x 4.5*; Shoulder (other) 3 x 3 x 3.

Practical reading: a staff or sword is a Back or Waist accessory in most UGC setups, or a Hat-slot object for a halo. Wings are Back (9.86 wide, 8.59 tall). A backpack sits in Back with a smaller box. Shoulder armour sits on ShoulderAttachment (2.67 wide per shoulder), so each pauldron is its own accessory, not one wide plate.

### 3. Attachment names (official)
- Hat: HatAttachment (also halos, horns on the head, crowns)
- Hair: HairAttachment
- Face / Eyebrow / Eyelash: FaceFrontAttachment, FaceCenterAttachment
- Neck: NeckAttachment
- Shoulder: RightShoulderAttachment, LeftShoulderAttachment (arm-follow), RightCollarAttachment, LeftCollarAttachment (do not follow the arm), NeckAttachment
- Back (wings, backpacks, many staffs and swords): BodyBackAttachment
- Waist: WaistFrontAttachment, WaistCenterAttachment, WaistBackAttachment
- Front: BodyFrontAttachment

Rules:
- Each rigid accessory needs at least one attachment.
- The attachment name must match the body attachment name exactly, case-sensitive.
- Attachments in the Accessory's Handle pair with same-named attachments on the character; the weld is created for you (Accessory class behaviour, from the Roblox API reference summary).
- The Accessory Fitting Tool writes these names automatically. Use it and do not hand-name unless debugging.

### 4. Hats, helmets, masks, halos, horns, crowns
- Helmets and masks: the classic hat box is 1.87 x 2.5 x 1.87. Keep the helmet within that X/Z range; any wider brim means you need a larger slot, which may not fit.
- A mask on the face uses FaceFrontAttachment and the Face box (1.87 x 1.25 x 1.25). Keep it thin in depth or it will clip the face. Validation flags thin walls.
- A halo sits on HatAttachment, floating. Make the ring thick enough (about 0.1 studs minimum is a safe working guess, unverified) to survive a shrink.
- Horns: use HatAttachment. Sweep the horn with a bevelled cross section; avoid thin spikes under about 0.2 studs wide.
- Crowns and Dragon Winged Crown style pieces sit on HatAttachment and must stay inside the hat box.

### 5. Staffs, swords, wands, and tools
- Official docs in the fetched pages do not cover grip or handle placement. Use the following as a working plan and mark it as unverified:
  - A sword worn on the back is a Back accessory on BodyBackAttachment. Put the blade and guard in one mesh, so the grip is not needed.
  - If you need an in-hand item, that is a Roblox Tool object (Handle part with a RightGripAttachment), not a rigid accessory. Do not mix the two.
- Community guidance says a good sword model has a sensible pivot at the handle (ready for hand/Handle use). For accessories, set the origin at the attachment point so the mesh is centred on its attachment box.
- Separate blade and sheath are common in the Marketplace stylised katana listings (blade and sheath as separate meshes for animation and scripting). But the official rigid spec says a single mesh. Choose ONE mesh per accessory; if you need a sheath, make it a second accessory.
- Staffs and long items: check length against the Back Y limit (8.59 studs). A long staff sitting diagonally on the back fits the back box; a vertical staff in the hand is a Tool, not an accessory.

### 6. Wings, backpacks, shoulder armour, gear
- Wings: BodyBackAttachment, box 9.86 x 8.59 x 4.87 (Normal). Wings are the biggest triangle risk. The DevForum portfolio lists Wings of Darkness at 775 vertices and 1,374 triangles (portfolio, unverified; a good reference for a single wing set). Plan for about 1,400 to 3,000.
- Backpacks: BodyBackAttachment; keep the front depth under 1.62 studs so the bag does not clip the body at the chest.
- Shoulder armour: RightShoulderAttachment and LeftShoulderAttachment (arm-follow) or the collar attachments (static). Make two mirrored meshes, not one, because each must fit its own shoulder.
- Gear (belts, pouches, bandoliers): Waist attachments. Waist box 3.94 x 4.29 x 7.57 (Normal).

### 7. Hard-surface vs stylised sculpt
- Hard-surface gear (armour, helmets, guns): build from blockout boxes with bevels. Official docs do not set a bevel rule. The usual approach: bevel only the outer edges that catch light, with 2 to 3 segments for rounded-looking chamfers, and leave interior edges sharp. Every bevel segment is triangles; count them.
- Stylised anime or cartoon gear: use fewer, larger shapes with exaggerated silhouettes; soft large bevels on a few edges; decoration as a painted texture rather than geometry. The trend report says anime-adjacent items that avoid copying a specific character sell well over the long run (unverified).
- Sculpt (Blender Sculpt or Multires) is too heavy for a 4,000-tri budget unless decimated; if sculpted, bake normals into a low-poly and export the low poly. Normals are not mandatory (no normal map is in the official spec beyond the SurfaceAppearance page), so favour painted shading.

### 8. Silhouette, colour, and shading (style analysis)
- Read at phone size: the item must be recognisable as a silhouette in one colour. Test by filling the mesh with flat black in the viewport and checking.
- Colour: bright, saturated blocks (the trend report notes bright colours and oversized silhouettes among breakouts; unverified).
- Shading: one warm highlight on the top edges, one cool shadow on the underside, no black outline. Consistent with the approved your game style (flat colours, strong edge highlights, no black outlines).
- Highlight and lowlight: highlights on the outer bevels and the top of every pointed piece; lowlights in the crevices and under overhangs. Paint these in the ColorMap.

### 9. Triangle budgets (official plus practical)
- Hard cap: 4,000 triangles per rigid accessory (official). Some third-party guides cite a 20,000 limit for general meshes (not for accessories).
- Practical targets (unverified guideline): small hat or earring 500 to 1,500; halo or crown 1,000 to 2,000; helmet or mask 1,500 to 3,000; staff or sword 1,000 to 3,000; wings or backpack 1,500 to 3,500.
- Count triangles in Blender before export. Use the code in the Claude checklist.

### 10. Pivots, origin, transforms
- Apply scale and rotation before export (Ctrl+A > Rotation and Scale in Blender). Official export settin⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​