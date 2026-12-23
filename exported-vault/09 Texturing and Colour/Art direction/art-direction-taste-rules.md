---
status: research
type: research
tags: [research, art-direction, stylized, taste, checklist, wave2]
created: 2026-10-30
updated: 2026-12-07
team: Art direction
sources: ["17 earlier (see links)", "outside studio playbook"]
---

# Art direction and taste rules for stylized 3D games

This note turns "good taste" into checks an AI that cannot judge visuals by eye can run. Every rule is either (a) a measurable test, (b) a fixed procedure, or (c) a named constraint. Where a rule is general craft knowledge rather than something a source said, it is marked **(craft, unsourced)**. Several sources were thin, so treat any number as a starting value to test, not a law.

Blender and Roblox mechanics are in other notes. This one covers decisions: shape, value, colour, contrast, detail, and consistency.

## Key rules (TL;DR)

1. **Order of work is fixed: silhouette, then value, then colour, then detail.** Do not add detail until the first three pass. (Sources: [bugnet](https://bugnet.io/blog/readable-game-art-why-clarity-beats-detail), [rocketbrush](https://rocketbrush.com/blog/shape-language-in-game-character-design-how-to-make-characters-readable-and-consistent))
2. **Silhouette test:** flatten the render to a solid black shape on a white background. Every important object must still be identifiable. If two objects give the same black shape, redesign one.
3. **Squint / grayscale test:** convert the screenshot to greyscale and blur it (or squint). The main shapes must still separate. If an element disappears in greyscale, its value contrast is too low.
4. **Colour must reinforce shape, never replace it.** If a unit only reads because of its colour, the shape system is too weak. (rocketbrush)
5. **Pick one shape vocabulary per game and per faction.** your game's reference game (Clash Royale) builds mostly on rectangles, with circles as rare accents. Every unit in a faction follows the same rule. (Source for the Clash Royale rectangle claim: [room8](https://room8studio.com/news/game-art-analysis-pt-3-the-style/).)
6. **Shape meaning (conventions, not laws):** round = friendly or soft, square = stable or heavy, triangle or sharp = aggressive or fast. A heavy unit must have a wide, low, blocky silhouette. A fast unit must have sharp, forward-leaning angles. (rocketbrush)
7. **Palette: 60 / 30 / 10.** 60% dominant neutral or base hue, 30% secondary, 10% accent. Build the whole game from one fixed palette. (Source: [itch.io 60-30-10 post](https://itch.io/blog/478705/a-short-recommendation-color-palettes-and-the-60-30-10-rule); [bugnet palettes](https://bugnet.io/blog/color-palettes-for-indie-games))
8. **Background is pushed back.** Lower its saturation and value contrast compared with the playable objects. Background detail earns its place only after that. (Sources: [bugnet](https://bugnet.io/blog/readable-game-art-why-clarity-beats-detail); the Banner Saga comparison in [room8](https://room8studio.com/news/game-art-analysis-pt-3-the-style/))
9. **One contrast hierarchy:** the most contrasting value and most saturated colour belong to the thing the player must read first (their unit, the target, the path). Everything else is lower contrast. Detail placement follows the same hierarchy: the eye goes to the most detailed area. (Polycount forum, [polycount comment](https://polycount.com/discussion/comment/1651530/))
10. **Level of detail is consistent across the set.** Items in the same category get the same level of detail, bevel size, edge-wear rule and texture resolution. A single prop that is far more detailed than its neighbours is a defect.
11. **Stylisation is a constant, not a mood.** Choose it once: the shape exaggeration, the roughness (in PBR, make materials rougher than real for cleaner gradients), the flat-colour albedos. Apply it to everything. (Supercell Helsinki practice, [Adobe Substrate magazine](https://www.adobe.com/products/substance3d/magazine/supercell-helsinki-creating-stylized-content-for-clash-of-clans-and-clash-royale.html))
12. **Few colours per material.** Albedo has about 1-2 colour variations per material, with subtle gradients to steer the eye. (Supercell Helsinki)
13. **Reference evaluation:** write why the reference works (shape, value, colour, detail) before judging your own result. Then compare on those same four axes.
14. **Everything gets tested in the real camera and the real screen size.** A phone-sized thumbnail is the final judge, because Roblox players play on phones.
15. **Consistency beats one perfect piece.** Several sources say consistency across the whole game matters more than any single great asset. (Source: [Vendor/Polycount summary](https://www.hitem3d.ai/ai-faq/what-are-the-common-mistakes-when-style-flat-colors-3d-models) (low authority))

---

## Details

### 1. Shape language and silhouette

**What the sources say**
- Shape is the first layer. The role of a thing should be readable before materials and fine detail are added. (rocketbrush)
- One guide cites a "common rule" that about 70% of a design's impact comes from its silhouette and about 30% from details. **This figure has no source. Use it only as a direction, not a number.**
- Proportions control emphasis: large hands, small heads, elongated limbs guide attention. A good silhouette can be ruined by bad proportions. A strong form can be lost under heavy texturing. (rocketbrush)
- Faction logic: if one faction uses angular shapes, every unit in it uses that logic. Proportion systems for heroes vs enemies are defined early, and only deliberate changes are allowed. (rocketbrush)

**Silhouette test procedure (executable)**
1. Render the object from its gameplay camera angle (for your game: the top-down or three-quarter angle the player sees).
2. Set every material to flat black (or replace with a black emission). Keep the background white.
3. Save the image. Ask: can you name the object from the shape alone? Is the object's main axis (tall, wide, leaning) obvious?
4. Put each object next to the others of its type. Any two identical silhouettes = fail.
5. Repeat at icon size (about 64 px and 32 px, a common rule of thumb for game icons, not a standard).

**Shape rules to apply**
- One dominant shape per object. If there is no clear dominant shape, the object fails. (rocketbrush common mistakes)
- Avoid conflicting forms: a round body with sharp spikes and soft limbs at once.
- Irregular or unnatural shapes read as unease; clean geometry reads as tech; flowing curves with controlled spikes read as elegance or power (rocketbrush). These are conventions. Vary them within one shape system.
- **Clash Royale-style consistency (from room8):** mainly rectangles, with circles as rare contrast accents. Do not put circles on every unit. Use them for one or two small accents per unit at most.

### 2. Value structure (the squint test)

**What the sources say**
- Value structure is the skeleton that colour sits on. Set the tonal range first: high-key, low-key or full range. (bugnet-style guidance, [skills summary](https://playbooks.com/skills/vudovn/antigravity-kit/game-art))
- Most readability failures are value failures, not colour failures. (same source)
- Hues at the same value blend into mush at small size. (pixel-art guide, [itch.io/post/12650429](https://itch.io/post/12650429) area, low authority)
- Working in greyscale first to establish clear values and a strong silhouette (card-game art lesson).

**Value test procedure (executable)**
1. Take the final screenshot. Convert to greyscale. Blur (Gaussian, radius about 2-3% of image width) or view at 20% size.
2. Identify the 3 main value groups: light, mid, dark. Each main object should sit in a value group different from its immediate background.
3. Check the playable area. The unit the player must read should be the highest-contrast value in its area.
4. Check the lit side vs shadow side of each form. The shadow side needs to be a distinct value, not a dark mush.
5. Fail if: any main object merges into the background in greyscale; there is no clear light/mid/dark separation; or more than about 3 values appear inside one object.

**Craft rules (craft, unsourced but standard practice)**
- Use a value range that fits the game's key, not the full 0-100 range everywhere. A stylised game often uses a narrower band (for example 25-90) with the highlights reserved for true highlights.
- Keep shadow hues cooler or warmer than the light hue, not grey. (craft, unsourced)

### 3. Palette building

**Rule: 60 / 30 / 10 (proportion of the screen, not a rule about which colour to choose)**
- 60%: base colour family. Often a neutral (ground, sky, stone). Low saturation.
- 30%: secondary family. Architecture or the main unit faction colour.
- 10%: accent. Used for the thing that matters: the player's accent colour, the key highlight, the target.
- Test: count the screen area of each group in the screenshot. Fail if the accent is above about 15% of the frame or the base is below about 50%. (These thresholds are a starting point, **(craft, unsourced)**.)

**Build procedure**
1. Pick one key reference image (or the game's logo) with 3 main colours. Extract those 3. (Bonnie Sorsby approach, [bonniesorsby.com](https://bonniesorsby.com/60-30-10-color-rule/) (interiors, transferable))
2. Make a palette of 6-12 colours total: 3 base-family values (dark, mid, light) plus 2-3 accent values plus neutrals.
3. Lock it. Write it down as a file. Every texture, material and UI element pulls from it.
4. Test under the scene's real lighting. (Low-poly guidance: the palette must work under scene light, where lit and shadowed faces produce readable form, [playbooks summary](https://playbooks.com/skills/vudovn/antigravity-kit/game-art).)

**Hue shifting (craft, unsourced)**
- Shadows shift toward a cooler or complementary hue. Highlights shift toward a warmer hue. Do not just darken or lighten the base.
- Keep the hue shift small (about 10-30 degrees on the colour wheel) so the object stays in its family.

**Saturation control (craft, unsourced)**
- Playable units and key props: highest saturation in the scene.
- Environment and background: 30-60% of the unit saturation. The Banner Saga comparison in room8 uses exactly this split (backgrounds less saturated than characters).
- Clash Royale uses vivid, high-intensity colour (room8). Bright does not mean noisy: keep each colour family tight.

**Colour rules the sources support**
- "Limited palette keeps assets consistent." A mismatch in style or realism (a photoreal asset in a stylised scene) breaks the set. (indie-games article, [bugnet palettes](https://bugnet.io/blog/color-palettes-for-indie-games))

### 4. Contrast hierarchy and focal point

- Contrast of value, saturation and detail should be strongest where the player must look first.
- Background detail is pushed back in value and saturation (bugnet).
- Detail placement: the viewer's eye goes to the highest detail area. Put it on the focal object (the face of a unit, the gate, the key prop) and remove it elsewhere. (Polycount, [comment](https://polycount.com/discussion/comment/1651530/))
- Edge test: important edges must separate from what is behind them. Blended edges = low-contrast failure (flat-colour vendor FAQ).

### 5. Level of detail (LOD) consistency

- **Set rule:** every item in a set (castle pieces, units, props) has the same texel density, the same bevel radius range, the same edge-wear rule, and the same highlight/lowlight approach.
- **Detail budget per item (craft, unsourced):** the number of visible detail features should match the item's size on screen. A small unit gets fewer, bigger details. A large castle wall gets fewer, larger details than a small prop.
- **Mobile LOD:** at phone size, detail below about 4-6 px on screen is noise. Remove it or fold it into value.
- Over-detailing too early is the most common beginner error. Large forms first, detail later (beginner guide, low authority, but consistent with the other sources).
- Ignoring LOD planning,⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​