---
type: analysis
status: current
tags: [context-pack, blender, bake, export, upload, your game]
created: 2026-11-06
updated: 2026-12-16
sources: 9
---

# Pack: Blender bake, mesh export and Roblox import

- For palette and layered materials, see [[colour-palette-recipe-howto]] (December study checks).

- For trace wording and assembled budgets, see [[model-blueprint-workflow]] (December study checks).

> [!warn] New model rules, December 6th, 2026 (creator; [[standing-rules]] MPR-01 to MPR-06). They win over any older step on this page.
> - **MPR-03:** Blender is for the **grey clay model only**. All texturing is done in **TextureCraft**, never in Blender (no Blender bakes or colour painting for new work). The Blender texturing, painting and bake-to-texture steps below are ~~superseded for new work~~ (2026-12-06); they stay only as history.
> - **MPR-04:** shape previews are plain grey clay from several angles (front, back, side, 3/4, top, player camera). The "flat placeholder colours" plain-mesh stage is superseded.
> - **MPR-01 / MPR-02:** never inside out (run `check_normals.py` plus a one-sided render; back and side shots in Studio); never primitives (no Roblox Parts or unedited Blender primitives).
> - **MPR-05:** no strong white highlights; a highlight is a slightly lighter shade of the local colour ([[substance-texturing-howto-part3-highlights-glow-lighting-2026-12-06]]).
> - **MPR-06:** one model or project uses one texture set: matched value and saturation range and one texel density (the trait roller was "wildly inconsistent").
> - **Texture method (current, creator picked A on December 6th, 2026):** paint by [[texture-method-video-study-2026-12-06]]; the older substance-texturing-howto pages are superseded where they clash. The Critic grades against it (model kit).


Filing new pages from this job: [[filing-rules-job-blender-modelling]].

**Use when:** unwrapping, texturing, baking, previewing or exporting any Blender asset, and getting meshes and maps into Studio. Load the `blender-bake` skill ([[blender-bake-method]]) first (full method). Every asset pack sends you here for the pipeline.

**TEX-TILE (2026-12-07):** buildings and anything over about 1,000 square studs use repeating 1024 textures with world-scale UVs (`world_uv.py`, all faces in one call), never one painted atlas. One density per building, at least 25 px per stud; check walls sideways and upside down 0%, strips across at most 2%, seam jumps at most 5% (fix curved parts by hand): [[procedural-texturing-howto]].

## Must-read pages, in order
1. [[texture-draft-sheet-video-only-2026-12-06]]: grey clay in Blender, textured in TextureCraft. (The castle bake method, [[blender-bake-master-process]], was retired for texturing on 2026-12-07.)
2. [[modular-high-detail-build-method]]: when to section a building (not "every piece its own model", 2026-12-04), getting modules into Roblox.
3. [[roblox-image-upload-and-bake]]: `upload_image` over localhost, long bakes, gray meshes.
4. [[roblox-mesh-import-placement]] (memory) and melee units howto "Adding to the game" for unit pieces.
5. [[highlight-lowlight-standing-rule]], [[castle-art-rules]].
6. Newest build error log entries (most of them are about this pipeline).
7. For any painted texture (TextureCraft, Substance, Blender paint): [[texture-method-video-study-2026-12-06]] (CURRENT texture method, creator picked A on December 6th, 2026; the three older guides after it are superseded, use them only for non-clashing numbers), then [[substance-texturing-howto-2026-11-28]] (painted light, tinted shadows), [[substance-texturing-howto-part2-detail-dirt-wear-2026-11-29]] (value range, dirt, wear, checklist) and [[texturing-material-dirt-wear-map-2026-11-29]] (per material), then [[substance-texturing-howto-part3-highlights-glow-lighting-2026-12-06]] (highlight caps, crystal glow, lobby lighting, detail density; run `texture_chalk_check.py`).

## Locked decisions and numbers
- **Bake preview superseded 2026-12-06.** Grey clay → approved palette → TextureCraft → approved import.
- **Highlights** are thin, even, scaled to the size of the piece, mostly on rock; none on wood, glass or metal; never a harsh white seam (creator, 2026-12-05); **lowlights** at the deepest points on every asset; blend highlights toward a pale version of the colour, never add light. ~~**Highlights** where groups and planes meet, **lowlights** at the deepest points, on every asset; blend highlights toward a pale version of the colour, never add light (orange went lime) ([[standing-rules]]).~~ (superseded 2026-12-05)
- **Light vector x = 0** on unit bakes (symmetric); rolling or turning objects get no directional light.
- **No vertex colours** in any FBX (`colors_type="NONE"`, search for `LayerElementColor`); unit colour through `MeshPart.TextureID` ([[standing-rules]] 2026-11-01).
- **Bake material Metallic 0**; metalness from a flat white map on gold and bronze.
- **Previews use the Standard view transform** (AgX desaturates bright colours) (build error log 2026-11-06).
- **Surfaces face outward:** run `check_normals.py` and a one-sided render before every upload; trust signed volume over the picture.
- **Texture budget (recommended, waiting):** 1024 max, 512 atlas, 256 tiny props (decision register).
- **CPU cap:** `blender_capped.ps1` from the PowerShell tool: `& powershell -NoProfile -ExecutionPolicy Bypass -File <launcher> "<absolute script>" args`, no extra `--`; watch the first minute for a Blender process.

## Full audit rules (creator, 2026-12-05; each one broken is a failure)
- Palette and texture set first. Shape is a model, tiny detail is a texture ([[mesh-vs-texture-detail-rule]]); detail budget follows viewing distance.
- Roof = one plane with tile texture; windows and clocks = shape plus painted detail; pillars simple; flames are particles; high candles about five faces.
- No floating, clipping, z-fighting, inside-out, cut-off parts, visible seams or blurry textures; nothing modelled where players never look.
- Wood never glossy, gold metallic, crystals clear, standard gold and metal textures ([[standard-stylized-gold-and-silver-metal-textures]]).
- Front face straight to the front. One model per weapon, crown or staff; teeth are part of the skull.

