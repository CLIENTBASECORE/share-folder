---
status: research
type: research
tags: [research, animation, sprint-cycle]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 20
---

# Sprint and run cycle references (numbers, breakdowns, free clips)

Scope: the numbers and reference points needed to author a powerful but heavy commander sprint, to replace the stock run (which is the walk retimed, see [[animation-default-r15-keyframe-data]]). Locomotion blending and transitions are in [[animation-sprint-and-locomotion-blending]]; the walk and general cycle structure are in [[animation-walk-run-cycles]]. This note adds sprint-specific numbers, game breakdowns and asset options.

Confidence labels used below: **[sourced]** = a web source gives the value; **[derived]** = arithmetic from sourced values; **[tuning]** = no source, set by eye in Studio.

## Key rules (TL;DR)
- A sprint is a different gait, not a faster walk: longer flight, a forward torso, a deeper push-off and a bent-elbow arm pump. The stock run has none of these. [sourced: sports and animation sources; see Details]
- Speed = stride length x stride frequency. Early in a sprint, frequency is high and stride short; near top speed, stride length grows and contact gets shorter. Animate the sprint loop as the top-speed state, and drive the early acceleration by blending toward it. [sourced, coaching review]
- Top-speed ground contact is about 80 to 110 ms, and flight about 130 to 145 ms. At 30 fps that is roughly 2.5 to 3.5 frames of contact and 4 to 4.5 frames of flight. [sourced, small studies; derived frames]
- Arm pump: elbow near 90 degrees on average, front arm tighter (about 60 to 90) and back arm more open (about 90 to 120). Hands travel hip height to chin in a strong sprint. [sourced, coaching sources, ranges differ]
- Forward torso lean at speed: a rough 15 to 25 degrees for a committed sprint, 15 to 20 for a heavy character. Sports data shows elite sprinters are more upright than sub-elite, so a lean that is too deep reads as struggling, not powerful. [sourced range from earlier note; tuning for the exact value]
- A heavy sprint uses a longer, slower cadence (about 0.5 to 0.6 s per full cycle at 30 fps, roughly 16 to 18 frames) with more ground contact than a light sprint. [derived, see plan]
- Use a 6-key blocking plan (section 7): contact, push-off, down, contact (mirror), push-off (mirror), down. Animate hips and torso first, then legs, arms, head last.
- Head: keep it near level with eyes forward, a small lagged bob only. Repeating the hip bob on the head reads nervous. [sourced: animation school and biomechanics sources, qualitative]
- Free CC0 clips exist (Quaternius Universal Animation Library), but none is a heavy commander sprint and none was confirmed to retarget cleanly onto a blocky R15 rig. Expect to use them as a base and rewrite the upper body. [sourced; fit is derived]

## Details

