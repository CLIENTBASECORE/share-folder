---
status: research
type: research
tags: [research, ugc, blender-modeling, hair, anime, parametric, catalogue, wave3]
created: 2026-10-30
updated: 2026-12-07
team: UGC
sources: 9
---

# Popular stylised and anime hairstyles as parametric specs

Scope: 14 common stylised and anime hairstyles, each turned into a spec the hair builders can run: silhouette, lock and stray counts, length ratios, fringe, tip shape, volume at crown, sides and back, parameter values for `ribbon_locks.py`-style scripts, a triangle budget, and the Roblox hair box that limits it. Builders are the two scripts in [[ugc-ribbon-hair-blender-recipe]] (ribbon locks, "RL") and [[ugc-flat-sheet-hair-recipe]] (flat sheet, "FS"). Box and triangle numbers come from [[ugc-anime-hair-blender]].

**Honesty box.**
- **Verified:** item names, IDs and prices from the public Roblox catalog search (run 2026-10-30). Six thumbnails downloaded and opened. The Normal-body hair box and the 4,000-triangle cap, as recorded in [[ugc-anime-hair-blender]]. The script defaults as written in the two recipes (syntax-checked only).
- **Proposed, not verified:** every parameter value, length ratio, volume level and "fit" call below. Values sit inside the script's own ranges. Triangle counts are arithmetic from the grid formulas (RL lock = 4 × segments; FS sheet = 2 × cols × rows before Solidify), not counts from a Blender scene. Nothing here has been run in Blender or tested in Studio.
- **Not possible with the current scripts:** ponytails, braids, buns, afro puffs, all-round spikes, and per-group settings. These need the extensions listed in the "Script extensions" section. Until those are written, the specs for these styles are targets, not runnable values.

## Key rules (TL;DR)
- **Pick the builder first.** Long tapered locks use RL. Hems and sheets (bob, hime cut, long straight) use FS. Puffs and buns use a clump mode that does not exist yet.
- **Units.** 1 unit = 1 stud. `R` = `head_radius` (script default 0.6, a guess; measure Head in Studio). Length ratios below are given in R (1 R = 0.6 studs at the default).
- **Count triangles by formula.** RL lock = 4 × segments (48 at 12 segments). FS sheet = 2 × cols × rows before Solidify, about 2 to 2.4 times that after Solidify (estimate carried from the flat-sheet recipe). Target 700 to 1,200 for one style, well under the 4,000 cap.
- **Check width with one formula.** Outermost tip x ≈ R × sin(spread / 2) + curl × L_max. Keep it at or under 0.935 studs (half the 1.87 box width). The script feeds the global `curl` into strays ×2.5 and shortens strays to 0.6 × length, so check strays separately.
- **Check height and depth against the box.** Normal body: up 1.25, down 1.875 (from the HairAttachment), front 0.9375, back 1.25. Ponytails, braids and long straight hair hit the bottom first.
- **Silhouette first.** Three to five big locks for mass, then one to five thin strays for the outline. The tip is the anime cue, so keep tip_power high (1.4 to 2.4) for spiky and flicked styles and low (1.0 to 1.2) for blunt styles.
- **Volume words.** Low, Medium and High are relative to the head's own width (crown, sides, back). They are not studs.
- **Real items are loose guides.** Names repeat across many creators. One thumbnail was a mismatch (the "Bob hair" item is a curly shag). Look at the thumbnail before copying a style.

## Units, boxes and formulas

| Quantity | Value | Source or basis |
|---|---|---|
| Hair box, Normal body (W × H × D) | 1.87 × 3.12 × 2.18 studs | [[ugc-anime-hair-blender]] (rigid spec) |
| Box offsets from HairAttachment | up 1.25, down 1.875, front 0.9375, back 1.25 | same |
| Box, Slender body | 1.78 × 3.12 × 2.08 | same (not used below) |
| Triangle cap, rigid accessory | 4,000 | same |
| `R` (`head_radius`) | 0.6 studs (script default, unverified) | ribbon recipe, flat-sheet recipe |
| RL lock triangles | 4 × segments (48 at 12) | ribbon recipe, 3-column grid |
| FS sheet triangles (pre-Solidify) | 2 × cols × rows | flat-sheet recipe |
| Clump triangles (clump mode, proposed) | 4 × segments per clump | same grid as an RL lock |
| Stray length | 0.6 × main length | ribbon recipe `lock_params` |
| Stray curl | 2.5 × global `curl` | ribbon recipe `lock_params` |
| Side extent of tip | R × sin(spread/2) + curl × L | derived from `lock_geometry` (approximate) |

## Reference images (finished look)

