---
status: research
type: research
tags: [research, animation, crowds]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 27
---

# Animating many NPC units in Roblox (swarms, armies, LOD)

Related: [[animation-weight-and-character]], [[performance-budget]].

## Key rules (TL;DR)
- Do not put a full Humanoid on every swarm unit. Multiple DevForum reports say removing Humanoids from 100+ unit systems gave a large gain. Treat this as anecdotal, but it matches Roblox's own guidance that AnimationController is the Humanoid stand-in for non-player models.
- AnimationController.LoadAnimation is deprecated. Put an Animator as a child of the AnimationController and call Animator:LoadAnimation(). The Animator must be under a Workspace-parented model before loading, and must be created on the server for server-driven animation to replicate.
- Each Animator:LoadAnimation() call makes a new AnimationTrack. Load each animation once per unit at spawn (or once per template) and reuse tracks. Duplicate loads cost CPU and memory.
- Watch the 256-track limit per Animator (error "AnimationTrack limit of 256 tracks for one Animator exceeded"). Forum threads trace it to tracks piling up, usually from loops that keep loading, not from playing many tracks.
- Keep PreferLodEnabled at its default (true) for swarm units so the engine can throttle remote characters by distance, screen coverage and frame budget. Set it to false only for a few important units (for example a giant or a hero).
- Check Animator.EvaluationThrottled before layering procedural offsets on top of an animation, or they will fight a reused pose.
- For a fixed top-down camera, the cheapest LOD is camera distance: animate units near the play area or on screen at full rate, freeze or stop animating far-off units, and hold the last pose.
- Skip per-unit Heartbeat loops. Drive all procedural bob/sway from one client-side loop that iterates a table of units.
- Cosmetic swarm animation should run on each client (visual only), with the server sending compact state (position, action, spawn/death events). Do not replicate per-frame CFrames for hundreds of parts.
- Stop animating and tween or disable parts of a dying unit rather than keeping a full death clip running on every corpse.
- Profile with the MicroProfiler and ServerStats (Total Data KB/s) before and after each change. The forum rule of thumb is that if Total Data KB/s is above ~100 you likely need to optimize.

## Details

