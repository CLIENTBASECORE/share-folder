---
status: research
type: research
tags: [research, ugc, silhouette, shape-language, stylised, thumbnails, roblox, blender, rules]
created: 2026-10-30
updated: 2026-12-07
team: UGC
sources: 14
---

# UGC silhouette and shape language: numeric rules for stylised accessories

Follow-up to [[ugc-top-sellers-evidence]] and [[ugc-top-creators-style-analysis]]. Those notes named the popular items. This note asks what shape those items use, measured from the actual pixels of 14 Roblox catalog thumbnails, and turns that into rules an AI can check in Blender.

## Key rules (TL;DR)
- **Silhouette is the test.** Shrink an accessory to 64 px, fill it black, and it should still read as one clear shape. In the 14 images measured, 13 kept at least 95% of their area and had 1 to 8 separate shapes. The one that failed, the Black Cyber Scythe, broke into **19 pieces** because its yellow edge lines are too thin to survive.
- **Big, few, flat shapes win.** The top items have 1 to 3 main shapes, each with one base colour and at most one highlight band.
- **Black sells as a base colour.** 6 of the 8 top-favourite images are at least 80% dark pixels (the exceptions are the manga face and the hot pink wolf cut). The highest-favourite items are mostly black and near-black.
- **Hair is the largest item in the set.** Official Normal hair boxes are 1.87 x 3.12 x 2.18 studs. The four measured hair items fill 0.71 to 0.98 of the thumbnail width and 0.58 to 0.97 of its height.
- **Thin lines need a count limit.** The ahoge, glasses and scythe all have very low fill ratios (0.13 to 0.24 of their bounding box). Each relies on one or two lines, so they must be few and thick.
- **Official limits beat any tutorial figure.** Hat box 1.87 x 2.5 x 1.87 studs, Normal hair 1.87 x 3.12 x 2.18 studs, 4,000 triangles, 2048 x 2048 texture (see Roblox-specific limits below).
- **The ten rules are in the section "Ten checkable numeric rules".** They are measured or derived from these images, not copied from Roblox. Each is marked as measured, official, or inferred.

## Method
- **Images:** 8 thumbnails already saved in `90 Library/raw/assets/ugc-references/top-sellers/`, plus 6 new images saved to `90 Library/raw/assets/ugc-references/silhouette-study/`. All 14 are 420 x 420 PNG renders from the Roblox thumbnail service on a white background, each under 90 KB. Every new file was checked by its PNG signature and opened before captioning.
- **Measures (Python, Pillow 13.0.0):** (1) bounding-box size as a fraction of the 420 px frame; (2) fill ratio = foreground pixels / bounding-box area; (3) foreground area = share of the frame; (4) bright share (luminance >= 170) and dark share (luminance <= 60) of the foreground; (5) a **64 px test**: downscale to 64 x 64 with bilinear filtering, threshold at 50%, count the separate shapes (4-connected components), and compare the surviving area to the full-size area.
- **Caveat:** every render is from one fixed three-quarter camera angle. Bounding-box fractions depend on that angle, so treat them as a guide, not a fixed value.

## Measured data

### 8 top-favourite images (from [[ugc-top-sellers-evidence]])

| Item (ID) | Type (from API) | Bbox W x H (frame fraction) | Bbox fill | Frame area | Bright | Dark | 64 px shapes | Area kept at 64 px |
|---|---|---|---|---|---|---|---|---|
| Hot Pink Wolf Cut (121248508452133) | hair | 0.98 x 0.82 | 0.63 | 0.50 | 0.01 | 0.13 | 3 | 1.00 |
| Anime Fedora (5728208977) | hat | 0.68 x 0.41 | 0.63 | 0.17 | 0.01 | 0.86 | 1 | 1.00 |
| Black Anime Ahoge (6346162134) | hair | 0.71 x 0.74 | 0.13 | 0.07 | 0.03 | 0.83 | 2 | 0.97 |
| Rounded Cute Anime Glasses (6934244289) | face | 0.97 x 0.52 | 0.24 | 0.12 | 0.03 | 0.93 | 2 | 1.00 |
| Anime Hair Bangs, Black (7565101463) | hair | 0.73 x 0.58 | 0.58 | 0.24 | 0.01 | 0.96 | 1 | 0.98 |
| Cute soft brown anime manga face (80201894788054) | face decal | 0.68 x 0.84 | 0.81 | 0.46 | 0.72 | 0.01 | 1 | 1.00 |
| Black Cyber Scythe (Yellow) (88701745067065) | weapon | 0.93 x 0.99 | 0.17 | 0.15 | 0.08 | 0.81 | **19** | 1.02 |
| Loose Anime Messy Curtain Bangs, Black (8923597159) | hair | 0.92 x 0.97 | 0.46 | 0.41 | 0.02 | 0.94 | 8 | 1.00 |

