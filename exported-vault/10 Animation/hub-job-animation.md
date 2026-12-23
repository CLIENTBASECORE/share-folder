---
type: hub
tags: [hub, task-hub, animation]
created: 2026-12-07
updated: 2026-12-07
sources: 432
---

# Job hub: Animation

[[hub-map]] · [[hub-connections]] · [[index]] · Filing rules: [[filing-rules-job-animation]]

**This job:** Animate anything: attacks and hits, locomotion, cutscenes, and the Blender to Roblox export.

**Master skill:** Animation. It sends you here.

## Start here, in order

0. Your context pack: [[pack-unit-animation-clip]], [[pack-cutscene]]
1. [[gemini-study-prompts-howto]]
2. [[stylised-snappy-animation-study-2026-11-05]]
3. [[biomechanics-and-balance-master-sheet]]
4. [[golden-standard-restudy-2026-11-06]]
5. [[r6-range-of-motion-formula]]
6. [[blender-to-roblox-animation-export-howto]]
7. [[clip-checker-howto]]
8. [[animation-clip-study-link-table]]

## Subcategories

| Subcategory | Pages |
|---|---|
| [[#General (77)\|General]] | 77 |
| [[#Blender to Roblox pipeline (16)\|Blender to Roblox pipeline]] | 16 |
| [[#Combat (14)\|Combat]] | 14 |
| [[#Creatures and mounts: Mounts and creatures (4)\|Creatures and mounts: Mounts and creatures]] | 4 |
| [[#Cutscenes (2)\|Cutscenes]] | 2 |
| [[#Cutscenes: Build guides (4)\|Cutscenes: Build guides]] | 4 |
| [[#Cutscenes: Built cutscenes (5)\|Cutscenes: Built cutscenes]] | 5 |
| [[#Cutscenes: Gold references (2)\|Cutscenes: Gold references]] | 2 |
| [[#Cutscenes: Grammar and direction (10)\|Cutscenes: Grammar and direction]] | 10 |
| [[#Hits, deploy and death (11)\|Hits, deploy and death]] | 11 |
| [[#Locomotion (26)\|Locomotion]] | 26 |
| [[#Principles and style (90)\|Principles and style]] | 90 |
| [[#References (103)\|References]] | 103 |
| [[#References: Leg study 2026-11-08 (4)\|References: Leg study 2026-11-08]] | 4 |
| [[#References: Order study 2026-11-08 (4)\|References: Order study 2026-11-08]] | 4 |
| [[#References: Pass 4 body mechanics (5)\|References: Pass 4 body mechanics]] | 5 |
| [[#References: Restudy 2026-11-06 (29)\|References: Restudy 2026-11-06]] | 29 |
| [[#Sources (8)\|Sources]] | 8 |
| [[#your game: Runs built here (8)\|your game: Runs built here]] | 8 |
| [[#your game: Unit clips (10)\|your game: Unit clips]] | 10 |

## Do a task

| To do this | Read |
|---|---|
| Make a walk or run | [[player-walk-run-v6-howto]], [[cycles-walk-a-reconstruction-2026-11-07]], [[cycles-walk-a-hyb5-failure-analysis-2026-11-08]], [[cycles-walk-a-g10-discrepancy-analysis-2026-11-08]], [[player-walk-v17-howto]], [[smooth-vs-snappy-animation-styles]], [[stylised-run-howto]], [[player-run-reference-discrepancies-2026-11-06]], [[player-run-analysis-2026-11-05]], r6 walk cycles from tiktok tutorials, [[animation-walk-run-cycles]], kaykit run retarget test |
| Make an attack | [[stylised-snappy-animation-study-2026-11-05]], [[r6-pose-cookbook-2026-11-16]], [[biomechanics-and-balance-master-sheet]], [[weight-shifting-guide-study-2026-11-28]], [[posing-and-style-reference-batch-2026-11-28]], [[golden-standard-restudy-2026-11-06]], [[r6-range-of-motion-formula]], [[smooth-vs-snappy-animation-styles]], [[two-handed-overhead-chop]], [[animation-anime-combat-move-tables]], [[animation-combat-attacks-timing]], [[animation-melee-swordplay-reference]] |
| Get an animation from Blender to Roblox | [[animation-import-runbook]], [[animation-blender-to-roblox-pipeline]], [[animation-blender5-export-verified-steps]], [[animation-fbx-import-troubleshooting]] |
| Animate a melee or ranged attack | [[two-handed-overhead-chop]], [[animation-melee-swordplay-reference]], [[animation-ranged-and-spellcasting]], [[animation-weapons-and-tools]] |
| Handle deploy, death and destruction | [[animation-unit-spawn-and-deploy]], [[animation-ragdoll-and-physics-death]], [[animation-destruction-and-collapse]] |
| Sync an effect to an attack | [[animation-vfx-sync-and-timing]], [[vfx-combat-impacts]] |
| Plan a cutscene | [[pack-cutscene]], [[roblox-cutscene-camera-tips-2026-11-28]], [[gold-cutscene-going-crazy-breakdown]], [[cutscene-grammar-restudy-2026-11-06]], [[cutscene-direction-from-references]] |
| Build the camera and runner | [[roblox-cutscene-build-guide]], [[animation-cutscenes-and-camera]], [[fight-cutscene-camera-study]] |
| Add effects and wind meshes | [[wind-mesh-cutscene-howto]], [[gold-vfx-references-study-2026-11-15]], [[vfx-reservoir-study-2026-11-16]], [[os-vfx-jaxelos-dissection-2026-11-15]], [[os-vfx-batch2-dissection-2026-11-15]], [[os-vfx-batch3-dissection-2026-11-15]], [[vfx-texture-taxonomy]], hit colour wind study, [[golden-pillar-cutscene-vfx-breakdown]], [[vfx-video-study-2026-11-05]] |
| Make a summon reveal | warp summon banner and reveal, [[gacha-summon-cutscene-study-2026-11-06]], [[warp-dive-summon-cutscene-howto]], [[summon-sting-howto]] |
| Make a unit spotlight or trailer | unit spotlight and trailer structure, undertale unit kit vfx, [[pack-thumbnail-promo-render]] |
| Make a transition or intro | combat cutscene impact clips, [[quick-transition-analysis]], [[hexagon-star-intro-breakdown]], [[versus-intro-cutscene-howto]], [[teleport-arrival-cutscene-howto]] |
| Find a Studio or animation plugin | [[animation-editor-and-plugins]], [[ui-resources-plugins-software-components]] |
| Find animation clips | [[animation-free-clip-sources]], [[animation-run-sources-and-licences]], [[animation-quaternius-ual-inspection]] |
| Learn from tutorials | [[animation-learning-resources-catalog]], [[animation-tutorial-digests]], [[ui-tutorial-transcripts-notes]], [[ugc-hair-tutorial-digests]], [[ugc-creator-process-breakdowns]] |

## Tools and scripts

- Base model: `muscular_character_base`
- R6 walk builder: `r6_walk` (`build_r6_anim.py`, `setup_r6_walk_and_run.luau`)
- R15 walk and retarget: `r15_walk`, `kaykit_retarget`
- Unit files: `mercenary`
- Muscle tests: `ref_test_muscle_v*.py`
- Pose preview without screen control: [[tools-animation-pose-preview-without-screen-control]]
- Seeded bot-vs-bot runs, 1,000-run mirror check at 45 to 55% ([[engineering-workflow-playbook]])
- Pack VFX through `VFXKit` ([[anime-vfx-playbook]])
- Open-source chassis to study: A-Chassis, OpenChassis ([[hub-job-studio-workflow]])
- Standard modeling and upload path in [[hub-job-blender-modelling]]
- Decoders for creator saves: `moon2_decode.py`, `eclipse_decode.py`
- Gold textures by job: `vfx-gold-effects`
- Clip checker: `clip_checker`

## Neighbouring jobs

- [[hub-job-vfx]]: effects on the hit
- [[hub-job-sound]]: sounds on the beat
- [[hub-job-character-modelling]]: the rig

## Reference images

All folders and files: [[ref-images-job-animation]].

## All pages

### General (77)

- [[animation-adaptive-animation-deep-dive]]: How a custom rig is mapped onto Roblox's standard animation set through Adaptive Animation, the HumanoidRigDescription...
- [[animation-clip-study-link-table]]: Summary. One table for the 43 measured clip pages and 15 other animation studies that no how-to or pack linked to...
- [[animation-curveanimation-and-keyframe-data]]: How Roblox stores and plays animation keys, how frame rate is handled, how to keep clips small, and how to author in...
- [[animation-custom-animate-controller]]: How Roblox's default Animate LocalScript works, the safest ways to swap its animations for custom Blender clips on R15...
- [[animation-easing-curves-and-springs]]: The math and feel of easing for your game units, bridges, drawbridges, and UI. Animations are authored in Blender with...
- [[animation-editor-and-plugins]]: Start in the built-in Animation Editor (Avatar tab or Window > Avatar). It is free, works on R6 and R15, and only...
- [[animation-editor-workflow-recipes]]: Hands-on recipes for the built-in Animation Editor. Concepts, easing theory, curve data and the Blender pipeline are in...
- [[animation-faces-and-expressions]]: Dynamic heads and FaceControls, Animation Editor face tools, Blender-to-Roblox face pipeline, classic decal faces,...
- [[animation-flying-and-floating-units]]: Air units in your game seen from a fixed, steep top-down camera on a phone. Covers wing and hover timing, banking,...
- [[animation-game-feel-and-controls]]: How a third-person character should accelerate, decelerate, turn and respond to input so the lobby feels heavy,...
- [[animation-graphs-deep-dive]]: What Animation Graphs are, the editor, the node list (with what each node does per the enum), locomotion blending, state...
- [[animation-head-look-and-idle-implementation]]: (1) a head-and-neck look toward the mouse cursor or camera direction, written as a client-side offset on top of playing...
- [[animation-ik-and-head-look]]: Making an R15 character's head (and a little chest) turn toward the cursor or camera target, plus foot IK, arm IK for...
- [[animation-lobby-emotes-social]]: Build on Roblox's native emote system first (HumanoidDescription:SetEmotes, SetEquippedEmotes, Humanoid:PlayEmote). It...
- [[animation-making-r15-look-good]]: R15 standard rig has 15 mesh parts and 17 bones/joints (Root, HumanoidRootNode, LowerTorso, UpperTorso, Head, arms with...
- [[animation-partial-body-and-additive]]: How to author clips that key only some joints (arms, head, torso) so they play over a walk or idle; how Roblox resolves...
- [[animation-priorities-layering]]: Roblox has seven AnimationPriority levels. Named from highest to lowest: Action4, Action3, Action2, Action, Movement,...
- [[animation-procedural-locomotion-luau]]: Can code-driven locomotion (sine gait, foot IK, lean from acceleration, weight shift, bob) layered over authored clips...
- [[animation-production-planning]]: Older note. Where they disagree, animation-production-planning-verified wins.
- [[animation-production-planning-verified]]: Checks each estimate in animation-production-planning against web sources. Search budget was about 6 to 12 searches; this...
- [[animation-reference-mocap-retargeting]]: The fastest legitimate ways to get good run, walk and idle clips for R15 characters in your game. It covers video...
- [[animation-roblox-recent-features]]: What Roblox shipped or announced for animation between 2024 and October 2026, with dates and a certainty mark on each...
- [[animation-study-index-2026-12-14]]: Key poses first, then breakdowns, then in-betweens. "Our animation style is ALWAYS from now on without fail pose to pose...
- [[animstudy-anims-animsaves-run-2026-11-22]]: Summary: baked (a key on almost every frame), 0.667 s, 41 keys, measured by script from the creator's open-source drop....
- [[animstudy-animsss-animsaves-run-2026-11-22]]: Summary: baked (a key on almost every frame), 0.615 s, 41 keys, measured by script from the creator's open-source drop....
- [[animstudy-clip-table-2026-11-22]]: Summary: one row per measured clip from the creator's open-source drop of November 22nd, 2026: length, keys, kind (baked...
- [[animstudy-doombreakerrig-animsaves-sword-idle-2026-11-22]]: Summary: baked (a key on almost every frame), 3.75 s, 226 keys, measured by script from the creator's open-source drop....
- [[animstudy-emote-animsaves-dare-2026-11-22]]: Summary: hand-keyed (a key every 2.0 frames), 8.0 s, 243 keys, measured by script from the creator's open-source drop....
- [[animstudy-firemoveset-firebreath-animsaves-firebreath-2026-11-22]]: Summary: baked (a key on almost every frame), 3.017 s, 182 keys, measured by script from the creator's open-source drop....
- [[animstudy-flashsteps-afterimage1-2026-11-22]]: Summary: hand-keyed (a key every 3.0 frames), 0.5 s, 11 keys, measured by script from the creator's open-source drop....
- [[animstudy-flashsteps-afterimage2-2026-11-22]]: Summary: hand-keyed (a key every 2.0 frames), 0.5 s, 13 keys, measured by script from the creator's open-source drop....
- [[animstudy-generalemotes-animsaves-energetic-idle-2026-11-22]]: Summary: baked (a key on almost every frame), 1.667 s, 101 keys, measured by script from the creator's open-source drop....
- [[animstudy-generalemotes-animsaves-resolute-idle-2026-11-22]]: Summary: baked (a key on almost every frame), 2.0 s, 121 keys, measured by script from the creator's ope⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​