### AnimationController vs Humanoid
- Roblox's official AnimationController reference describes it as an object that lets animations load onto a character or model in place of a Humanoid. The docs show the standard pattern: remove the Humanoid, add an AnimationController, add an Animator, load an Animation, play the track ([AnimationController reference](https://create.roblox.com/docs/reference/engine/classes/AnimationController)).
- The class's LoadAnimation method is deprecated. The current route is Animator:LoadAnimation() on an Animator created in Studio or by script ([AnimationController.LoadAnimation](https://create.roblox.com/docs/reference/engine/classes/AnimationController/LoadAnimation); [Animator reference](https://create.roblox.com/docs/reference/engine/classes/Animator.md)).
- Roblox's update notes say that a rig containing both a Humanoid and an AnimationController may stop playing animations. Choose one per rig ([Animation Updates](https://devforum.roblox.com/t/animation-updates/26323)).
- Performance: no official benchmark compares the two. Community evidence:
  - A 400 NPC custom system (no Humanoid, no BaseParts for logic, AnimationController + Animator) reported about 40-50 fps ([400 Custom NPCs with Animations](https://devforum.roblox.com/t/400-custom-npcs-with-animations/4780557)). Self-reported.
  - Humanoids run per-state checks every frame; with all states enabled, each frame does extra work per Humanoid. The suggested mitigation is Humanoid:SetStateEnabled(Enum.HumanoidStateType.X, false) ([How to Optimize Humanoids](https://devforum.roblox.com/t/how-to-optimize-humanoids/389801)).
  - Disabling states still left one developer with server problems at 50+ enemies, mainly from many Humanoids all moving to the player ([Optimizing 50+ Humanoids](https://devforum.roblox.com/t/optimizing-50-humanoids/3253638)). Conclusion: state-disabling helps but is not a full fix at scale.
  - A tower-defense thread reports a large performance gain after replacing Humanoids with attributes and AnimationControllers ([Humanoid/Enemy Optimisation](https://devforum.roblox.com/t/humanoidenemy-optimisation/4804990)).
- Movement is the other half of the Humanoid cost. A tower-defense devlog says that moving without Humanoid.MoveTo (waypoint tweens, CanCollide off) was simpler and faster ([Tower Defense Enemy System](https://devforum.roblox.com/t/tower-defense-enemy-system/2667346/9)).

### Rigs without a Humanoid
- Official docs: the Animation Editor works on non-human rigs as long as all moving parts connect with Motor6D objects. A temporary Humanoid can be used while editing and removed afterward ([Roblox Creator Docs, Animation](https://github.com/Roblox/creator-docs/blob/main/content/en-us/animation/index.md); [Animating a custom character](https://devforum.roblox.com/t/animating-a-custom-character/528703)).
- Forum notes: an AnimationController still needs Motor6Ds to drive parts; default R15 animations only apply when part names and RigType match, so custom animations are usually needed for animals and giants ([How do you create animation rigs](https://devforum.roblox.com/t/how-do-you-create-animation-rigs/406039)). One older thread says a non-Humanoid model may still need Humanoid-named parts (RightArm, LeftArm). Verify before relying on it ([How to animate custom models](https://devforum.roblox.com/t/how-to-animate-custom-models/227446)).
- Scripted Motor6D posing is possible (tween C0/C1 or set Transform). Low-confidence sources only.

### Simple procedural animation (swarm bob and sway)
- Sine-driven bone or part motion is cheap per unit when driven by one client loop. A DevForum sails system updated bone CFrames with several sine waves and reported about 0.03 ms per frame for about 20 sails. Self-reported ([Roblox Dynamic Animated Sails](https://devforum.roblox.com/t/roblox-dynamic-animated-sails/3056059)).
- A fluid-animation reviewer warned that per-frame CFrame updates from the server add large replication and CPU cost. Move visuals to the client and use deltaTime, not while-true loops ([Fluid Animation](https://devforum.roblox.com/t/fluid-animation/1081903/14)).
- Bobbing blobs: lag appeared once many were visualized on the server. The fix was client-side tweens, with a remote fired on creation ([Bobbing effect on part](https://devforum.roblox.com/t/bobbing-effect-on-part/418644)).
- Tween duration for walking between points: distance / WalkSpeed, per a DevForum answer (thread from the Tower Defense Enemy Movement topic, URL https://devforum.roblox.com/t/tower-defense-enemy-movement/1930853, not directly opened).

### Instancing and batching
- Standard instancing: meshes with the same MeshId are instanced and draw in one call, per older DevForum threads. These predate the current animation systems, so verify.
- EditableMesh batching APIs and parallel queries were released recently. One commenter reported 10k animated grass blades at about 110 fps, up from about 65 fps. Anecdotal ([EditableMesh Batching APIs](https://devforum.roblox.com/t/full-release-editablemesh-batching-apis-parallel-queries/4779401)).
- EditableMesh vertex animation can cause frame spikes: a developer traced 40-70 ms in transcodeVerticesAndCalculateBounds on PC ([EditableMeshes cause extreme FPS drop](https://devforum.roblox.com/t/editablemeshes-cause-extreme-fps-drop-on-pc/3904168)). Avoid per-frame EditableMesh updates for swarms unless tested.
- BulkMoveTo: a 200+ unit RTS post reported about 70% higher FPS when moving 1000 HumanoidRootParts on the client via BulkMoveTo. The author called it not a serious benchmark ([RTS with 200+ units](https://devforum.roblox.com/t/how-we-are-developing-an-rts-game-with-good-performance-for-more-than-200-units/3281168/8)).

### Level of detail for animation
- Animator.PreferLodEnabled (default true): the engine may reduce evaluation frequency for remote characters based on distance, screen coverage and frame budget. Disabling it forces full-fidelity animation; doing that for many Animators at once can hurt performance ([Animator reference](https://create.roblox.com/docs/reference/engine/classes/Animator.md)).
- Workspace.ClientAnimatorThrottlingMode (enum ClientAnimatorThrottlingMode: Default 0, Disabled 1, Enabled 2) can override the per-Animator setting ([ClientAnimatorThrottlingMode](https://create.roblox.com/docs/en-us/reference/engine/enums/ClientAnimatorThrottlingMode.md)).
- Animator.EvaluationThrottled (read-only): true when the pose was reused from the previous frame. Check it before applying procedural offsets.
- A third-party site says throttling becomes always-on in April 2026. Unverified; check the official DevForum announcement.
- General crowd LOD (not Roblox-specific): one guide suggests evaluating distant characters every 2nd, 4th or 8th frame at 10-30 m, 30-60 m and 60 m+, holding the last pose between updates; beyond ~30 m use simpler skeletons (about 20-25 bones instead of 65-80) ([Animation LOD Systems](https://mocaponline.com/blogs/mocap-news/animation-lod-performance-guide); [Open World Game Animation](https://mocaponline.com/blogs/mocap-news/open-world-game-animation-guide)). These are blog numbers, not standards.
- Practical approach for your game: units within the visible arena animate at full rate; units beyond a camera-distance band animate every Nth frame or are frozen; giants and heroes keep PreferLodEnabled = false.

### Server vs client animation for armies
- Animations on a player's character replicate from the client. Other Animators must load and start animations on the server, and the Animator must be created on the server to replicate ([Animator reference](https://create.roblox.com/docs/reference/engine/classes/Animator.md)).
- A LocalScript-started animation is seen only on that client ([Client Replication on NPCs](https://devforum.roblox.com/t/client-replication-on-npcs/3139576)). This is fine for cosmetic swarm animation, but the server must not depend on it.
- Forum pattern for big armies: server holds simple state tables (position, target, health, action) and sends batches every 10-20 heartbeats; clients build and animate models locally. One thread claims about 500 enemies with no visible cost. Clients can tamper with remote data, so the server validates ([Humanoid/Enemy Optimisation](https://devforum.roblox.com/t/humanoidenemy-optimisation/4804990)).
- Network ownership: a DevForum answer suggests creating NPCs on the server, giving ownership to a client, and letting that client tween them so movement replicates back. Keep the server authoritative for combat outcomes. The Bandwidth Art guide covers bandwidth monitoring, not ownership specifically.
- Parallel Luau: Actors run on separate threads; scripts in one Actor run serially. Multiple Actors are needed for parallelism. Check the thread-safety table before using Animator calls in parallel code; not confirmed here ([Parallel Luau](https://create.roblox.com/docs/en-us/scripting/multithreading); [Parallel Luau NPCs](https://devforum.roblox.com/t/parallel-luau-npcs/3812177)).
- Compressed data: use the buffer library for swarm updates instead of many RemoteEvent tables ([RTS 200+ units](https://devforum.roblox.com/t/how-we-are-developing-an-rts-game-with-good-performance-for-more-than-200-units/3281168/8)).
- Built-in replication cannot exclude properties or instances. Plan server-only data separately ([Enable developers to disable built-in replication](https://devforum.roblox.com/t/enable-developers-to-disable-built-in-re⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​