Six Roblox item thumbnails downloaded on 2026-10-30 to `90 Library/raw/assets/ugc-references/hairstyle-catalogue/` (420 × 420 PNG, 14 to 96 KB, PNG signature verified). Three existing thumbnails from `anime-hair/` are included for comparison.

![[roblox-wolf-cut.png]]
*Wolf Cut, asset 135823000567761 (item name "Wolf Cut "). Notice: a shaggy, layered mass with a high, full crown, a central cowlick curl, and side locks that flare out to about ear level. The tips are thin and flicked outward. This is the best example of the many-strays, wide-spread build.*

![[roblox-hime-cut-brown.png]]
*Hime Cut (Brown), asset 16124369100. Notice: a centre part, a blunt straight fringe across the brows, and long straight sides that stop at about shoulder length. Each side has a thin braid. The ends are blunt with small split slivers, not spikes.*

![[roblox-pink-shoulder-twintails.png]]
*Pink Shoulder Twin Tails w/ Side Bangs, asset 9064443001. Notice: a rounded crown with side-swept bangs, and two low tails that hang from the sides and flick outward at the tips. The tails are the main silhouette, not the crown.*

![[roblox-side-part-afro-puff.png]]
*Side Part Afro Puff In Brown, asset 16010378027. Notice: a tall, round mass of small curled clumps, with a side-swept hairline and two curly pigtails at the bottom. The clumps have blunt ends. The round silhouette comes from clump placement, not from sharp tips.*

![[roblox-white-ahoge-cowlick.png]]
*White Ahoge Cowlick Hair Strand, asset 103998639782700. Notice: one thin, tapered arc with a pointed end and no hair mass. The thumbnail URL shows a Hat asset path, not HairAccessory. Check the category before listing a strand alone.*

![[roblox-bob-hair.png]]
*"Bob hair", asset 12794888069. Notice: despite the name, this is a tousled, curled shag with pointed tips and a few stray flicks, not a sleek blunt bob. It is a useful picture of the spiky-tip shag, but not of a bob. Use the other bob items for the bob spec.*

![[anime-hair-14532452848.png]]
*Asset 14532452848 (existing). Notice: a short, wild top with curled spike clumps and a flat dark underside at the crown. Used for the spiky and wolf-cut silhouettes.*

![[anime-hair-114954769762855.png]]
*Asset 114954769762855 (existing). Notice: a long, sleek, layered cut with a strong centre part and pointed ends. Used for the long straight spec.*

![[anime-hair-blonde-17106965944.png]]
*Anime Girl Hairstyle (Blonde), asset 17106965944 (existing). Notice: long layered hair with a centre part, pointed ends, and streaked gradients. Used for the curtain bangs and long layered specs.*

## Catalogue summary

Builder key: RL = ribbon_locks, FS = flat sheet, CL = clump mode (not written yet). Tris are estimates from the formulas above. Box risk is the axis most likely to fail validation.

| # | Style | Builder | Main locks | Strays | Spread (rad) | Length (studs) | Curl | Cup | Tip power | Segs | Tris (est) | Box risk |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Wolf cut | RL | 9 | 5 | 2.2 | 1.2 to 1.8 | 0.2 (strays need separate curl) | 0.06 | 1.4 | 12 | 672 | Medium (side width) |
| 2 | Bob (short, neat) | FS | sheet | fringe sheet | n/a | hem 1.0 to 1.2 below top | n/a | n/a | hem depth 0.25 | cols 24 × 6 | 384 pre, about 800 to 900 post | Low |
| 3 | Hime cut | FS | sheet | fringe sheet | n/a | hem 1.3 to 1.6 below top | n/a | n/a | hem depth 0.06 | cols 32 × 6 | 528 pre, about 1,050 to 1,250 post | Low |
| 4 | Twin tails | RL, two root groups | 6 crown + 4 per tail | 2 per tail | 2.0 crown, 0.5 tails | crown 0.9 to 1.2, tails 1.2 to 1.5 | 0.15 crown, 0.25 tails | 0.05 / 0.06 | 1.6 / 1.8 | 12 | 864 | Medium (tail width) |
| 5 | High ponytail | RL, gather group | 6 crown + 5 tail | 2 | 1.6 crown, 0.6 tail | crown 0.7 to 0.9, tail 1.6 to 2.0 | 0.05 / 0.3 | 0.03 / 0.08 | 1.2 / 2.0 | 12 | 624 | Medium (top) |
| 6 | Low ponytail | RL, gather group | 6 crown + 4 tail | 2 | 1.6 crown, 0.7 tail | crown 0.7 to 0.9, tail 0.9 to 1.2 | 0.05 / 0.25 | 0.03 / 0.07 | 1.2 / 1.5 | 12 | 576 | High (bottom) |
| 7 | Spiky short | RL, all-round | 14 | 4 | 2.6 | 0.5 to 0.8 | 0.05 | 0.04 | 2.4 | 6 | 432 | Low |
| 8 | Messy curtain bangs | RL | 9 (4 curtain + 5 back) | 3 | 1.8 | 0.8 to 1.6 | 0.25 | 0.05 | 1.6 | 12 | 576 | Low |
| 9 | Side braid | RL + braid strands | 5 crown | 1 | 1.6 | crown 0.9 to 1.2, braid 1.4 to 1.6 | 0.15 | 0.05 | 1.5 / braid 0.6 | 12 / 16 | 480 | Medium (braid end) |
| 10 | Ahoge (cowlick add-on) | RL | 1 | 0 | 0 | 0.7 to 0.9 | 1.1 | 0.03 | 2.2 | 12 | 48 | Low |
| 11 | Long straight | RL (or FS) | 9 | 2 | 2.0 | 1.4 to 1.7 | 0.08 | 0.03 | 1.2 | 12 | 528 (RL) | High (hem) |
| 12 | Afro puff | CL | 22 clumps | n/a | shell radius 0.5 to 0.6 | clump 0.25 to 0.35 | 0.7 | 0.08 | 1.0 | 6 | 528 | Medium (width) |
| 13 | Bun (top or nape) | CL bun + RL crown | 12 bun clumps + 6 crown | 2 tendrils | 2.4 crown | bun radius 0.35 to 0.45; crown 0.6 to 0.9 | 0.3 bun, 0.05 crown | 0.05 / 0.03 | 1.0 / 1.8 | 6 / 12 | 672 | Low |
| 14 | Mullet | RL, two groups | 6 top + 6 back | 4 | 2.2 top, 0.9 back | top 0.5 to 0.8, back 1.4 to 1.7 | 0.1 / 0.2 | 0.04 / 0.05 | 2.0 / 1.6 | 8 / 12 | 672 | High (back hem) |