### 6 new images (`silhouette-study`, each opened and captioned)

| File | Item (ID, from API) | What it is | Bbox W x H | Bbox fill | Frame area | Bright | Dark | 64 px shapes | Area kept |
|---|---|---|---|---|---|---|---|---|---|
| `114491571252088.png` | Cute Anime Heart Eyes (114491571252088), listed type Hat | White head-shaped mask with heart-highlight eyes, blush and a small mouth | 0.91 x 0.94 | 0.80 | 0.68 | 0.62 | 0.09 | 1 | 1.00 |
| `14109830077.png` | Anime Pirate Straw Hat on Back (14109830077), type Shoulder | Straw hat with a red band and a thin cord loop, seen from the side | 0.78 x 0.85 | 0.52 | 0.35 | 0.18 | 0.03 | 7 | 1.00 |
| `14675217523.png` | Anime !! Exclamation Marks (14675217523), type Face | Three grey rounded bars and one dot, each with a black outline | 0.70 x 0.95 | 0.37 | 0.25 | 0.01 | 0.33 | 4 | 1.00 |
| `4378194581.png` | Anime Treat (4378194581), type Face | A dark chocolate-dipped stick, one tapered end | 0.73 x 0.61 | 0.20 | 0.09 | 0.19 | 0.47 | 1 | 1.00 |
| `6655796738.png` | Anime Darkness Katana (6655796738), type Waist | Black katana with a white wrap pattern, tapered blade | 0.86 x 0.43 | 0.19 | 0.07 | 0.07 | 0.85 | 1 | 0.99 |
| `7805864386.png` | XI Bone Hair Clip (7805864386), type Face | Two crossed white bones and one straight bone | 0.86 x 0.64 | 0.35 | 0.19 | 0.81 | 0.00 | 2 | 0.96 |

Caption notes:
- The **Exclamation Marks** image is **grey with black outlines**. [[ugc-top-sellers-evidence]] called the item white. This image contradicts that, so trust the image.
- The **Heart Eyes** item is listed as a Hat in the catalog API, but its render is a face mask. The type label does not match the look.

## Findings

### 1. Size and proportion
- **Avatar height (official, Creator Hub body-scale page):** Normal body about **5.75 to 6.5 studs** tall, Slender about 5.25 to 6.25, Classic about 4.75.
- **Accessory boxes (official):** hat **1.87 wide x 2.5 high x 1.87 deep**. Normal hair **1.87 x 3.12 x 2.18**, with the height split as 1.25 up and 1.875 down from the attachment. Back accessories are up to 9.86 x 8.59 studs (large, but a different slot).
- **Derived ratios (my arithmetic, using a 6-stud Normal avatar):** a hat can be about **42%** of the avatar's height. Hair can be about **52%** of the height, and only the part above the attachment point is 1.25 studs. Hats and hair use the full height budget at their largest.
- **Head (official):** the Creator Hub body bounding-box limits list the Head maximum as 4.0 x 2.0 x 4.0 studs. This is a limit for the body asset, not the typical head size. I could not find the typical R15 head size in studs, so any head-relative ratio here is unverified.
- **Measured oversizing:** the four measured hair items fill 0.71 to 0.98 of the thumbnail width. Oversized silhouette comes from one large clump or a wide brim, not from many thin pieces.

### 2. Exaggeration ratios (inferred from measurements)
- **Oversized hair and bangs:** the wolf cut and curtain bangs fill the frame edge to edge. Their official box caps them at 1.87 studs wide, so the exaggeration is in the **shape** (big clumps, clear tips), not the bounding box. Use the full 1.87-stud width. Do not go past it.
- **Wings, bows and horns:** no wings or bows are in this set, so I have no direct measurement. The Roblox limit applies (a Back accessory has a 9.86 stud box), but any ratio for these is unverified.
- **Thin props:** the katana and the Anime Treat are long and thin (the katana bbox is 0.86 x 0.43), so their shape comes from length, not width. Keep them long, and keep their width at least as large as a stud fraction (see rule 2).

