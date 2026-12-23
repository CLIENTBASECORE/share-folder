---
status: research
type: research
tags: [research, organic-texturing, stylized, skin, muscle, toon, baking, roblox, ugc]
created: 2026-10-30
updated: 2026-12-07
team: Organic texturing
sources: 22
---

# Stylized organic muscle and skin texturing (low-poly, Roblox style)

**Confidence note.** Most of this note comes from search-result snippets and a few fetched pages. Several key sources were unreadable: the Valve GDC 2008 TF2 slide PDF (compressed, no text extracted), the Polycount 403 page, and the Adobe Substance course page (landing page only). Everything marked **(snippet)** was read from a search summary, not the full source. Verify before treating it as settled. No artist breakdown with a full written method was found. Muscle-specific stylized texturing is thin on the open web, so most rules below are cross-source principles rather than one artist's recipe.

## Key rules (TL;DR)
- **Shapes before paint.** Block the silhouette and the big masses first (pecs, abs block, shoulders, thighs, calves), then add muscle lines last. Fine detail is the last step, not the first (80.lv sculpting tips, see Sources).
- **Muscle definition is a value shape, not a line drawing.** Use a few wide tone bands per muscle group (dark side, mid, cream highlight on the top plane). A stylized muscle reads from 2-3 planes, not from a dozen stripes.
- **Highlights sit on the leading edge of each group, lowlights in the deepest crease.** A cream highlight line at the meeting of two muscle groups (pec over abs, delt over bicep, oblique over ribs) and a darker lowlight in the deepest groove. This matches the house rule in [[highlight-lowlight-standing-rule]].
- **Shadows go cool, not black.** Shift shadow hue toward blue/purple and highlights toward warm yellow/orange. Never use pure grey or black skin shadows. Keep the shift subtle (**snippet**: Valve TF2 slides credit a warm-to-cool approach after Leyendecker; pixel-art and digital-painting guides agree).
- **Hue shifts with value.** Darker skin is also cooler and slightly more saturated near the terminator (**snippet**, TF2 slides).
- **Cel edges stay hard.** Toon-style bands should not be softened. Adding a detailed normal map blurs sharp toon bands in engines (Unity forum thread), so keep normal detail subtle or point-sampled.
- **Bake the painted shading into the diffuse.** Roblox does not run a toon shader on your mesh, so the cel bands must exist as painted colour in the texture. The Blender ramp is only a preview tool.
- **No gradient noise.** Keep skin as big flat planes with 1-2 transitions per muscle group. Blurry airbrush gradients read as "photoreal" and fight the stylized target.
- **Use an AO or cavity bake as the base mask** for painted creases. Polycount posters build the skin gradient on top of baked AO (Polycount thread, see Sources). Painting highlights and lowlights everywhere can make the form flat, so keep them to the form edges.
- **Keep the line work thin and broken.** Stylized muscle lines are short, tapered, and interrupted at joints. Do not outline each muscle.
- **Test in-engine at phone distance.** Check silhouette and value at small size before adding detail. If it does not read at 1/3 scale, simplify.

## Details

### 1. Shape language and planes (what to block first)
- **Big-to-small order.** The 80.lv sculpting guide recommends simple forms combined into a silhouette, then body masses refined, then a quick 3D sketch checked from several angles, then fine detail last (80.lv "stylized character art sculpting tips for beginners", see Sources). For a low-poly build this maps to: silhouette shell -> chest plane group -> abdomen group -> arm/leg groups -> edge highlight lines -> final accents.
- **Plane count.** Stylized muscle is built from a few large planes per group. Aim for a flat front plane, a side plane that turns at a clear edge, and one soft-ish top plane for the highlight. Anything with more planes than that is detail, and detail should be painted, not modelled, on a low-poly.
- **Separate forms by masks.** The same 80.lv article separates armour and clothing by masks and extracts them from the body, keeping distinct pieces distinct. For organic skin this means muscle groups are regions on the same mesh, each with its own value band, not separate meshes.

### 2. Painted muscle definition vs geometric muscle definition
- **Painted (recommended for low-poly Roblox).** Muscle definition lives in the texture as light/dark bands and a few cream highlight lines. The mesh stays smooth. This keeps poly count low, which matters for UGC budgets (see Roblox limits).
- **Geometric.** Adding muscle bulge in the mesh gives real silhouette change but costs triangles and fights skinning on R15 joints.
- **Hybrid (likely best for your game).** Use the mesh for the big silhouette (chest slope, abs block, bicep bulge), and paint the edge lines and cool shadows. Muscle lines should sit exactly on the planes where the mesh changes direction, so the paint reinforces the geometry instead of fighting it.
- **Painted vs photographic.** Painting a line where the sculpt would define it is the advice repeated in a Polycount thread (Polycount comment 1983328, snippet): "matching painted muscle values to where the sculpt would define them."
- **Shoulder and delt example.** A Polycount comment says a wider greyscale range on a deltoid or shoulder mass makes it read (snippet). Use the widest value span on the group with the strongest silhouette change.

### 3. Thin crisp highlight lines at muscle group meetings
- **Where to place them.** At the boundary where two groups meet and the upper group catches light: pec lower edge over abs top, oblique upper edge over ribs, bicep outer edge, quad outer edge, calf outer edge, deltoid front edge.
- **How to paint them.** Use a hard-edged brush or a 1-2 px stroke, cream/very light warm colour, one continuous stroke per boundary. Taper ends. Do not repeat the same stroke on both sides of the boundary (only the lit side gets the light).
- **Lowlight.** A darker cool stroke sits in the deepest groove under the highlight, usually on the opposite side of the boundary from the light.
- **Anime/cel rule of thumb (snippet).** A Daz/Carrara forum user prefers crisp cel-shadow boundaries and dislikes softening them. Keep the same rule for highlight edges.

