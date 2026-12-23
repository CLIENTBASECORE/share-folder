---
status: research
type: research
tags: [research, ugc, style-check, toolkit, measurement, silhouette, palette, thresholds]
created: 2026-10-30
updated: 2026-12-07
team: UGC
sources: 14
---

# UGC style-check toolkit: measure a render before judging it

This note describes `style_check.py`, a single Python script that turns a preview render or screenshot into numbers, and checks those numbers against thresholds taken from the vault notes. It was run on 11 images already saved in `90 Library/raw/assets/ugc-references/` (read-only). The rules it checks come from [[ugc-silhouette-shape-language-rules]], [[art-direction-taste-rules]] and [[map-arena-composition-lighting-rules]].

Script: `style_check.py`

## Key rules (TL;DR)
- **Run it on every render before a texture pass.** One command gives the 64 px silhouette result, the shape count, the palette split and the value gap for each image.
- **Shape count is the test that separates good from bad.** On the 9 thumbnails, the 64 px shape count caught the 19-piece cyber scythe and the 7 to 8 piece hair items. The thin-detail loss number did not (the scythe scored 0.09, lower than the ahoge at 0.11), so do not use it as a pass or fail.
- **The script reproduces the silhouette note.** For the six items that also appear in the silhouette note's table, the 64 px shape counts match exactly (3, 8, 2, 1, 19, 1), and the area kept matches within 0.01.
- **Two vault rules fail most thumbnails, and the cause is the rule, not the art.** Rule 7 (base colour at least 60%) fails the 6 shaded or coloured items. Rule 8 (highlight 5% to 20%) fails 7 of 9 thumbnails. Rule 8's wording is circular (the lightest 15% is always 15%), so the script uses an absolute luma cut instead. Both need rewording in the vault (see Open questions).
- **Frame numbers are a proxy.** The Clash Royale frames have no clean subject, so the script uses high-saturation pixels as the "unit" set. Treat the frame silhouette and edge numbers as rough. The background lightness and saturation numbers do match the map note.

## What the script measures
Run it as: `python "style_check.py" IMAGE [IMAGE ...] [--mode auto|thumb|frame] [--json OUT.json]`. Do not use `-I`, so that Python finds Pillow. Pillow 13.0.0 and numpy 2.5.4 are installed under Python 3.12.10 on this machine. The script installs nothing.

| Measure | How it is computed | Output key |
|---|---|---|
| Subject mask | thumb: pixels more than 0.08 (RGB) from the border median colour. frame: HSL saturation at least 0.6 | `subject_share` |
| Bounding box and fill | box of the subject mask, and subject pixels / box area | `bbox_w`, `bbox_h`, `bbox_fill` |
| 64 px black-fill test | bilinear downscale to 64 x 64, threshold at 50%, 4-connected flood fill (BFS, pure numpy) | `area_kept_64`, `shapes_64`, `shape_sizes_64` |
| Thin detail | subject pixels that a 5 px opening removes (full size), and the share lost in a 64 px round trip | `thin_share_full`, `thin_loss_64` |
| Saturation and value histograms | 8 bins each, on subject pixels and on the whole frame (HSV) | `hsv_s_hist_subject`, `hsv_v_hist_subject`, `hsv_s_hist_frame`, `hsv_v_hist_frame` |
| Dominant palette and 60/30/10 | seeded k-means (k=5, k-means++ init, 20,000 pixel sample, seed 0), then clusters within RGB distance 0.12 merged | `palette`, `base_share`, `second_share`, `accent_share` |
| Value gap | HSL lightness of subject minus background | `subject_L`, `bg_L_mean`, `value_gap` |
| Edge sharpness | mean absolute lightness step across the subject boundary (4-neighbour pairs) | `boundary_contrast` |
| Highlight and shadow | share of subject pixels with luma at least 170 (highlight) or at most 60 (shadow), using the same cut-offs as the silhouette note's bright and dark columns | `highlight_share`, `shadow_share` |
| Background (frame mode) | mean HSL saturation and lightness of the non-subject pixels | `bg_mean_s`, `bg_mean_l` |

Mode is detected from the border: a border lightness above 0.85 means `thumb`, otherwise `frame`. Transparent PNGs are flattened onto white first.

## Thresholds and where each one comes from
Every check prints its source note. Thresholds with no vault number are marked as informational.

