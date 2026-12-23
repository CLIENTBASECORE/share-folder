---
type: analysis
status: current
tags: [hair, r6, workflow, study, characters, method]
created: 2026-12-01
updated: 2026-12-07
sources: 3
---

# R6 anime hair workflow: study of the creator's illustrated PDF (2026-12-01)

**Summary.** The creator sent an illustrated R6 character modelling workflow plus two of its results: a Broly hair deconstruction and a Megumin bust turnaround. He said: "comb through this in detail. it has good result so the process ought to be helpful. our hair is rather flawed currently so this should help alot." This page records the method. Its rules are folded into pack hair, [[short-anime-hair-method]] and [[long-anime-hair-method]], and the two hair skills point here. Where it conflicts with an older hair rule, this method wins (references he told us to study override older rules, MEMORY "Later wins" 2026-11-14).

Sources: `<project folder>/Anime R6 Character Modeling Workflow - Illustrated.pdf` (13 pages), `<project folder>/broly hair deconstruct.png`, `<project folder>/meguminbust.png`.

## 1. Set up before any hair (PDF p.3)
- Work on a **copy** of the R6 rig and take a **baseline bare-rig render** first.
- Line the reference up with that render at the **same head height and view angle**.
- On the reference, mark five landmarks: **crown, part, lowest bang, temple tips, nape**.
- When a view is hidden in the reference, use a second reference, or write down the shape you inferred. Never guess silently.
- When the cut is defining, make a **front, profile and rear hair sheet** first (the Megumin bust is exactly that sheet). This joins our plan sheet ([[hair-plan-sheet-howto]]).

## 2. Build from the silhouette inward (PDF p.6)
1. Fit **one continuous crown** to the head (no gaps, no separate cap pieces showing).
2. Shape the **broad front locks** from their left and right outlines on the sheet.
3. Each lock has three zones: **bury the root** in the crown, let the **middle emerge** with fullness, and **release the end** into a sharp tip. Vary the tips.
4. Carry the outer bangs on into the **temple and side layers**, then turn them toward the **nape**, so it reads as one flow, not separate patches.
5. **Quarter-turn check:** in three-quarter view the forehead opening keeps its shape, and the temple joins the fringe cleanly.
6. Add the few **cel highlights only after the outline works**.
- Three-view check: **front** (forehead opening), **profile** (locks overlap), **rear** (layers lead into the nape).

## 3. Keep the volume, seat the roots (PDF p.7)
- If hair floats, keep the approved outer tips. Refit the **roots to the real head**, and build fullness through the **middle of each lock**, not by scaling.
- Check the **centre part against the forehead** in three-quarter view.
- Overlap short temple locks into the side fan. **Remove bulky downturned side clumps by the ears**: that alone cleared the silhouette.
- Paint exposed roots in the **neighbouring lock's colour** to kill dark patches.
- **Magenta diagnostic (6 views):** make the scalp or support mesh magenta, then render front, profile, rear, the opposite three-quarter, from above and from below. Any magenta = exposed support, so recess or cover it. Restore the material before delivery. (Our magenta test was top and side only; it is now **6 views**.)

## 4. Layer stack and lock shape (Broly deconstruction)
- Build order: **base cap + fringe -> top crown spikes -> mid fan -> outer layer -> full**. Each tier is shown alone before it is added.
- Five value tiers, **darkest at the base and lightest on the top tier**. Depth comes from colour per tier, not from lighting.
- Lock shape is a **leaf or blade**: wide base, a curve along its length, a sharp tip, a light top face, a darker underside, and **one light stripe** along it.
- Spikes radiate from the crown point. A central part sends bangs curving over the forehead; the back fans down to the nape.

## 5. Bob with long sidelocks (Megumin bust)
- Chin bob with **long sidelocks past the shoulders**, a fringe with **sharp uneven tips**, round crown volume, back layers in pointed tips to the nape with an **under-layer V**.
- Only **a few short streak highlights** near the crown, not a full ring.

## 6. Hair and the face (PDF p.8-9)
- The face sheet stays **free of hair**; paint the features over transparency.
- The fringe is **separate geometry**. Judge the face proportions **with the fringe on**.
- **Gaze check:** the eyes must read under the fringe in front and three-quarter view.

## 7. Revision discipline (PDF p.1, p.12-13)
- Three passes: **flat-colour silhouette -> three-quarter depth -> cel paint pass** with tapered shadows.
- Keep a copy of the version the creator liked. Each revision changes **one named feature** and is compared from the **same camera, scale and lighting**. If likeness drops, go back to the preferred version.
- At least **3 real revision passes** before showing: silhouette and fit, then layer build and overlap, then shading and close-up cleanup. **Three views of one build count as one review.**
- Final check: **game size** (does the head read as clearly as the Megumin benchmark?), **portrait** (face under the fitted hair against the reference), then the hardest junction cropped and compared directly.
- Before delivery: front at game size, both three-quarters, profile and back. Rotate each R6 limb once to catch clipping, then restore the pose.
- Blurry seam or grey dashes: check the **texture edge, UV stretch and overlapping surfaces before touching the lighting**.

## What changes for us (gaps in our old method)
| Old | Now |
|---|---|
| Magenta test from top and side | 6 views including from below and the opposite three-quarter |
| Build from the nape up | Silhouette inward: crown, front locks, temple, then nape |
| Volume from more layers | Same, plus fullness in each lock's middle; roots buried |
| Highlights in the paint step | Only after the outline passes; Broly tiers use value per tier |
| 3 analyses + 2 revisions | Plus: 3 revision passes, one named feature each, same camera |

## Related
pack hair · [[short-anime-hair-method]] · [[long-anime-hair-method]] · [[hair-plan-sheet-howto]] · [[head-and-hair-mistake-prevention]] · [[anime-hair-layout-grammar-2026-11-14]]

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-hair]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​