### 1. Run cycle construction
- Two families of key-pose names appear. One is Contact, Down, Passing, Up (plus a mirrored set). The other is Contact, Down, Push, Peak (AnimSchool, Angelo Sta Catalina). The contact pose has a straight leg and the down pose a bent one. [sourced: [AnimSchool, key poses of a run cycle](https://blog.animschool.edu/?p=634)]
- A run differs from a walk because there is a moment with neither foot on the ground. The up or peak pose is where the body is highest and fully airborne, and the knees stay relatively still from down to peak. [sourced: AnimSchool; [Mocap Online, run cycle guide](https://mocaponline.com/blogs/mocap-news/run-cycle-animation)]
- AnimSchool says a realistic runner lands on the ball of the foot, while an exaggerated run may land heel-first with the foot placed farther from the body. [sourced]
- Eight key poses are a common run layout in one Adobe source (contact, down, break, up, mirrored). The earlier walk note already covers this structure. [sourced: [Adobe run cycle](https://www.adobe.com/uk/creativecloud/animation/discover/animation-run-cycle.html)]
- Overlap: toes should lag the foot by about 2 to 3 frames (one Maya forum post). [sourced, forum]

### 2. Cycle lengths at 24 and 30 fps
Frame counts from the sources (all at 24 fps unless stated):
- Fast run, 8 frames per step: lead foot lands about 3 times per second. [sourced: [Lynda, run cycle on eights](https://origin-www.lynda.com/Animation-tutorials/Animating-run-cycle-eights/434465/485703-4.html)]
- Jog on tens (10 frames per step, slower). [sourced, Lynda]
- 3D run tutorial: 10 frames per stride, keys at 0, 5, 10, 15, 20 (a 20-frame cycle). [sourced: [highend3d, run cycle](https://www.highend3d.com/tutorials/animating-a-run-cycle)]
- Conversion: 12 frames at 24 fps becomes 15 at 30 fps (one Lynda instructor). Another course warns against copying a 24 fps chart straight to 30 fps and suggests retiming. [sourced; derived]

Converted for Roblox (30 fps timeline) [derived]:
| Target | 24 fps frames | Seconds | 30 fps frames |
|---|---|---|---|
| Fast sprint, 1 step | 8 | 0.33 | 10 |
| Fast sprint, full cycle (2 steps) | 16 | 0.67 | 20 |
| Your game heavy sprint, 1 step | 10 to 11 | 0.42 to 0.46 | 12.5 to 14 |
| Your game heavy sprint, full cycle | 20 to 22 | 0.83 to 0.92 | 25 to 28 |
| Heavy sprint, faster variant (recommended) | 16 to 18 | 0.53 to 0.6 | 16 to 18 |

The recommended heavy sprint is a full cycle of 16 to 18 frames at 30 fps (about 0.55 s). This is slower than the 0.4 to 0.5 s stride of a light sprint, which fits a heavy character. Note that Roblox's stock run is 0.65 s and has no flight phase, so the sprint cadence can be close to the stock run but must carry flight and lean to read differently. [derived; tuning]

### 3. Lean angles
- Measured sprint data: elite sprinters keep the trunk more vertical than sub-elite across the first four steps. Trunk obliquity during acceleration fell from about 15 degrees to a plateau, while rotation rose to about 23 degrees. These are obliquity and rotation values, not forward lean, so do not copy them directly. [sourced: sports biomechanics paper, [search snippet](https://www.iat.uni-leipzig.de/datenbanken/iks/dvmf/Record/4054485)]
- Coaching: lean should come from the ground up through the hips, not bending at the waist, and at top speed the torso is close to erect. This argues for a lean that comes from the hip, and a smaller upper-body angle than a cartoon sprint might use. [sourced: coaching resource]
- Physics model: lean = atan2(horizontal acceleration, gravity). At 5 m/s^2 this gives about 27 degrees. This is a stylised model, not a measured value. [sourced model; Vulkan tutorial]
- Game reference: the Superhive add-on uses 24 degrees for run as a tool default (not a standard). [sourced tool default]
- Recommendation: total forward lean (LowerTorso plus UpperTorso X) of about 15 to 20 degrees at top sprint for a heavy commander; lean the upper torso less and the hips more. The stock run is 13 to 26 combined, so the target is similar in total but more hip-driven. [derived from stock data; tuning]

### 4. Arm pump amplitude and elbow angle
- General running: elbow angle around 80 to 100 degrees, allowed to vary 70 to 120 (coaching). [sourced: [Running Magazine, arm swing](https://runningmagazine.ca/?p=78687)]
- Sprint, front arm: about 60 to 90 degrees at the elbow (UK coaching); elite analysis gives 70 to 80. [sourced]
- Sprint, back arm: about 90 to 120 (UK coaching) or 80 to 90 (elite analysis). [sourced]
- Freelap analysis: on the front side the elbow closes below 90, and on the back side it opens above 90. Hands pass the hip on the way back and rise toward the chin in a hard sprint, with arms not crossing the body. [sourced: [Freelap, arm swing sprint mechanics](https://www.freelapusa.com/?p=6676)]
- Pump amplitude in angles: no source gave a shoulder swing in degrees. The stock R15 walk uses a shoulder X range of about -25 to +25 (see [[animation-default-r15-keyframe-data]]). A sprint should go higher, about -40 to +35 shoulder X with bent elbows, but this is [tuning].
- Elbow range for a sprint pump: 60 to 110 degrees (front 60 to 90, back 90 to 110). The stock default elbow range is 3 to 64, which is too straight for a sprint. [derived from the sources and stock data]

### 5. Foot strike, push-off and flight
- Top-speed ground contact: 80 to 100 ms in one coaching source; a 1998 study of Slovene national sprinters averaged about 108 ms. [sourced; the sources differ]
- Flight: 130 to 145 ms across four sprinters in the same study. At 30 fps that is about 4 to 4.5 frames. [sourced; derived]
- Competitive athletes at sprint pace gave contact 142 to 192 ms and flight 130 to 138 ms. This suggests the test pace was below true top speed. [sourced; small samples]
- Faster sprinters show shorter contact and longer flight. For a powerful feel, keep contact very short and make the flight clearly visible. [sourced]
- Foot phases: an air phase (toe-off to foot strike) and a ground phase (foot strike to toe-off), with plantarflexors dominant in the ground phase. [sourced biomechanics review]
- Ankle angles at foot strike and toe-off: no joint-angle number was found. Plantarflexion velocity near toe-off is the sprint-time correlate in a 2022 IMU study (Martin-Fuentes and van den Tillaar). Use [tuning] for ankle pose. [sourced qualitative]
- Drive phase: the push-off leg and hip extension do most of the forward work, so animate a strong hip extension on the push-off key. [sourced coaching]
- Heavy character: a longer ground contact per step than a light sprint and a lower stride frequency. This is inferred, not sourced. [tuning]

### 6. Head and upper-body stability
- Animation school: a steady head supports clear expression and reads as composed; the head should move less than the body, and small changes work better than exaggerated head motion. [sourced: [AnimSchool, head stabilisation](https://blog.animschool.edu/?p=973)]
- Human biomechanics: the head is stabilised after heel strike by a tuned-mass-like mechanism linked to arm counter-mass, and the vestibulo-colic reflex helps keep gaze level. This supports keeping the head level with a small lagged bob. [sourced: biomechanics papers, [PMC7139831](https://pmc.ncbi.nlm.nih.gov/articles/PMC7139831)]
- Practical: head pitch stays near level (the stock walk compensates with +5 to +21 pitch, which is a useful counter-pitch for a lean), with 2 to 4 degrees of lagged yaw bob. [derived; tuning]

### 7. Breakdowns of famous game sprints (what sources actually say)
- **Assassin's Creed III / Unity (Ubisoft):** GDC 2013, Laidacker and Dumas described a procedural movement system for running and free-running that avoided hundreds of thousands of new animations ("redo everything, but change nothing"). Simon Clavet's motion matching work (GDC 2016) followed. No sprint-specific numbers were found. [sourced: [TechRadar, AC III animation legacy](https://www.techradar.com/news/gaming/assassin-s-creed-iii-s-trailblazing-animation-legacy-lives-on-1140489); [GameAnim](https://www.gameanim.com/?p=13538)]
- **Motion matching in general:** pulls short mocap pieces by speed and input and blends 3 or 4 of them. Mentioned via The Last of Us Part 2 coverage. [sourced: [GamingBolt](https://gamingbolt.com/the-last-of-us-part-2s-new-motion-mapping-technique-provides-incredible-next-gen-leap-in-animations)]
- **Spider-Man (Insomniac):** no run-cycle breakdown was found. One transcript talks about blends between clips as the main source of choppy motion, and about anticipation poses. [sourced qualitative: Amara transcript]
- **Overwatch:** GDC 2017 "The Animation Pipeline of Overwatch" (Jesse Davis) covers the pipeline and hero rigs; no sprint numbers were found. [sourced: [GDC Vault](https://gdcvault.com/play/1024267/The-Animation-Pipeline-of-Overwatch)]
- **Fortnite:** Chapter 5 locomotion overhaul (about a year of work). Players said it felt slower, and Epic changed speed to suit the new animations. Epic describes its motion matching overhaul in a GDC session. An⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​