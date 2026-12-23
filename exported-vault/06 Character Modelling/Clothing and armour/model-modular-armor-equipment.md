---
status: research
type: research
tags: [research, model, armor-equipment]
created: 2026-10-29
updated: 2026-12-07
team: Modeling (animals, armor, equipment)
sources: 20
---

# Modular armor, helmets, shields and weapons for blocky and R15 units

Scope: how to model a shared set of armor, helmet, shield, sword, bow, staff and banner pieces that fit blocky your game units and R15 bodies, stay readable from the top-down camera on a phone, and recolour per team. This note goes deeper on the modelling side only. Rigging and attachment runtime are in [[animation-custom-character-skinning]] and [[animation-modular-equipment-system]]. Plate motion and lag are in [[animation-armor-and-cloth-motion]]. Weapon grips and handles are in [[animation-weapons-and-tools]]. General bevel, bake and architecture rules are in [[blender-hard-surface-bevels]], [[blender-baking]] and [[blender-architecture-props]] (all in the `blender-modeling` folder); this note does not repeat them.

**Search status (read first):** 9 web searches returned results. The per-turn search budget then ran out, and the last five planned searches (Overwatch and Brawl Stars shape language, team-colour masking, LOD and top-down silhouette tests, and Unreal-style pivot conventions) were refused. Those topics are therefore covered only by my own reasoning or by the wiki notes already in the vault, and they are marked as such. Most sources below are vendor pages, fan guides, forum threads or 2007 to 2008 Valve material. Treat them as starting points.

Labels: **[Roblox doc]** = official Creator Hub text, seen in a search snippet or in a related wiki note. **[Source]** = a web result read this session (low to high reliability noted). **[Estimate]** = my reasoning or a number to test in Studio. **[Gap]** = not found.

