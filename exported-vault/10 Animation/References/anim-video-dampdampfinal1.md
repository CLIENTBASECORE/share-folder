---
type: research
status: current
tags: [animation, stylised, snappy, reference-video, frame-analysis]
created: 2026-11-05
updated: 2026-12-07
sources: 1
---

# dampdampFINAL1.mp4: lyric music-video edit, walk and silhouette dance

Frame-by-frame study of the creator's reference video `dampdampFINAL1` (sent 2026-11-05), one of 51 behind [[stylised-snappy-animation-study-2026-11-05]]. Measured with `motion_sheet.py`; sheets in `research/anim_study/sheets/`. Read the master page first; this page is the evidence.

## 1. What it is
A lyric edit set to a Japanese song. An R6 avatar with cat ears and a black outfit walks down a greyscale street, then the clip turns into pastel graphic panels: a flat lilac silhouette dance, a close-up face, and an end card with a cat. There is no combat and no weapon. The camera is a locked side-on shot that cuts on the beat. 1920x1080, 60 fps, 29.0 s (1740 f). Tool: 53 snaps, **median 1 f**, and 54 holds, median 11 f. Almost every snap is a 1 f beat cut, not body motion.

## 2. Beat tables (60 fps; 30 fps in brackets)

**A. Beat-cut walk (0 to 9 s)**
| Step | Frames | Notes |
|---|---|---|
| Walk cycle | continuous, on ones | Hunched bouncy walk, held in the same screen spot |
| "Cut" (acts as the accent) | 1 f: f150, f332, f339, f391, f404 ... | The background jumps to a new street. The character stays at the same screen position and keeps the same cycle phase |
| Shot length | 14 to 30 f [7 to 15] | Holds of 3 to 15 f between snaps in the tool output, one cut per beat |
| Anticipation / follow-through | none | The cut is the accent. The body never stops |

**B. Silhouette tumble dance (15.9 to 17.0 s)**
| Step | Frames | Notes |
|---|---|---|
| Entrance | f957 to f963 (6 f [3]) | The silhouette slides in from the right edge, upright |
| Pose 1 (kick) | f968 to f975 (8 f [4]) | Body tilted about 35 degrees, one leg kicked out sideways, one arm out. A moving hold with about 2 degrees of drift |
| Turn | f976 to f980 (5 f [2 to 3]) | The whole body rotates about 60 degrees as one block |
| Pose 2 (crouch-spread) | f980 to f991 (12 f [6]) | Legs in a wide A, arms in. Slowly sinks (squash read) |
| Pose 3 (lean back) | f992 to f999 (8 f [4]) | Tips back about 30 degrees, hair flicks |
| Recovery | none | Cut to the next lyric panel at about f1026 |

## 3. Placement
- **Walk:** torso pitched about 25 to 30 degrees forward, head down, shoulders up (a slouch). Arms swing little and close. Steps are short and wide with the knees soft. The bob is strong: the head rises and falls about a quarter of a head per step. It reads as cocky rather than real.
- **Silhouette poses:** the whole R6 body is treated as one rigid shape tilted off vertical (35 degrees, then 60 degrees, then minus 30 degrees). Limbs splay out to the sides so the outline reads instantly: one leg kicked straight out, arms at 45 to 90 degrees from the body. The character is off the ground, floating in a graphic panel. The hips lead each turn and the shoulders follow 1 to 2 f later.
- **Close-ups (15.0 to 15.6 s, 17.2 to 18.4 s):** the head fills the frame. The pose barely moves; the head tilts about 10 degrees and the arm rises to the face. Life comes from small moves plus the moving background.
- **Detachment:** none. **Scale cheat:** the silhouette grows about 30 percent between f964 and f990 as it "comes at" the camera.

## 4. Timing tricks
- **Cut on the beat, not on the pose.** Background swaps are 1 f with no transition, every 14 to 30 f, so the walk feels jumpy while the body moves smoothly.
- **Moving holds** in the dance: each pose holds for 8 to 12 f [4 to 6] with slight drift, linked by fast 4 to 6 f turns, a ratio of about 2:1, hold to move.
- The body is on ones but the graphics jump. The jitter comes from the edit layer (text pops, panels, backgrounds), not from the rig.
- Text appears word by word on the beat. Each new word is a 1 f pop with no fade-in, and it fades out slowly.
- There is no camera shake. The camera is locked side-on, so all the energy comes from cuts and the silhouette.

## 5. VFX / graphics
- **White outline** around the character (2 to 3 px) and a red star shape behind it on the street shots. This separates the figure from a busy greyscale background. Colour sits only on the character's stage.
- **Flat silhouette:** pale lilac (#DCDCF8), no shading, with a soft grey drop shadow offset down and right.
- **Panels:** jagged black and white diagonal bands with barbed-wire lines, pink and purple stars, and purple glow outlines on close-ups. All of it is in the lilac, pink and black palette.
- How graphics die: a hard cut, or a slow fade to white (f1083 to f1190) with a pink star wipe.

## 6. Why it works
- The jitter can live outside the body. A smooth, slightly exaggerated cycle plus hard 1 f cuts every half-beat reads as snappy without harsh keys.
- The silhouette test: when a pose is flat-filled, only tilted, splayed shapes survive. Every good pose here reads as pure outline.
- Whole-body tilt is a cheap, strong pose: rotating the entire R6 block 30 to 60 degrees off vertical reads as dynamic even with simple limbs.
- An outline plus a coloured shape behind the figure keeps a small character readable against detail. This applies directly to our bird's-eye camera.
- Holds of 8 to 12 f between quick turns give the eye time to register each pose.

## 7. Copy for our game (30 fps)
- **Idle or walk "swagger":** torso pitched 25 degrees forward, head bob of 0.25 head-height per step, and a step every 8 f. Smooth easing, no stepped keys.
- **Emote or victory dance:** 3 poses, each a moving hold of 4 to 6 f with 2 degrees of drift. Between poses, rotate the whole HumanoidRootPart 30 to 60 degrees in 2 to 3 f with the hips leading and the arms 1 f behind. Splay the limbs at least 45 degrees from the body so the pose passes a silhouette test from above.
- **UI and showcase:** pop text in 1 f on beats and fade it out over 10 f. Put a 2 px white outline (Highlight, OutlineTransparency 0) on the showcased unit with a coloured shape behind it.
- **Readability from above:** the white outline plus a coloured ground decal under each unit copies the "star behind the figure" trick for the bird's-eye camera.

<!-- hub-links:start -->

## Hubs and connections

**Task hubs:** [[hub-job-animation]]

<!-- hub-links:end -->
⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​