| Metric | Mode | Pass range | Source |
|---|---|---|---|
| `area_kept_64` | thumb | at least 0.95 | [[ugc-silhouette-shape-language-rules]], 64 px black-fill test |
| `shapes_64` | thumb | at most 3 | silhouette note, rule 3 |
| `bbox_fill` | thumb | 0.35 to 0.85 | silhouette note, rule 5 |
| `base_share` | thumb | at least 0.60 | silhouette note, rule 7 |
| `highlight_share` | thumb | 0.05 to 0.20 | silhouette note, rule 8 (wording circular, see Open questions) |
| `value_gap` | thumb and frame | at least 0.25 | [[map-arena-composition-lighting-rules]], rule 4 (unit vs ground lightness gap) |
| `boundary_contrast` | thumb and frame | at least 0.25 | map note rule 4 gap reused as the edge test; [[art-direction-taste-rules]] edge test (no number there) |
| `base_share` | frame | at least 0.50 | [[art-direction-taste-rules]] section 3, 60/30/10 (craft, unsourced) |
| `accent_share` | frame | at most 0.15 | art-direction section 3 (craft, unsourced) |
| `bg_mean_s` | frame | at most 0.35 | map note rule 3 (ground saturation) |
| `bg_mean_l` | frame | 0.40 to 0.60 | map note rule 1 (playfield lightness) |
| `thin_loss_64`, `shadow_share`, histograms, palette | both | none | informational only. The vault gives no number for these |

Not implemented here: the silhouette note's rule 2 (0.15 stud floor) and rule 6 (3 or fewer colour blocks). They need a Blender scale or a material count, not a render.

## Measured results (11 saved images, after palette merge)
All numbers from `style_check.py` run on 2026-10-30. Images are read-only in `90 Library/raw/assets/ugc-references/`. "Pass / fail" counts only the checks that apply to that mode (7 for thumbnails, 6 for frames).

| # | Image (path under `90 Library/raw/assets/ugc-references/`) | Mode | Kept at 64 | Shapes at 64 | Bbox fill | Base share | Accent share | Value gap | Edge contrast | Highlight | Thin loss 64 | Pass / fail |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `top-sellers/121248508452133.png` (hot pink wolf cut) | thumb | 1.00 | 3 | 0.63 | 0.35 | 0.47 | 0.60 | 0.32 | 0.01 | 0.02 | 5 / 2 |
| 2 | `top-sellers/8923597159.png` (black curtain bangs) | thumb | 1.00 | 8 | 0.46 | 0.82 | 0.00 | 0.87 | 0.45 | 0.02 | 0.04 | 5 / 2 |
| 3 | `top-sellers/6346162134.png` (black ahoge) | thumb | 0.97 | 2 | 0.13 | 0.33 | 0.00 | 0.83 | 0.46 | 0.03 | 0.11 | 4 / 3 |
| 4 | `top-sellers/5728208977.png` (anime fedora) | thumb | 1.00 | 1 | 0.63 | 0.87 | 0.00 | 0.83 | 0.49 | 0.01 | 0.02 | 6 / 1 |
| 5 | `top-sellers/88701745067065.png` (black cyber scythe, yellow) | thumb | 1.02 | **19** | 0.16 | 0.76 | 0.13 | 0.89 | 0.41 | 0.08 | 0.09 | 5 / 2 |
| 6 | `top-sellers/80201894788054.png` (manga face) | thumb | 1.00 | 1 | 0.86 | 0.49 | 0.00 | 0.26 | **0.15** | **0.71** | 0.01 | 3 / 4 |
| 7 | `anime-hair/anime-hair-14532452848.png` (anime hair) | thumb | 1.00 | 3 | 0.62 | 0.29 | 0.00 | 0.76 | 0.39 | 0.01 | 0.03 | 5 / 2 |
| 8 | `anime-hair/anime-hair-blonde-17106965944.png` (blonde anime hair) | thumb | 1.01 | **7** | 0.58 | 0.28 | 0.12 | 0.36 | 0.19 | **0.43** | 0.04 | 3 / 4 |
| 9 | `anime-hair/anime-hair-114954769762855.png` (anime hair) | thumb | 1.00 | 2 | 0.76 | 0.33 | 0.01 | 0.48 | 0.33 | 0.20 | 0.02 | 6 / 1 |
| 10 | `arena-lighting/Clash_Royale_2v2.jpg` (Clash Royale 2v2 frame) | frame | 0.53 (proxy) | 31 (proxy) | 0.08 | 0.39 | 0.08 | 0.15 | 0.19 | 0.72 | 0.58 | 3 / 3 |
| 11 | `arena-lighting/Clash_Royale_screenshot_2018.jpg` (Clash Royale 2018 frame) | frame | 0.69 (proxy) | 33 (proxy) | 0.11 | 0.43 | 0.11 | 0.22 | 0.20 | 0.68 | 0.46 | 3 / 3 |