## Key rules (TL;DR)
- Model equipment as a **kit on a shared grid**: one hat-sized, one shoulder-sized and one hand-sized base, with every piece sitting on the same origin convention (mount point at the origin). This is what makes swaps work. [Estimate; pattern seen in modular kits such as the [quin-gs knights kit](https://quin-gs.itch.io/knights)]
- Build **one body template per unit family** and make helmets, pauldrons and shields as separate pieces that snap to it. A kit of 9 helmets, 7 bodies, 5 pauldrons and 4 shields on one rig is a published example of the ratio. [Source: quin-gs.itch.io, a low-poly pack]
- Keep each piece **under the Roblox rigid cap of 4,000 triangles**, but budget far less for crowd units. [Roblox doc, via [[animation-custom-character-skinning]]] Crowd helmets: about 300 to 900 triangles. Hero or commander pieces: up to about 1,500. [Estimate]
- Use **blocky, chamfered forms with 3 to 5 big shapes per piece** (a dome, a brim, a crest, two cheek plates). Fine detail belongs in the baked albedo, not in geometry. [Estimate; see [[blender-hard-surface-bevels]]]
- Give each faction **one signature silhouette cue** (a crest, a wide pauldron, a spike, a tall shield) plus a shared trim language, so the team reads from the top-down camera before the colour does. [Source: Valve 2007 to 2008 design notes, older; Estimate for your game application]
- Put **team colour on one neutral material zone** per MeshPart, and keep trim and metal as separate zones. Roblox allows one material per MeshPart, so plan zones as separate MeshParts or as a single tint-able region. [Roblox doc, via [[blender-architecture-props]]]
- Match R15 part sizes: model the helmet to the **Normal** hat table (1.87 x 2.5 x 1.87 studs) and check it on Slender (1.78 x 2.5 x 1.78). Classic is 3 x 4 x 3. [Roblox doc, via [[animation-custom-character-skinning]]]
- Split any plate that wraps a bending limb **per bone**. A single rigid piece across shoulder and elbow clips. Use layered clothing only for cloth. [Roblox doc and forum]
- Use the **top-down silhouette test** at phone size (about 64 to 128 px, solid black) before any texturing. If the piece does not read as one clear shape, redesign it. [Source: Clash Royale fan guide, weak; Room8 analysis, medium; Estimate for the pixel sizes]
- Keep **mount origins exact**: each piece's origin sits on its attachment point, scale is applied, and modifiers are applied before export. [Roblox doc, via [[animation-custom-character-skinning]]]
- Never add black outlines. Use value contrast between weapon, body and trim, as the style rules require. [Locked style rule in the vault]

## Details

### 1. Kitbash and modular piece design
A modular armor set is a set of **interchangeable parts that share a skeleton, a grid and a palette**. Three levels are worth separating:

- **Body template.** One blocky R15 body per unit family, with the mount points named (head, shoulders, hands, waist). The skinning note lists the R15 attachment names used for rigid accessories: `HatAttachment`, `RightShoulderAttachment`, `LeftShoulderAttachment`, `RightCollarAttachment`, `NeckAttachment`, `WaistFrontAttachment` and others. [Roblox doc, via [[animation-modular-equipment-system]]]
- **Piece families.** Helmets (open, closed, crested), pauldrons (small, large, spiked), breastplates (plain, trimmed, faction), shields (round, kite, tower), weapons (sword, bow, staff, banner pole). Each family shares one trim sheet and one palette.
- **Variants.** One base piece per family with 2 to 3 variants by swapping a crest, a spike, or a visor. A MakerWorld pauldron model is built this way: split into segments that each fit a print bed, with optional spike variants (short, long, curved) and separate left and right versions. [Source: MakerWorld pauldron, low relevance to games but useful for the variant pattern]

A shared skin per piece is a good pattern. One artist on ArtStation made a separate skin for each armor piece so the parts fit together across factions, which the artist says sped up texturing. [Source: Thomas Bell ArtStation faction armor mod, medium]

[Estimate] For your game this suggests roughly 4 helmets, 3 pauldron sizes, 3 breastplates, 3 shields and 4 weapons across all units, all sharing one 256 to 512 px trim atlas. That gives 17 base pieces, and faction variants come from crest swaps and tint.

### 2. Proportions and scale against R15
R15 body heights from the skinning note: Classic about 4.75 studs, Normal about 5.75 to 6.5 studs, Slender about 5.25 to 6.25 studs. [Roblox doc, via [[animation-custom-character-skinning]]]

Size limits for rigid accessories (Creator Hub, Roblox doc, read through the search snippets and the related note):

| Piece (attachment) | Normal (studs) | Slender (studs) | Classic (studs) |
|---|---|---|---|
| Hat (`HatAttachment`) | 1.87 x 2.5 x 1.87 | 1.78 x 2.5 x 1.78 | 3 x 4 x 3 |
| Shoulder on NeckAttachment | not confirmed | not confirmed | 7 x 3 x 3 |
| Other shoulder (3 x 3 x 3 class) | not confirmed | not confirmed | 3 x 3 x 3 |

Conflict: my search found that the English Normal section of the rigid-accessory page appears to repeat the Classic numbers, while the German and Portuguese versions show smaller Normal values, including separate collar and shoulder sizes. The skinning note also lists the Normal hat value as 1.87 x 2.5 x 1.87. Confirm with the live page or the Accessory Fitting Tool before modelling to the table.

Practical scale rules:
- Model every piece **to Normal first** and check the Slender fit by eye on a mannequin. [Estimate]
- For your game's blocky look, a helmet that fills the Normal hat box reads well from above. Going much wider than 2.5 studs of shoulder width at Normal risks the size limit and looks wrong on the Slender body. [Estimate]
- A 1-stud-wide sword next to a 2-stud-wide shield looks right at phone size because the top-down camera shrinks everything. Exaggerate weapon length by about 20 to 30 percent over a realistic scale, then check it against the body. [Estimate; Clash Royale guides say oversized extremities help readability on small screens, but this is a fan guide]

### 3. Shape language per faction
What the sources do say:
- **Team, class, weapon, then detail.** A write-up of Team Fortress 2 says the team prioritised team, then class, then current weapon, with silhouette and animation carrying more long-range recognition than texture or colour. [Source: Valve-based write-up, secondhand, older]
- **Silhouette comes from gear.** The 2007 Valve design paper says body proportions, weapons and silhouette lines, set by footwear, hats and clothing folds, were designed to make each class unique. [Source: NPAR07 slides, medium; the 2008 interview coverage with Valve art director Moby Francke confirms the goal]
- **Clash Royale shape rules.** A fan guide says each troop needed a distinct basic shape (a rectangle for one unit, a triangle for another) so players could tell units apart on small screens. [Source: fan guide, weak. The Room8 Studio analysis is more reliable and calls the style cartoonish with large, clearly visible forms]
- **Mobile top-down RTS.** Blizzard's Arclight Rumble designer says the team started with readability, avoided fine material breakups, and preserved character silhouettes because of the top-down camera. [Source: PocketGamer.biz, medium]

[Estimate] Shape language for your game factions, which I suggest testing:
- **Faction A (heavy):** wide, square shoulders, flat tops, a blocky visor. Read as a rectangle from above.
- **Faction B (light):** narrow, pointed helmet and triangular shield, a tall staff or bow. Read as a triangle from above.
- **Faction C (magic or ranged):** round tabard or banner, a round shield, a staff with a larger head.

Keep one shared trim motif (for example, a bevelled band or a rivet line) across all factions so they feel like one game.

### 4. Trim sheets and baked detail
The vault's baking note already covers the bake settings. What is specific to armor:

- **One trim sheet for all armor.** Put rivets, bevelled bands, seams and edge wear on a shared 256 or 512 px atlas, and map each piece to a strip. Several trim-sheet courses exist (a Udemy course on baking from high poly to a game trim sheet in Marmoset Toolbag and then texturing in Substance Painter; a FastTrack course on the environment pipeline; a Polycount trim-sheet tag collection). [Source: Udemy and FastTrack listings, paid, reliability medium; Polycount tag, medium]. I did not find a free tutorial aimed at stylised armor trim.
- **Texel size by on-screen size.** The baking note gives 256 px for a 5-stud object and 512 px for a 10-stud object. A 2-stud helmet is smaller than either example, so 256 px is generous and 128 px may be enough. [Estimate, based on [[blender-baking]]]
- **Highlights and lowlights baked in.** The approved bake method (chamfered slabs, baked highlights and lowlights) carries over directly to armor. Paint the edge highlight into the albedo along the bevel line, and paint the lowlight into the crevice near the body. [Estimate; see [[blender-bake-master-process]] in the analyses folder]
- **Bake the bevels, not the lighting.** Keep AO subtle and hand-painted in the albedo, and never bake lighting into the colour map. This follows the baking note.

### 5. Attachment points and pivots
- **Origin at the mount.** A rigid accessory is centred on its attachment point, so the mesh origin should sit at the attachment. Roblox's export page does not spell out pivot rules, so verify in Studio. [Roblox doc, via [[animation-custom-character-skinning]]; Gap for explicit pivot rules]
- **Template points are named with `_Att`, runtime names use `Attachment`.** The rig template uses names such as `Hat_Att` and `FaceFront_Att`. Runtime uses names such as `HatAttachment`. My search also found that each R15 character has 19 non-rendered attachment points. Use the runtime names in game code. [Roblox doc and conflict; confirm in Studio]
- **Duplicate names break things.** If two attachments on one character share a name, Roblox picks one at random. Keep names unique per body part. [Forum, via [[animation-modular-equipment-system]]]
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​