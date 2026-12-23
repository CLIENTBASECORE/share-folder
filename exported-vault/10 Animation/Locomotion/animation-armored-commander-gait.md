---
status: research
type: research
tags: [research, animation, armored-gait]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 20
---

# Armored commander gait: heavy, upright, intentional walk

Companion notes: [[animation-walk-run-cycles]] (cycle mechanics) and [[animation-weight-and-character]] (weight principles). This note covers what changes when the walker wears plate or mail, how marching and parade walks are specified, how games and film stage armored leaders, and which gait traits read as calm authority rather than elegance.

## Key rules (TL;DR)
- Armor makes walking expensive, so a believable armored walk is shorter, slower in cadence, and more deliberate. Research on 15th-century plate found walking cost about 2.1 to 2.3 times normal energy, mostly from limb swing and restricted breathing, not just the extra mass ([Improbable Research](https://improbable.com/2011/07/19/energy-cost-of-heavy-armor-on-knights/); [Medievalists.net summary of Askew, Formenti and Minetti 2012](https://www.medievalists.net/2014/02/10/limitations-imposed-by-wearing-armour-on-medieval-soldiers-locomotor-performance/)).
- Use a cadence near the drill "quick time" floor, not a jog. Standard quick time is 120 steps per minute; slow or ceremonial time is 60 to 80 ([Wikipedia: Marching](https://en.wikipedia.org/wiki/Marching); [Canadian Armed Forces drill manual](https://www.canada.ca/en/services/defence/caf/military-identity-system/drill-manual/chapter-3.html)). For a heavy but not funereal figure, target roughly 95 to 105 steps per minute.
- Shorten the step. Drill steps are about 75 cm (30 in) in army quick time and 61 cm (24 in) in some Air Force material ([Military.com](https://www.military.com/join-armed-forces/the-basics-of-marching.html); [USAF JROTC drill pamphlet](https://www.airuniversity.af.mil/Portals/10/AFJROTC/documents/Training/Drill_Pamphlet_Intro_to_Drill_and_30-Step_13_Feb_2023.pdf)). Armored walkers tend toward the shorter end.
- Keep the pelvis quiet. Under body-armor load, studies report a longer double-support phase, a smaller trunk-tilt range, and larger vertical hip displacement, which reads as bounce. Reduce transverse pelvis rotation and vertical bob; a commanding walk is a stable torso on a steady base.
- Hips do not lead. Pelvis-thorax counter-rotation grows with walking speed ([Rijksuniversiteit Groningen study](https://research.rug.nl/en/publications/interaction-between-thorax-lumbar-and-pelvis-movements-in-the-tra/)). At a slow, heavy speed, keep pelvis and chest close to in phase and let the shoulders carry the motion.
- Shoulders read as dominance. A 2025 motion-capture study of 52 men found side-to-side torso sway and shoulder abduction (shoulders held open and wide) independently predicted perceived physical dominance, alongside body size ([McCarty et al., Scientific Reports, via PMC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12480651/)).
- Keep the feet on a wide, independent base. Armor-restricted walkers widen their base of support (more double-support time), and a wide stance reads as planted. Avoid a single "runway line" where each foot lands on the line in front of the other.
- Arm swing gets smaller under armor. Restricting arm swing raised stability-seeking behavior (wider base, longer double support) in studies of walking with arms held ([Frontiers in Bioengineering 2021](https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2021.645581/full)). Use small, controlled arm arcs with the hand resting near the hip or a held weapon.
- Add a slight knee bend at contact and a small head and neck lag. These cushion the step and suggest mass without bounce ([Animost walk-cycle tips](https://animost.com/tutorials/tips-for-animating-walk-cycles/)).
- Set cadence, step length and swing as numbers first, then tune by eye. The per-character values below are estimates to test in Studio, not published standards.

## Details

### Biomechanics of walking in armor
- The Askew, Formenti and Minetti work used 30 to 50 kg of armor (the 15th-century field range) and armored interpreters on a treadmill. Walking cost about 2.1 to 2.3 times normal; running about 1.9 times. Most of the excess came from swinging the limbs and from impaired breathing ([Improbable](https://improbable.com/2011/07/19/energy-cost-of-heavy-armor-on-knights/)).
- A commentary on the same work reported that stride length, stride angle and ground contact time stayed roughly the same when weight was added at the foot. In other words, people keep a familiar pattern and pay in effort, which supports a "same rhythm, heavier feel" animation approach rather than a radical change in step shape. Treat this as secondary; I did not verify the full paper's numbers.
- A US Army vest study reported that load increased double-support time, reduced trunk tilt range and increased vertical hip displacement ([Army report, DTIC ADA332749](https://apps.dtic.mil/sti/pdfs/ADA332749.pdf); see also [Oklahoma State body-armor gait work](https://shareok.org/handle/11244/6705)). For animation, that means: more time with both feet down, less lean, more bob. The bob is a side effect to reduce, not a feature to add.
- Load on one side of the torso produced uneven, unnatural walking. Symmetric plate is easier to read as "balanced and in command" than a lopsided load ([Ballistic body armour gait study](https://scholars.okstate.edu/en/publications/impact-of-ballistic-body-armour-and-load-carriage-on-walking-patt/)).

### Military march and parade step
- Cadence: quick time 120 steps per minute; double time 180; slow time 60; funeral or ceremonial 80 (Canadian manual). Wikipedia lists 116 for RAF and Royal Navy quick march and 140 for some rifle units. A guide quoting a US Marine order gives 112 to 120 ([Military blog quoting the order](https://civilwartalk.com/threads/how-many-steps-per-minute-when-marching.139543/)); treat that as second-hand.
- Step length: army 30 in (75 cm) heel to heel in quick time; JROTC 24 in. Parade steps are measured and fixed, so a commander's walk is a "step set" rather than a free stride.
- Arm swing (US Army): 9 in forward and 6 in back, measured from the trouser seam, from a 1958 change. The earlier figure was 6 forward and 3 back, still used by Air Force JROTC. The ratio is roughly 3 to 2 forward to back ([Drillmaster arm-swing study](https://thedrillmaster.org/2024/09/03/a-drillmaster-study-on-arm-swing/); [Wikipedia: Marching](https://en.wikipedia.org/wiki/Marching)).
- Posture: chest up, shoulders square and back, head level. Drill manuals stress a level head and fixed shoulder line, which is why parade walks feel "dominant": the upper body does not wander.
- Some armies swing only the right arm or bend it, and goose-step variants exist. These are stylized parade forms, not general commander walks.

### How games and film stage armored leaders
- Dark Souls: weight is a mechanical stat (Equip Load, tied to Vitality) that slows rolls and backsteps rather than changing the walk pose. "Heavy" is a community classification, not an official game label ([Fextralife armor comparison](https://darksouls.wiki.fextralife.com/Armor+Comparison+and+Best+Armor)). Lesson: heavy in games is often felt through speed and recovery, not a different walk pose.
- Skyrim: community animation mods (Nexus results) split walk, run and sprint sets by chest-armor class. Heavy-armor sets change the walk pose itself, and the heavy-armor walk is a separate animation pack. Idle and walk are linked, so changing one changes the other ([Nexus Mods Skyrim results](https://www.nexusmods.com/skyrimspecialedition/mods/51507)). Heavy armor in these mods is described as weighty and sturdy.
- Film (Game of Thrones and related HBO productions): actors in armor often could not perform rehearsed moves once suited. Choreography was adapted to armor weight and set conditions ([TheWrap on A Knight of the Seven Kingdoms stunts](https://www.thewrap.com/industry-news/awards/a-knight-of-the-seven-kingdoms-stuntman-interview-zach-roberts/)). Knightfall-style training used chainmail for weeks so cast members learned to move under restriction. The visual lesson is the same: restrained, planted movement with fewer big gestures.
- Total War: no official source found on general or commander walks. Fan mocap tutorials exist for marching speeds, built from traced video ([TWCenter tutorial](https://www.twcenter.net/threads/tutorial-on-motion-capture-for-the-common-man-especially-for-walking.600797/)). A practical route is filming yourself walking with a weighted object, as several forum critics suggested ([Polycount critiques](https://polycount.com/discussion/comment/2436860)).

### Commanding gait vs elegant or runway gait
Research on sex differences is mixed. Women in one large study (55 men, 36 women) showed greater pelvic obliquity but a more stable torso and head, and greater arm swing ([BYU gait study](https://scholarsarchive.byu.edu/facpub/1622)). Another study found men had higher side-to-side center-of-gravity movement, and women had higher pelvic obliquity ([gait-parameters review](https://pmc.ncbi.nlm.nih.gov/articles/PMC5890221)). A perception study reported that women's walks rated more attractive with feminine hip sway and men's with shoulder swagger (press coverage of an NYU and Texas A&M study, [Greatwalks](https://www.greatwalks.com.au/news/boffins-reckon-walking-with-a-swagger-makes-you-look-tougher)). I found no study comparing foot placement by sex. The forum claim that men "duck walk" with toes out is anecdotal.

Design takeaway (applies to the character, not biology): elegant walks lean on hip rotation and pelvis sway, narrow foot line, and quick, light arm movement. Commanding walks lean on shoulder and torso sway, a wider foot track, open shoulders, a steady pelvis, and slower timing. Use the second set for the commander.

### Gait traits that read as intentional, powerful, calm
- Stable head and torso, with a level chest line (the Northumbria dominance study and the drill manuals agree on posture).
- Shoulders open (abducted) rather than rolled forward.
- Moderate torso sway, not hip sway. Sway from the shoulder line reads as confident; sway from the pelvis reads as pleasant or playful.
- Slow, even timing with a clear hold at contact. Armor-restricted walkers are deliberate, not hurried.
- Small, controlled arm swing with the hand near the hip or weapon.
- Consistent, equal steps with no skid or wobble. Feet land flat.

## Roblox-specific limits & settings

Roblox does not publish exact animation-editor standards here, so the following are estimates for a blocky R15 rig to test in Studio. Verify the framerate and joint names in your own Animation Editor before tuning.

| Parameter | Current default guess | Commanding heavy target (estimate) |
|---|---|---|
| Cycle length | 32 frames at 30 fps (about 1.07 s, roughly 112 steps/min) | 36 to 40 frames at 30 fps (about 1.2 to 1.3 s, roughly 92 to 100 steps/min) |
| Step length | 0.35 to 0.40 of character height per step | 0.28 to 0.33 of height per step |
| Hip (pelvis) yaw | plus or minus 6 to 8 degrees | plus or minus 2 to 3 degrees |
| Shoulder counter-yaw | plus or minus 8 to 10 degrees | plus or minus 6 to 8 degrees |
| Torso (Waist/Chest) sway (roll) | plus or minus 3 to 5 degrees | plus or minus 4 to 6 degrees, shoulder-led |
| Pelvis vertical bob | about 3 to 4 percent of height | 1 to 2 percent of height |
| Forward torso lean | 0 to 3 degrees | 0 to 2 degrees |
| Shoulder abduction at rest | 5 to 8 degrees | 10 to 14 degrees |
| Arm swing at shoulder, forward | 15 to 20 degrees | 12 to 16 degrees |
| Arm swing at shoulder, back | 10 to 12 degrees | 7 to 10 degrees (about 3 to 2 ratio, forward to back) |
| Foot lateral offset (track width) | about 10 percent of height | 12 to 15 percent of height |
| Knee bend at contact | 5 to 10 degrees | 8 to 12 degrees, held 2 to 3 frames |
| Head/neck lag | 1 to 2 frames | 2⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​