### 3. Negative space
- Measured bbox fill (foreground / bounding box) runs from **0.13 (ahoge) to 0.81 (manga face)**. The sparse items (ahoge 0.13, glasses 0.24, scythe 0.17, katana 0.19) have their own readable shapes with empty space around them. The solid items (manga face 0.81, Heart Eyes mask 0.80, curtain bangs 0.46, black bangs 0.58, wolf cut 0.63) read as a single block.
- Gaps between clumps should stay open at 64 px. The curtain bangs split into 8 shapes at 64 px, and every one of them is a readable hair card, so the gaps are doing their job.
- **Rule of thumb (inferred):** more than about 60% fill means "one solid block". Under about 25% means "a few lines" and needs a count limit (rule 4).

### 4. Tapered vs rounded tips
- **Pointed, tapered tips** are used on the hair clumps (wolf cut, bangs, curtain fringe) and on the blade (katana, scythe) and the stick (Anime Treat). They read as motion or sharpness.
- **Rounded ends** are used on the bars and dots (exclamation marks), the bones and the straw hat brim. They read as soft, friendly, or simple.
- **Rule (inferred):** pick one family per item. Mixing pointed hair tips with round bones makes the item look unplanned at 64 px.

### 5. Symmetry vs asymmetry
- The hair items are **mostly symmetric** (centre-parted bangs, a balanced clump). The glasses use an offset arm and the katana is a single diagonal. The straw hat is symmetric in outline but has an off-centre cord.
- **Rule (inferred):** a hero item can be asymmetric, but the outline should still balance around the centre of the bounding box. The top hair items all do this.

### 6. Colour-block count
- Counted from the images by eye, then checked against the dark and bright shares:
  - Black hair (bangs, curtain, wolf cut): 1 base colour plus 0 to 1 highlight band.
  - Straw hat: 3 blocks (straw brim, red band, cord).
  - Cyber scythe: 3 blocks (black, yellow edge, glow).
  - Manga face: about 4 to 5 (white skin, brown eyes, highlights, blush, mouth).
  - Heart Eyes mask: about 4 (white head, black eyes, heart highlights, blush).
- **Rule:** keep each accessory at **3 or fewer** solid colour blocks, not counting highlights. The scythe, which has 3, still broke into 19 shapes, so the limit is really about the thickness of each block.

### 7. Testing silhouettes
- **Black-fill test (64 px):** downscale the render to 64 x 64, threshold at 50% to black, and count the separate shapes. Pass if it keeps at least 95% of the area and has no more shapes than the rule allows.
- **Catalog check (150 px):** the store thumbnail is about 150 px. Check the render at that size as well. A 64 px pass is stricter.
- **Thumbnail reading:** the scythe fails at 64 px because its yellow edge lines, a few pixels wide in the 420 px render, vanish when downscaled. Do the same check on any item with thin edge lines.

## Ten checkable numeric rules

Each rule states its source: **official** (Roblox page), **measured** (from the 14 images), or **inferred** (my reasoning, unverified until tested in Studio). Check each in Blender before export.

1. **Bounding box fits the slot (official).** Hat: W <= 1.87, H <= 2.5, D <= 1.87 studs. Normal hair: W <= 1.87, H <= 3.12, D <= 2.18 studs, with the attachment set so the height is 1.25 up and 1.875 down. Check with `ob.dimensions` after applying transforms, and check position too.
2. **Minimum feature thickness (inferred).** Every solid part is at least **0.15 studs** thick in its narrowest direction. On a 150 px thumbnail, an item about 2 studs wide spans roughly 100 px, so 0.15 studs is about 7 px. Anything thinner vanishes at 64 px.
3. **Detached piece count (measured).** At most **3 separate shapes** at 64 px for hair, hats and face pieces. The top set has 1 to 3 for hair and hats. The curtain bangs (8) and the cyber scythe (19) are the outliers, and the rule would flag them.
4. **Thin-line count (measured and inferred).** Items with bbox fill under 0.25 may have at most **2 edge lines** narrower than 0.15 studs. The ahoge, glasses, scythe and katana all fit this pattern with few lines.
5. **Bbox fill band (measured).** For any accessory, foreground area / bounding-box area shoul⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​