---
status: research
type: research
tags: [research, art, style-bible]
created: 2026-10-29
updated: 2026-12-07
team: Art direction: cards, icons, portraits
sources: 30
---

# Factions, team colours and a one-page style bible for your game

Scope: how to define the factions or themes (human knights, goblins, undead, beasts, mages), their shape language, palettes, material zones and silhouette rules; a two-team colour system that reads on a phone and works for colour-blind players; how a style bible is documented; what Overwatch, Brawl Stars, Hearthstone and Clash Royale do publicly; and how to keep many unit models consistent when they are made one at a time with an AI assistant. It ends with a one-page template.

Not repeated here: the armour and gear kit (see [[model-modular-armor-equipment]]), portrait and icon production (see [[art-unit-portraits-and-icons]]), and the overall style-consistency rules (see [[art-style-consistency]]). Unit rules come from r ingame units. Portrait framing comes from [[icon-and-portrait-design]].

**Search status (read first):** 10 web searches were run, all returning search snippets. No page was fetched in full. Most sources are secondary: vendor blogs, marketing pages, Substance and forum write-ups, and a few GDC session summaries. Three of the four named games (Overwatch, Brawl Stars, Clash Royale) have only indirect public material on faction or team colour. Hearthstone gave almost nothing on factions. The search for Supercell's own troop shape-language talks found nothing usable.

**Labels:** **[Source]** = read in a search snippet (reliability noted). **[Official]** = a Roblox or game-company statement seen in a snippet. **[Estimate]** = my reasoning, to test in Blender or Studio. **[Gap]** = not found. **[Conflict]** = sources or vault notes disagree.

## Key rules (TL;DR)
- Write **one style bible page** (one page, about 9 sections) before modelling any more units. Every later unit is checked against it. [Source: art-bible templates, low-medium; Estimate for the length]
- Give each faction a **one-line identity rule** that can settle any visual argument, plus 2 or 3 supporting principles. Example: "Gear tells the faction; the body is always the same yellow noob." [Source: art-bible template pattern, low-medium; Estimate for the wording]
- Because **every human body is yellow noob skin** (r ingame units), faction identity must come from **gear, tabards, shapes and materials**, not from skin tone or body shape. [Estimate from the vault rule]
- Read every faction from **silhouette first**, then colour, then material. Overwatch's designers and a Blizzard concept artist both stress that silhouette is how players recognise a character, and that skins should not change it. [Source: Cook and Becker on Overwatch, medium; DevTrackers Blizzard concept artist post, medium]
- Use **blue vs orange** for the two teams, not red vs green. Add a **second signal** (a shape, a ring or banner, a label), and never let hue carry the team alone. [Source: Bugnet, medium; Game Accessibility Guidelines, medium-high]
- Check each team colour **against the arena and the river**. A blue team next to a blue river is a real risk in your game. [Source: caniplaythat.com, medium; Estimate for the river case]
- Keep the palette **small**: about 5 to 7 primary colours for the whole game, plus the 2 team colours and one neutral metal. Export it as swatches and lock it in one file. [Source: Jeff Bullas forum, low; Estimate for numbers]
- Make a **master reference sheet** (one front view, one 3/4 view, one black silhouette, one portrait) for every faction and check each new unit side by side with it. [Source: CapCut continuity guide, low-medium]
- Keep the **render rig fixed** (lights, HDRI, camera, world colour) and move only the object or the orbit. [Source: Blender turntable add-on docs, low-medium; inference]
- Write **style prohibitions** too: no outlines in one style, no real-world brand marks, no elixir-purple on undead or mages. Prohibitions catch errors faster than positive rules. [Source: art-bible template, low-medium; Estimate for the list]
- Run a **black-silhouette test at 64 to 128 px** on every faction before texturing. [Estimate; see [[model-modular-armor-equipment]] section 8]

## Details

### 1. What a style bible is and how it is written
A style bible (also called an art bible) is a short, living document that says what the game looks like and what it must never look like. Several public templates share the same spine, although none is an industry standard:
- A **visual identity statement** and one **resolving rule** for ambiguous decisions. [Source: art-bible skill, Donchitos Claude-Code-Game-Studios, low-medium]
- **Colour palette**: primary colours, accents, and rules for when to use them. [Source: same]
- **Lighting and atmosphere**: one lighting setup, one sky or fog rule. [Source: same]
- **Character art direction**: silhouette philosophy, "readable at thumbnail size", hero shapes against supporting shapes. [Source: same; tessl registry copy]
- **Environment and level art**, **UI visual language** and **VFX style**. For your game, the UI and VFX sections matter because cards and effects must read on phones. [Source: same]
- **Asset standards**: texel size, triangle budgets, naming, export settings. [Source: same; Estimate for your game values]
- **Style prohibitions**: what must never appear. [Source: same]
- The template also says the bible is a **living document**: artists update it when they find something on the job. [Source: art-bible guidance pages, low-medium]

For a card battler, add a **factions** section and a **team colour** section. Both sit outside the usual templates.

### 2. Defining factions or themes
The five themes in the request (human knights, goblins, undead, beasts, mages) fit the vault's unit types. [Official: r ingame units] Each one needs four things: a shape language, a palette, material zones and a silhouette rule.