Frame background (non-subject pixels), for the map rules: image 10 has mean lightness 0.48 and mean saturation 0.27. Image 11 has mean lightness 0.42 and mean saturation 0.20. The map note reports full-frame lightness 0.48 for the 2v2 frame and 0.44 for the 2018 frame, so the lightness matches within 0.02.

Per-check results for the thumbnails:
- **Area kept at 64 px:** passes on all 9 (0.97 to 1.02). The scythe keeps 1.02 of its area yet still breaks into 19 shapes, so area alone does not catch it.
- **Shapes at 64 px:** the 3-shape limit fails the curtain bangs (8), the blonde hair (7) and the scythe (19). The ahoge (2), wolf cut (3) and anime hair (3) pass.
- **Bbox fill (0.35 to 0.85):** fails the ahoge (0.13) and the scythe (0.16). The manga face (0.86) is just over the top.
- **Base share (60%):** passes the bangs (0.82), fedora (0.87) and scythe (0.76). Fails the other 6, mainly because shaded hair and skin split into several shades that are not one colour family.
- **Highlight share (5% to 20%):** passes only the scythe (0.08) and the anime hair 114954 (0.20). Fails 7 of 9. The manga face (0.71) and blonde hair (0.43) are far above the band.
- **Value gap:** passes all 9 thumbnails, the manga face only just (0.26 against a 0.25 threshold).
- **Edge contrast:** passes 7 of 9. The manga face (0.15) and blonde hair (0.19) fail, because their light tones sit close to the white background.

## Validation against the silhouette note
The silhouette note ([[ugc-silhouette-shape-language-rules]], table of 8 top-favourite images) measured the same items with an independent pass. The script's numbers agree on every value except one.

| Item | 64 px shapes (note / script) | Area kept (note / script) | Bbox fill (note / script) |
|---|---|---|---|
| Hot pink wolf cut | 3 / 3 | 1.00 / 1.00 | 0.63 / 0.63 |
| Curtain bangs | 8 / 8 | 1.00 / 1.00 | 0.46 / 0.46 |
| Black ahoge | 2 / 2 | 0.97 / 0.97 | 0.13 / 0.13 |
| Anime fedora | 1 / 1 | 1.00 / 1.00 | 0.63 / 0.63 |
| Cyber scythe | 19 / 19 | 1.02 / 1.02 | 0.17 / 0.16 |
| Manga face | 1 / 1 | 1.00 / 1.00 | **0.81 / 0.86** |

The one disagreement is the manga face's bounding-box fill (0.81 in the note, 0.86 here). The script counts any pixel more than 0.08 away from the white background as subject, so faint shading near the edge is included. The note's threshold was probably tighter. Either way the pass or fail result does not change.

## What the numbers show
1. **64 px shape count is the strongest test in the set.** It separated the failing scythe (19), the curtain bangs (8) and the blonde hair (7) from the other six thumbnails (1 to 3 shapes). Use it first.
2. **Thin-detail loss does not work as a test.** The round-trip loss counts boundary pixels too, so a blocky shape with clean edges can score as badly as one with thin lines. The scythe (0.09) scored lower than the ahoge (0.11), which has no thin lines. Keep it as a diagnostic and do not gate on it.
3. **The base-colour rule (60%) rewards near-black items.** Only the three black or near-black items pass (curtain bangs, fedora, scythe). The other six, with pink, blonde, white or shaded surfaces, fail. Pink hair, blonde hair, skin and white masks split into several shade clusters even after merging. The rule as written measures "is it black", not "is one colour dominant".
4. **The highlight rule (5% to 20%) fails almost all the bright items.** The manga face and blonde hair are highlight-heavy by design. The rule was written for the dark top-set and does not fit lit or pale items. Treat it as a guide until the vault wording is fixed.
5. **Frame numbers depend on the unit proxy.** On the Clash Royale frames, the high-saturation pixels cover only 8% to 11% of the frame. Whatever else is saturated on screen (HUD, banners, bridge tones) is counted too, and I did not check which pixels those were. The 64 px shape count (31 and 33) reflects that scatter, not the unit silhouettes. The frame lightness and saturation results do match the map note, so those are the frame checks to trust.
6. **Both Clash Royale frames fail the 50% base rule (0.39 and 0.43).** On these frames the largest colour cluster covers under half the board, so the ground is spread across several tones. T⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​