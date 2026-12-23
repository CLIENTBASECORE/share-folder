---
status: research
type: research
tags: [research, animation, heavy-walk-breakdowns]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 24
---

# Heavy and tank-class walk breakdowns (games, film, 2D principles)

Companion notes: [[animation-armored-commander-gait]] (armor biomechanics and the commander targets), [[animation-weight-and-character]] (timing and archetypes), [[animation-default-r15-keyframe-data]] (measured Roblox default joint ranges). This note does not repeat those. It adds what the game and film breakdowns and the 2D teaching sources give as numbers, and it records where the search came up empty.

**Evidence quality, up front.** Most game-specific searches returned no frame-level breakdown. Overwatch (Reinhardt, Roadhog), Dark Souls, Elden Ring, Halo, Space Marine, Baldur's Gate 3, Thanos, Brawl Stars, Clash Royale Golem and P.E.K.K.A produced no published walk timing, bob or joint numbers in this pass. The usable numbers come from 2D teaching material (Brian Lemay, Animost, a Williams-method walk-cycle blog) and from the Roblox default measurements already in the vault. Treat everything below as a starting point to test in Studio.

## Key rules (TL;DR)
- **Frame count is the first weight dial.** Brian Lemay's ladder (on twos, 24 fps): 8 drawings = 3 steps/s, 12 = 2 steps/s ("natural"), 16 = 1.5 steps/s ("stroll"), 24 = 1 step/s ("very heavy and ponderous"). A 24-drawing cycle is the giant reference; an 8-drawing giant "would look ridiculous" ([Lemay](https://www.brianlemay.com/Pages/animationschool/animation/1stsemesteranimation/walks/walkcycle1a.html)).
- **Gap between sources.** Animost gives normal walks as 24 frames per cycle (two steps) and slow walks as 32 to 40+ frames ([Animost](https://animost.com/tutorials/tips-for-animating-walk-cycles/)). A 36 to 40 frame cycle at 30 fps (the commander target in [[animation-armored-commander-gait]]) is about 1.2 to 1.3 s, roughly 92 to 100 steps/min. That sits between Lemay's natural walk and his giant. Pick one reference and state it.
- **Hold the contact pose longer than the passing pose.** Lemay and Animost agree that the cycle is built from contact, down, passing and up. A heavy read comes from spacing: more frames at contact and down, fewer in the passing and up poses. No source gives an exact hold count; the 2 to 3 frame hold in the commander note is an estimate.
- **Bob is a side effect to reduce, and no source gives a ratio.** Animost says hips dip "slightly" and "don't overdo it." Army load studies say bob rises under armor, but they give no percentage ([DTIC ADA332749](https://apps.dtic.mil/sti/pdfs/ADA332749.pdf)). The measured Roblox default is 0.66 studs peak to peak (see below), so the commander table's "1 to 2 percent of height" needs checking against that figure.
- **Shoulders counter-rotate; hips stay quiet.** Adobe and Lynda both say to oppose the torso to the hips in the passing pose, but neither gives degrees ([Adobe](https://www.adobe.com/in/creativecloud/roc/blog/video/animation-walk-cycle.html); [Lynda](https://origin-www.lynda.com/Animation-tutorials/Create-contact-pose/434462/475157-4.html)).
- **A heavier feel from slower timing, not new poses.** A Lynda course says moving from twelves to sixteens or eighteens, or changing pose spacing, adds weight. Lemay says the same thing in his list of adjustable traits (hip wiggle, stride length, foot lift, arm swing), without numbers.
- **Camera shake pairs with the footfall, not the whole walk.** The only sourced pattern is a per-step shake tied to movement, with intensity scaled to size. Keep it short and small (see [[animation-weight-and-character]] for the 0.1 to 0.3 s band).
- **Sound sells size through drag.** A footstep sound vendor says a dragging sole conveys size more than volume. Use this for the footfall pass.
- **Brawler and tank frames are not published.** Clash Royale, Brawl Stars and Overwatch give no frame data. Any "Golem frame count" you see online is a third-party asset claim.

## Details

### 1. 2D frame-count ladder (the most usable numbers)
Lemay's walk analysis gives the cleanest published table ([Lemay](https://www.brianlemay.com/Pages/animationschool/animation/1stsemesteranimation/walks/walkcycle1a.html)):
| Cycle (drawings) | Held on | Steps per second | Reads as |
|---|---|---|---|
| 8 | twos | 3 | fast |
| 10 | twos | 2.5 | |
| 12 | twos | 2 | natural human walk |
| 16 | twos | 1.5 | stroll |
| 24 | twos | 1 | giant, ponderous |
| 4 key poses | twos | 6 | run-like |
| 4 key poses | threes | 4 | |
| 8 | threes | 2 | |

- Every regular walk cycle is built from four key drawings (contact, down, passing, up) doubled into eight, with one inbetween per key ([Lemay](https://www.brianlemay.com/Pages/animationschool/animation/1stsemesteranimation/walks/walkcycle1a.html)). Lemay says walk cycles should use an even drawing count.
- Lemay's ostrich demo is a useful caveat: 24 drawings on twos and ones gave one step every half second. Steps per second depends on how long each drawing is held, not on the drawing count alone.
- Converting to Roblox: at 30 fps, a 24-drawing-on-twos cycle is 48 frames (1.6 s). That is slower than the commander target and matches Animost's slow-walk range (32 to 40+ frames at 24 fps, or 1.3 to 1.7 s).
- A brisk walk split into a 12-frame half-cycle (contact on 1, down on 4, passing on 7, up on 10) and a sneaky or sad stroll stretched to 24 frames per step come from a student walk-cycle guide ([geosirius walk guide](https://geosirius.ifz.ru/animate-walk)). This is secondary; the frame numbers are plausible but not checked against a published breakdown.
- Preston Blair's stock walk is described in a student blog as an 8-frame stride cycle. The blog gave no Blair page or figure, so treat this as unverified. I did not find a Blair heavy or "strut" frame count.

### 2. Animator's Survival Kit (Williams) and Blair
- The Williams method is organised around contact, down, passing and up, and the book's walk section runs to about 111 pages, covering weight at length ([course notes via ulster.ac.uk blog](https://blogs.ulster.ac.uk/scottmoore/?p=1719)). The book's exact heavy-walk numbers were not read in this pass.
- Williams' runs-and-jumps mini says a heavy, lazy person runs very differently from an athletic child, and that holding both feet off the ground for one frame turns a walk into a run (search snippet, [Backstory listing](https://backstory.london/products/9780571358427)). That is the best published hint that "heavy" is a different gait, not a slower copy.
- Williams' "Flexibility and Weight" note (catalogue text only) says to stay aware of weight on every drawing ([Backstory](https://backstory.london/products/9780571358434)).

### 3. Game and film breakdowns (what exists, and what does not)
- **Overwatch Reinhardt and Roadhog.** No walk breakdown was found. Overwatch's GDC 2017 first-person talk (Boehm) is the nearest source: Genji walks faster but keeps the upper body steady to signal discipline, and Junkrat's gait reflects his prosthetic leg. Reinhardt is not covered in the write-up ([Invenglobal summary](https://www.invenglobal.com/articles/1187/how-overwatchs-first-person-animation-breathed-life-into-heroes)). A third-party Reinhardt rig for Cinema 4D exists with a linked breakdown video, but it was not opened ([Gumroad listing](https://cs-motion-design.gumroad.com/l/UJFpl)). An Unreal forum post reports one walk used for every direction, which points to a blend-space issue rather than a design choice ([Unreal answers](https://answers.unrealengine.com/questions/729936/view.html)).
- **Dark Souls and Elden Ring.** Weight in these games is an equip-load stat that slows rolls and backsteps, not a different walk pose ([Fextralife](https://darksouls.wiki.fextralife.com/Armor+Comparison+and+Best+Armor)). Community commentary says giants and trolls are meant to feel much stronger than the player ([Steam discussion](https://steamcommunity.com/app/1245620/discussions/0/4932019356828815627)). No frame data.
- **Skyrim heavy-armor walks** are a separate walk set in community animation mods, so the heavy walk is a pose change, not just a speed change ([Nexus Mods, via the armored-commander note](https://www.nexusmods.com/skyrimspecialedition/mods/51507)).
- **Halo Spartans.** Bungie's design goal was a bulkier "walking tank" look, and 343's Halo 4 handled weight partly through player physics and motion capture. No walk-cycle numbers were found ([Halo sources, search snippets](https://kotaku.com/here-s-why-master-chief-s-going-to-look-different-in-ha-5885765)). Destiny's SIGGRAPH 2014 animation course covers the locomotion pipeline, not Spartan gait ([Destiny SIGGRAPH](https://advances.realtimerendering.com/destiny/siggraph2014/animation/index.html)).
- **Warhammer Space Marines.** No walk breakdown. Fan wiki weight figures (700 lb, 8 ft 1 in) are community values, not official ([Bell of Lost Souls](https://lounge.belloflostsouls.net/archive/index.php/t-34617.html)).
- **Baldur's Gate 3.** Heavy armor is a mobility trade-off in the rules, not an animation change in the sources found ([bg3 wiki](https://bg3.wiki/wiki/Animated_Armour) covers a different enemy type).
- **Thanos.** Facial and muscle-rig work is documented (muscle shape controls for "firing" muscles), but no stomp or walk analysis ([Motion Picture Association interview](https://www.motionpictures.org/?p=19906)).
- **Hulk-style brutes.** A Polycount critique said a heavy walk needed more forward lean and bob with each footfall, and that timing was "linear." A BlenderNation 2026 walk-fix article covers a deeper knee bend and lower hip on contact for heavy characters ([BlenderNation](https://www.blendernation.com/2026/05/28/how-to-fix-bad-walk-cycles/)). Both are advice, not measurements.
- **Brawl Stars.** No official or fan breakdown with frames. Third-party sprite packs claim 4-frame and 10-frame heavy walks; these are asset-store claims ([summerengine pack](https://www.summerengine.com/es/asset-store/bruto-locomocion-pixel-art-16-bits-a225f79a), [Slade pack](https://cesrex.itch.io/slade)).
- **Clash Royale Golem and P.E.K.K.A.** Only wiki stats: Golem is slow with a 2.5 s hit speed; P.E.K.K.A is slow and high-damage ([Liquipedia](https://liquipedia.net/clashroyale/Golem)). A Mini P.E.K.K.A write-up describes a "determined gait" and grunts while charging, with no timing ([weareopen summary](https://discourse.weareopen.coop/news/mini-p-e-k-k)). These are low-quality sources.

### 4. Foot placement and track width
- Armor studies: load increased double-support time and trunk tilt, and made the walker's base wider in practice ([armored-commander note](animation-armored-commander-gait), via the DTIC report). For animation, that means a wider, planted track.
- Lemay's wording: a wider stance sells a stable, planted, heavy character; a narrow stride with high lift reads quick and light. This is a teaching opinion, not a measurement.
- Animost: the opposite hip tilts slightly when a foot moves forward, to sell weight.

### 5. Arm swing
- US Army drill arm swing is 9 in forward and 6 in back, a roughly 3:2 ratio ([armored-commander note](animation-armored-commander-gait)).
- A Polycount comment on a heavy sword walk says the weapon arm should stay still while the other works harder, with hold time and a weighted landing ([Polycount](https://polycount.com/discussion/comment/2247349)).
- A Hulk-style forum critique says the arms should exaggerate their counter-swing, and a second animator suggested drag or overlap on the arms ([Polycount, Hulk-style thread](https://polycount.com/discussion/comment/1790094)).
- The Roblox default arm swing is -32 to +25 degrees on the shoulder, and elbows never straighten (3 to 64 degrees) ([default data](animation-default-r15-keyframe-data)).

### 6. Torso lean and head
- Roblox default torso lean is about 13 to 26 degrees combined, with the head counter-pitching +5 to +21 degrees ([default data](a⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​