- **FGA-20 (2026-12-05, creator-locked, all stylized games):** The stylized style is low-poly meshes plus very high-effort, high-quality textures, with most of the detail in the texture.
- **FGA-21 (2026-12-05, creator-locked, all stylized games):** Import the mesh and its SurfaceAppearance separately, so the texture can be swapped without re-importing the model. Shared atlas SurfaceAppearances are allowed and encouraged.
- **FGA-22 (2026-12-05, creator-locked, all stylized games):** Gold and metal use the standard textures in [[standard-stylized-gold-and-silver-metal-textures]] unless the creator says otherwise. Do not paint a new gold or silver.

## Steps
1. **Model** in modules, one mesh per module and material group, named `<Module>_<Group>`; front −Y in Blender; overlap pieces 0.06 to 0.14.
2. **Unwrap:** smart-project per group; never re-UV a printed face.
3. **Bake** (Cycles) per mesh: colour (and normal for map pieces); save each image to a file **before** copying or scaling it; check the pixel range is not all zero. Long bakes save a WIP `.blend` every few pieces and resume. Fill empty material slots first.
4. **Preview** front, three-quarter, side, back, top; Standard view transform; confirm the frames are newer than the build. Stop for approval.
5. **Check:** `check_normals.py` (or `check_baked.py` / `check_flags.py` for signed volume and open edges) on the baked file.
6. **Export** FBX per group around its part centre with a `fbx/manifest.json`.
7. **Upload meshes:** `upload_all.ps1` (Open Cloud) → `asset_ids.json`; rerun to finish a dropped run (it skips done ids); filter files by the batch's own names. Ids are **Model** assets: insert with `insert_asset` (or `InsertService:LoadAsset`) and lift out the MeshPart; `CreateMeshPartAsync` refuses them.
8. **Upload textures:** serve the folder with `python -m http.server <free high port> --bind 127.0.0.1 --directory <tex>` (check the port with `netstat` first; serve flat folders; restart after new bakes); `upload_image` with an `imagePaths` array in batches of 4 to 6 → `texture_ids.json`.
9. **Import:** compare imported `Size` with the manifest before any scaling; measure one piece's position against Blender before placing the rest (pieces built facing −Y need an extra 180° turn). Unit pieces: SmoothPlastic, white, unanchored, massless, no collision. Map pieces: `SurfaceAppearance` on the template, precise collision on walkable pieces.
10. **If textures stay blank:** wait; check with LogService in a play Client for "being generated"; do not recreate SurfaceAppearances; restart Studio if files check out.
11. **Re-upload the mesh** of every group whose texture was rebaked (new UVs).

## One model rule (creator, 2026-12-04)
**One model if it never separates (creator, 2026-12-04):** parts that never separate are ONE model. Split only what moves or comes apart, or a very high-poly building (sectioned into big pieces). Aim low poly: the fewest faces that keep a recognisable silhouette with no obvious seams. Most detail comes from the texture, not the faces. Full rule: [[merge-or-split-meshes-rule-2026-11-29]].

## Merge or split (creator, 2026-11-29)
Merge by default (one mesh per texture set, up to 15k tris); split only for a written reason; paint flat decoration; no mesh under 100 tris unless it moves or is instanced; no visible gaps. Read [[merge-or-split-meshes-rule-2026-11-29]].

## Concept first, then model (Researcher 2, 2026-12-06)
Before any shell or model: a **buildable concept sheet** (plain light background, FRONT/SIDE/BACK/3-4 at one scale and ground line, Roblox R6 figure about 5 studs for size, ratios, callouts for pillars/roof edge/windows, part-count table, grey clay or flat colour, no strong highlights). The creator picks it; the Modeler builds from its measured ratios; the Critic overlays the clay silhouette on the sheet (90%+, [[model-blueprint-workflow]]) and checks counts and contacts. Nothing is modelled that is not on the sheet. How: [[concept-first-modelling-howto]]. Where the images come from (our `generate_image` is out of quota; local ComfyUI recommended, needs the creator's OK): [[free-image-generation-howto-2026-12-06]].

## Palette sheet before painting (creator, 2026-12-06)
In creator-led games: once the clay is approved, make a colour and texture palette sheet (zones as dark/mid/light hex swatches, surface share, accent and warm notes, a texture swatch per material). Submit it for review and wait for the creator's approval before you paint anything in TextureCraft. Recipe and example: [[medieval-house-colour-texture-study-2026-12-06]] (cool hue-family base, one saturated accent, small warm notes, four value tiers, quiet big flats).

## Gates
Clay approval → palette approval → texture approval → normals check → authorised import.

## Top mistakes (from the logs)
1. **Bash-launched `blender_capped.ps1` hung for 2 hours** or rendered nothing; relative paths loop forever; an extra `--` breaks arguments (build error log 2026-11-05/06).
2. **Old log read as a fresh result** after Blender never ran; delete the old log and check the sheet changed (build error log Blender runner refused).
3. **All bake maps black** from copying the image before saving (build error log Linia body bake).
4. **Bake preview desaturated** a glowing yellow (AgX) (build error log).
5. **Washed-out first bake** (ramp top near cream) (build error log Bulwark); too-dark set-piece bake (ambient 0.45) (build error log 2026-11-06).
6. **Meshes 100 times too big, then 1/100 size** from a blind factor (build error log Midas import, Seraphine).
7. **Wrong uploads** from a loose file filter (build error log Set piece bake).
8. **Port taken** → "Unable to read file" (build error log Text⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​