## Per-style specs

Each entry gives the silhouette, the locks, the length ratio, the fringe, the tip, the volume at crown, sides and back, the parameter block, the triangle budget, the box check, and real items to look at.

### 1. Wolf cut
- **Silhouette.** A shaggy layered mass. The crown is high and full. The sides flare out at about ear level. The back layers end around shoulder-blade length. The outline is wide, not a rounded helmet.
- **Locks.** 9 main ribbons (crown and sides) and 5 thin strays that flick outward. A separate cowlick (the ahoge item, spec 10) can sit on top.
- **Length ratio.** Main locks 1.2 to 1.8 studs (2.0 to 3.0 R). Strays about 0.6 times main length (0.7 to 1.1 studs).
- **Fringe.** Choppy and split. Short locks fall across the forehead with tips near brow height.
- **Tip.** Sharp and feathered, flicked outward.
- **Volume.** Crown High. Sides High (widest near ear level). Back Medium.
- **Parameters (RL).** `n_locks=9`, `n_stray=5`, `spread=2.2`, `length=(1.2, 1.8)`, `base_width=(0.14, 0.22)`, `curl=0.2`, `cup=0.06`, `tip_power=1.4`, `segments=12`, `min_tip_width=0.02`.
- **Width check.** Main tips: 0.6 × sin(1.1) + 0.2 × 1.8 ≈ 0.89 studs (inside 0.935). Strays with the global curl 0.2 get curl 0.5, which overshoots the side limit. Give strays their own curl (extension E5) or narrow their fan.
- **Triangles.** 9 × 48 + 5 × 48 = 672. At 16 segments: 896.
- **Box.** Sides are at the box width limit. Lowest tip is about 1.2 below the attachment (inside 1.875).
- **Items.** "Wolf Cut " 135823000567761 (downloaded thumbnail); "Wolf Cut" 16778920198; "Wolf Cut" 15381744102.

### 2. Bob (short, neat)
- **Silhouette.** A rounded top. The hem stops at jaw or chin level with a slight flare at the nape.
- **Locks.** No RL fan. Use the FS builder: one main sheet, one fringe sheet, optional side sheets (two more small sheets, not specified).
- **Length ratio.** Hem about 1.0 to 1.2 studs below the scalp top (1.7 to 2.0 R).
- **Fringe.** Blunt or side-swept. Fringe sheet height 0.45, hem depth 0.2.
- **Tip.** Short zig-zag hem with small tips. Keep a few pointed tips; a fully blunt hem looks like a helmet.
- **Volume.** Crown Medium. Sides Low to Medium (tight at ear, flaring at hem). Back Medium (nape is full).
- **Parameters (FS).** Main: `width=2.4`, `height=0.85`, `cols=24`, `rows=6`, `tip_period=4`, `hem_depth=0.25`, `jitter=0.15`, `shrink=0.04`. Fringe: `width=1.8`, `height=0.45`, `col⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​