**What sources say about faction shape language:**
- Faction work starts with **abstract silhouettes and thumbnails**, then moves to territory and buildings. [Source: Rookies faction project, low-medium]
- A space-opera style guide says each faction should be identifiable by **silhouette, colour and material alone**. This is a useful test even outside sci-fi. [Source: thepromptindex space-opera guide, low]
- A fairy-tale style guide uses **circles and soft curves for heroes** and **triangles and sharp angles for villains**. This is genre-specific and weakly sourced, but it is a common convention. [Source: thepromptindex fairy-tale guide, low]
- Overwatch's art team built its identity on a few rules (readable silhouettes, a hopeful and bright palette, shapes that carry feeling): squares read as sturdy and circles as harmless. [Source: Cook and Becker, "Designing Overwatch", medium; GDC 2017 talk by Bill Petras and Arnold Tsang, title and summary only]
- Brawl Stars states that each brawler must show **role, silhouette, personality and function almost at once**. [Source: GDC session summary via gametutorials and gamedev.net, low-medium; PocketGamer.biz "5 creative pillars", medium]

**Proposed faction table for your game** [Estimate; test each with a black-silhouette render]

| Theme | Shape language | Silhouette cue (test from above) | Palette (accent) | Material zones | Avoid |
|---|---|---|---|---|---|
| Human knights | Square, flat-top, sturdy | Wide square pauldrons and a tall kite shield | Steel grey with team-colour tabard | Metal (neutral), leather, cloth tabard (team colour) | Round, floaty shapes |
| Goblins | Small, hunched, angular, spiky | Pointed helmet or ears, long spear | Warm brown, rust, dull green | Wood, leather, rough bone trim | Heavy plate, clean metal |
| Undead (skeletons, zombies) | Thin limbs, round skulls, tattered edges | Skull head, ragged cloth hem | Bone off-white, grey, one sickly accent (teal-green) | Bone, rotten cloth, dark stains (baked) | Clean, shiny metal, bright team-colour trim |
| Beasts (custom Blender animals) | Organic, low, wide, rounded | Low wide body, strong head or horns | Earth browns, tan, muted green | Fur (baked), hide, bone | Metal armour, hard angles |
| Mages | Tall triangle robe, round orb | Pointed hat or hood, staff with round orb | Deep indigo cloth with cyan or teal glow | Cloth, wood staff, glowing crystal | Elixir purple (used by the elixir resource, see below) |

Notes:
- **Undead and mages must not use elixir purple.** The vault describes elixir as purple liquid, so purple on a unit would read as a resource. [Official: r ingame units mentions elixir as purple liquid; Estimate for the clash]
- **Map the table to the A/B/C faction idea in [[model-modular-armor-equipment]]:** Faction A is heavy (knights), Faction B is light (goblins and undead), Faction C is magic or ranged (mages and some beasts). This is a two-way mapping: keep one of them, not both.
- **Shared trim motif:** pick one motif (for example a rivet line or a bevelled band) and use it on the knights and goblins, so the set feels like one game. [Estimate; see [[model-modular-armor-equipment]] section 3]

### 3. Team colour systems (two sides)
**What the sources say:**
- **Do not depend on red vs green.** Red/green confusion is the most common colour-blind issue. Blue/orange (or blue/yellow) holds up better. [Source: Bugnet, colour-blind-friendly design, medium]
- **Pair colour with shape, text or position**, for example triangle vs square team markers. [Source: Bugnet; Game Accessibility Guidelines "no essential information by colour alone", medium-high]
- **Offer custom team colours** and presets. Gameaccessibilityguidelines reports that custom team colour selection is what colour-blind players most often request. [Source: gameaccessibilityguidelines.com, medium]
- **Palette-shifting filters are hard to do well** and are often poorly received. Prefer colour choices that work by default. [Source: gameaccessibilityguidelines.com, medium]
- **Check against the background.** A team colour can blend into the environment even when the two teams differ. The example given is red on brown. [Source: caniplaythat.com, medium]
- **Test with simulators and with real players**. Simulators do not settle the question alone. [Source: gameaccessibilityguidelines.com, medium-high]
- Clash Royale's arena is a saturated green that contrasts with the vibrant characters, and the game's contrast is a common reference point. [Source: Spanish legibility course, low; Gap for the official team colour rules]
- A community forum argues that red and blue read well against earth tones, and a rival game is criticised for mixing red and blue for allies and enemies. Consistency matters more than the exact pair. [Source: forum posts, low]

**Proposed team system for your game** [Estimate]:
- **Player side: blue** (cool, bright). **Enemy side: orange** (warm, bright). Blue/orange holds up for red-green and blue-yellow colour blindness.
- **Team colour on one neutral zone per unit**: the tabard, shield face, banner or a ground ring. Metal and bone stay neutral, as the armour note says. [Estimate; [[model-modular-armor-equipment]] section 7]
- **Second signal, every time:** a ground ring or a flag shape under each unit, and the team banner shape at the base. Use shape as well as colour.
- **River check:** the river is blue in the brief, so the player colour must not be the river's blue. Either shift the river toward teal-grey, or use a lighter blue with a white rim for the player team. [Estimate; test in Studio on a phone]
- **Card frames:** the frame border shows team (blue or orange) with a shape change, not only a colour change. [Estimate; see [[art-unit-portraits-and-icons]] section 5]
- **Team colour in code:** a Roblox `Team` object has a `TeamColor` (a BrickColor) that can drive UI. [Official Roblox API, Estimate for the use here; check in Studio]

### 4. How a consistent art style is documented
Documents that wo⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​