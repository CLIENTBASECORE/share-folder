---
type: howto
status: active
tags: [3d, modelling, concept, turnaround, orthographic, silhouette, blueprint, method, prompts]
created: 2026-12-06
updated: 2026-12-07
sources: [2026-12-06-concept-first-and-free-image-gen-sources, the feedback log, architecture-design-principles-howto]
---

# Concept first, then model: how-to (Researcher 2, December 6th, 2026)

**Summary.** The creator asked how we make better models by drawing concept images first. Most of our shape fails in the December 1st to 6th, 2026 feedback log were things a good concept would have settled on paper: wrong proportions (about 6 of 17 building verdicts), parts that do not connect, clip or sit in the wrong place (about 6 of 17), and too little or inconsistent detail (about 11 of 17; the groups overlap, my hand tally, small N). A **buildable concept** is not a pretty picture: it is a plain-background sheet with front, side, back and 3/4 views at one scale, a Roblox figure for size, callouts for the parts that kept failing, and a few measured ratios. The Modeler builds from the sheet's measurements, and the Critic checks the clay model against the sheet by silhouette overlay. Where the images come from is in [[free-image-generation-howto-2026-12-06]]. Evidence and links: concept first and free image gen sources.

This page adds detail to [[model-blueprint-workflow]] and modelling workflow three stages; it does not replace them. Building shape rules stay in [[architecture-design-principles-howto]].

## 1. What a concept would have prevented (feedback log, December 1st to 6th, 2026)
| Fail class | Creator's words (short) | A concept fixes it by |
|---|---|---|
| Proportion | Gold Shop "too tall"; roof "too small relative to the building below"; Challenge Board "way too short relative to its horizontal length"; Sanctum hallway "1.3x longer"; clock "too small" | Ratios written on the sheet (height : width : depth, roof : body, door : figure), measured on the front panel |
| Parts do not connect, clip or float | pillars "don't connect to the roof"; pillars "touch the ground", "remove clipping"; stairs low then above the guide; window that "comes down like a door" with a beam in front; side pillars stick out past the roof | A side view and a callout "what holds what" for every pillar, beam, stair and opening; one job per opening (window or door, never both) |
| Too little or inconsistent detail | "more detail", "empty and lacks detail", pillars "look like three rectangular blocks", front "one flat plane", window count differs | Detail callouts at 2-3 sizes (pillar base, capital, window reveal, roof edge) and a part count table |
| Invented ornaments | rounded corners "I didn't ask for"; castle pillars; spikes and merlons; crystal tips on roofs | A rule: nothing is modelled that is not on the approved sheet; extra ideas go back to the creator as a new concept |
| Wrong real-life shape | Coliseum "one side slightly higher" like the real one | A silhouette panel drawn from the real reference, asymmetry included |
| Restart from scratch | Ascension round 3 "DENIED (redo it from scratch)"; Gold Shop refine "DENIED"; Deck redo | Six shape concepts picked by the creator **before** any model (this worked: "3, but refine it", Gold Shop concepts, December 6th) |

What a concept cannot catch: mesh clipping, inside-out faces, open seams, texel density. Those stay with the geometry checks (MPR-01, `check_normals.py`, measured gaps = 0).

## 2. How teams go from concept to model (what works elsewhere)
Sources are mostly tutorials and vendor guides (grade B/C, see the sources page). The consistent pattern:
1. **Thumbnails and silhouettes first** (small, one flat colour). Judge shape before anything else; a design that fails as a black shape will not be saved by detail.
2. **Blockout in 3D** with simple low-poly shapes and a flat grey value, to settle mass and proportion (Rookies and Creative Bloq tutorials). We already do this as clay shape concepts.
3. **Value study** (two or three tones, light from one side) to check that big shapes read before small ones. For the high bird's-eye match camera, read the shape at phone size.
4. **Orthographic views and turnaround sheet** at the asset handoff, with detail callouts and source files (Virtuall guide). Not every concept artist draws orthographics (Polycount); the modeller then has to infer them, which is how mismatched backs and sides get made. We do not allow that: the sheet carries the views.
5. **Concept becomes the blueprint**: views placed as reference planes, the modeller matches silhouette, then ratios, then detail. We use the outline-match loop (90% or more, [[model-blueprint-workflow]]).

## 3. What a buildable concept sheet contains
A sheet is one image (3:2) or several, built to this checklist. Missing a line is "not buildable".
1. **Plain flat light background, no ground shadow, no text but view labels.** A plain background lets a script cut the silhouette (threshold) for the overlay check in section 6.
2. **FRONT, SIDE, BACK, plus TOP or 3/4**, in true orthographic look (no perspective), **same scale, one shared ground line**, heights aligned.
3. **Scale figure**: a standard Roblox R6 figure (about 5 studs tall: head 1, torso 2, legs 2) at the front and side views, plus a stud grid or a height scale (0, 5, 10, 20 studs).
4. **Ratios written on the sheet** (measured from the front panel by the Researcher or Modeler, not trusted from the generator): height : width : depth; roof height : body height; door height : figure height; column spacing : column width; step heights.
5. **Callouts** for the parts that kept failing: pillar base and top, roof edge and supports, each window reveal, door frame, any clock or sign (with depth: how far it projects).
6. **Part count table**: windows, doors, pillars, steps, roof tiers. (Sanctum: one window on the front top, not two.)
7. **Our stylised look**: between stylised and realistic, nearer stylised; simple readable shapes; thin outlines (about 2 px); lower-saturation grounded colours; sharp corners unless the creator asked for round.
8. **Shape-only discipline.** For the shape stage the concept is **matte grey clay look (flat colours only if the creator asks), no strong white highlights, no painted texture detail** (MPR-04, MPR-05). Texture detail is TextureCraft's job later; a glossy concept teaches the wrong highlights (the trait roller "chalk" fail).
9. **Opening and contact notes**: which openings are real doors (players or NPC enter), which are windows, where each pillar meets ground and roof.