### 4. Cel/toon shading in Blender (preview only)
- **Method (snippet, strayspark / Blender toon guides).** Add a Color Ramp after a Shader to RGB node and set the ramp to **Constant** interpolation. Each stop becomes a hard shading band.
- **Per-material.** Skin, hair, eyes and clothing each need their own ramp or a copied node group.
- **View transform trap.** Blender's default AgX view transform mutes flat colours and makes toon attempts look washed out. Test with Standard if the bands look dull (snippet).
- **Limit.** Shader to RGB only works in Eevee/Viewport. It does not bake into a texture. Use it to check the banding, then paint the same bands into the diffuse by hand or bake them.
- **Vertex normals.** BNPR's Abnormal add-on and its normal sphering notes say vertex-normal editing cleans up toon shadows and works in game engines if vertex normals are imported (BNPR guide, see Sources). Relevant if you need clean shadow terminators on a smooth mesh without a normal map.

### 5. Baking a high-poly sculpt to a stylized low-poly
- **Stylized pipelines often skip the high-poly.** A Polycount reply says a high-poly sculpt is only needed for photoreal targets. Stylized work can paint shading straight onto the low-poly (Polycount, snippet).
- **If you bake from a sculpt, bake a diffuse like a normal map.** A Polycount post says you can bake painted surface info from a high-poly into the low-poly diffuse using a cage, the same way as normal or AO (snippet). Use a cage that matches the body closely; a loose cage smears creases.
- **Base layers.** Bake AO, cavity, and curvature first. Use them as masks for the painted lowlights and for the gradient base (Polycount snippet).
- **Normal maps are optional on stylized skin.** If you add one, keep it low-frequency (pores are noise at phone size). Use point sampling and disable mipmaps if the toon bands blur (Unity forum thread, see Sources).
- **Painted highlights need a palette step.** One painter advises adding warmer or cooler colours as you move to highlights or shadows (Polycount snippet). Keep a fixed 3-4 colour skin ramp per tone: shadow (cool), core, light (warm), highlight (cream).

### 6. Skin colour theory for game lighting
- **Warm light, cool shadow.** Pixel-art and digital-painting guides push shadows toward cool blue/purple and highlights toward warm yellow/orange (snippet, multiple sources). Valve's TF2 slides credit the same warm-to-cool scheme from Leyendecker, with shadows going cool, not black, and saturation rising at the terminator (snippet).
- **Reversal is allowed.** A sourced example shows cool highlights with warm shadows as a stylistic choice (snippet). Pick one scheme and keep it across the whole character.
- **Skin-specific hue notes.** The chin and jaw often sit cooler; under-eye shadows read bluish-purple (digital skin guide, snippet). Use these as shadow hue shifts, not as separate colours.
- **Environment bounce.** Reflected light from nearby coloured surfaces (a blue sky, a red wall) tints shadows. For Roblox arena lighting, tint shadows toward the arena's ambient colour (snippet, painting guide).
- **Keep it subtle.** A game-art tutorial advises avoiding heavy warm/cool mixing; a light shift is usually enough (snippet).
- **Palette size.** For a whole character, a small deliberate palette works (pixel-art guide suggests 8-32 colours for a whole scene, snippet). For one skin tone, 4 values is enough.

### 7. Anime and cartoon rendering references
- **Arc System Works, Guilty Gear Xrd (GDC 2015, Junya C. Motomura).** The team started from clean two-tone shading because a binary lit/unlit model lacks the nuance for subtle volume (Sketchfab summary, snippet). Shadows were touched up by hand to feel drawn. Each character had its own light vector, animated with the character to keep the look consistent frame to frame (Polycount relay, snippet). Occlusion and normal editing steered where light falls.
- **Lesson from Xrd for us.** Light direction per character is a feature we can fake: paint the shadow shape on the diffuse so it does not depend on the engine light. Roblox's light moves; a painted shadow does not, so do not rely on it for hard cel edges in dynamic light.
- **Anime shading tools.** Unity's Anime Shading Plus includes SDF face-shadow baking. Anime Shader Studio (Blender) offers soft or sharp cel shading with warm and cold shadow options (product pages, snippet). Both are references for the shading model, not for Roblox export.

### 8. Overwatch / TF2 style value and silhouette
- **Rim light and silhouette (TF2, snippet).** The TF2 slides describe silhouettes emphasised with rim highlights rather than dark outlines, and clothing folds designed to echo the silhouette in shaded areas.
- **Value hierarchy is the common failure.** An 80.lv comparison argues Overwatch's clean designs rarely show a strong value hierarchy, so they read as flat (80.lv "comparing team fortress 2 and overwatch art direction", snippet).
- **Blizzard tech numbers (old, about 10 years).** A GosuGamers article on Overwatch tech art gives a hero's highest LOD at about 30,000 triangles and a 24-bit blood map used to fake subsurface scattering on skin (snippet). This is old and may not reflect current practice, but it confirms that a cheap SSS fake can live in a mask texture.

### 9. Stylized muscle breakdown patterns (what to copy)
These are patterns repeated across sources, not one artist's recipe:
1. Silhouette first in greyscale. Check it reads at small size.
2. Block 3-4 value groups per body region (dark, mid, light, cream highlight).
3. Paint the cream highlight on the leading edge of each muscle⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​