## 4. Prompt patterns for consistent turnarounds
Facts from vendor and community guides (grade B/C); not all tested by us. **Test on our look before trusting** (section 8).
- **Three parts:** (1) style, (2) exact subject description, (3) layout: "one 3:2 sheet, labelled FRONT, SIDE, BACK and 3/4, strict orthographic, same scale, one ground line, plain flat light-grey background, flat even lighting, no perspective, no props, no text except the labels".
- **Adding "front view, side view, back view" to an ordinary prompt usually fails**: the model treats it as mood, not layout. Say "sheet", "panels", "labelled".
- **Consistency comes from a reference image, not from repeating words.** Make and pick the **hero view first**, then ask an **image-editing model** (Nano Banana style, FLUX.2 klein edit, Qwen-Image-Edit, FLUX Kontext) to "show this exact design from the side / back, same scale, orthographic". Fixed seeds do not hold a design across different prompts.
- **Say what must not change:** "do not redesign, keep the same door, window count, pillar count and roof".
- **Count words:** "exactly one window on the front top", "exactly four pillars". Models drift on counts; check every sheet by eye against the part table.
- **Scale figure in the prompt:** "a standard blocky Roblox character about one tenth of the building height at the front view". Verify the ratio by measuring; models often draw the figure too big.
- **Clay variant:** append "matte grey clay render, no texture, no highlights, soft ambient light".
- **Wildcard:** one third of concepts get a labelled wildcard prompt with no references (`wildcard` skill).
- **Known limits:** generated "orthographic" views are rarely exact (heights differ across panels by a few percent, backs get invented). Section 6 turns this into a check.

## 5. Where it slots into our pipeline
| Stage | What happens | Notes |
|---|---|---|
| 1 Concepts | Four plus two wildcard shape concepts, grey clay only (MPR-04; flat colour only if the creator asks). Creator picks one. "Refine" = real shape work, not nudges (Gold Shop, December 6th). | Images from the image path in [[free-image-generation-howto-2026-12-06]] or Blender clay |
| 1b Sheet and spec | From the picked concept: hero, turnaround (with scale figure and callouts), exploded view. Measure ratios by script; write `blueprint/spec.md`. | Vision step: the agent can read the images itself; a Gemini vision call is optional ([[model-blueprint-workflow]]) |
| 2 Basic model | Blender **grey clay only** (MPR-03). Model from the spec. Run the outline-match loop each pass. | Previews from the Blender viewport on a normal dark background (MPR-07) |
| 3 Texture | TextureCraft, one texture set (MPR-06), no strong white highlights (MPR-05) | Concept colours are a palette hint, not a texture |
| 4 Studio | Import only with approval | |
The creator picks the concept. Changes the Critic wants to the design go to the creator first (creator-led-work-only rule, 2026-12-05).

## 6. How the Critic checks a model against its concept (silhouette overlay)
1. **Cut the concept silhouette:** crop the front panel (and side panel), threshold against the plain background to a black mask, keep the ground line.
2. **Check the concept agrees with itself first:** the front and side panels' heights must match within about 5% (derived rule, untested; check with a script such as the panel height column in compose_review.py --measure) after scaling to the scale figure. If not, the concept is wrong; fix the concept before judging the model (a rule I derived; test it on the first use).
3. **Render the clay model in orthographic front and side**, same framing, black on white.
4. **Overlay and score:** `compose_review.py --ref <panel> --render <render> --out <dir> --measure`, `world_gate.py` for orthographic sheets, and `silhouette_check.py` (fill, solidity, protrusions). Existing target: **90% or more** ([[model-blueprint-workflow]]).
5. **Read the gap map, not only the score:** list where outline differs (roof overhang, pillar spacing, height) worst first; the Critic's numbered fixes name these.
6. **Counts and contacts:** compare the part count table (windows, pillars) and measure contact gaps (pillar to ground = 0, pillar to roof = 0, no pillar past the roof edge).
7. **Evidence for the Critic's model kit:** concept sheet, ratios, spec file, overlay images with score per round, clay previews from the Blender viewport.
Silhouette overlay catches proportion and outline. It does not catch detail depth; use the callouts and the architecture checks for that.

## 7. Roles
- **Researcher or Designer:** concept images and sheets, ratio measurements.
- **Creator:** picks the concept.
- **Modeler:** builds from the spec, runs the outline-match loop.
- **Critic:** overlay, counts, contacts. 
- Any agent that calls the image tool asks only for shape sheets; the picture is a reference, never a texture source.

## 8. Test before relying on it (open)
- Make one turnaround for an existing approved model (for example the Gold Shop) with each candidate image model and measure: panel height agreement, figure ratio, part counts correct (yes/no), look match to our style.
- Record pass/fail per candidate in [[free-image-generation-howto-2026-12-06]].

## Related
[[model-blueprint-workflow]], modelling workflow three stages, [[architecture-design-principles-howto]], [[standing-rules]] (MPR-01 to MPR-07, BLD rul⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​