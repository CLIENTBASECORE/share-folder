---
status: research
type: research
tags: [research, animation, review-metrics]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 22
---

# Judging animation quality without watching it: review practice, metrics and scoring

Scope: how the AI assistant (which only sees still images, numbers and Studio tool output) can judge a walk, run or unit animation for your game. Covers review practice, joint-data metrics (foot skate, smoothness, pops, loop seams, symmetry, bob, cadence, Froude), contact-sheet and silhouette rendering from Blender, frame-difference statistics, comparison with references, the published research behind those metrics, and a scoring rubric with thresholds.

Companion notes, linked and not repeated: [[animation-testing-and-iteration]] (in-game debugging, the dummy protocol, and the first foot-slide and bob numbers), [[animation-pose-design-and-silhouette]] (the black-fill, thumbnail and mirror tests). Walk and run foundations are in [[animation-walk-run-cycles]]. Roblox default-animation numbers are in [[animation-roblox-default-animations-analysis]] and [[animation-default-r15-keyframe-data]].

Confidence labels: **[lit]** = found in a published paper or a reputable technical page (searched in this session, abstract or snippet level only; full texts were not opened). **[practice]** = practitioner convention. **[heuristic]** = my proposal, not validated. **[memory]** = formula or number I know but did not re-verify this session. **[est]** = estimate.

## Key rules (TL;DR)

- The assistant cannot judge motion by watching. Turn every review question into one of three channels: a still (contact sheet, silhouette strip, onion-skin frame), a number (joint or foot data), or a Studio console line. If a question has no channel, rewrite it until it does.
- Measure foot skate on planted frames only: a foot is planted when it is low and slow. Report the skate ratio (share of contact frames where the foot still moves) and skate distance per contact, in studs.
- Judge smoothness only against a reference clip or a baseline of your own approved clips. SPARC and LDLJ-V are the two smoothness measures the literature calls valid, and both need velocity as input. Never read an absolute smoothness number as "good".
- Check the loop seam twice: pose gap (last frame to first frame) and velocity gap, both compared with the median per-frame step, not with zero.
- Detect pops as spikes in the second difference of each joint angle, scaled by a robust spread. A pop is a spike that the neighbouring frames do not share.
- Use the symmetry index (SI) on left-right pairs: step length, contact time, bob peak. Under 5 percent is a good walk; over 10 percent is a visible limp or a rig or keyframe error.
- Check Froude consistency: the root speed should match what leg length and gravity predict. Fr = v^2 / (g * l). Walking usually sits well below Fr 0.5; the walk-to-run transition is near 0.5.
- Score a walk or run with a fixed rubric (section 8). Any red on planted skate or loop seam caps the overall grade at yellow, whatever the other scores.
- Use black-fill and flat-colour contact sheets for pose readability. Use the frame-difference statistics only to flag where to look, not as a quality grade.
- Keep one approved reference clip per gait type on the same rig. Compare curves, not single frames.
- Log every metric result with the clip version, the thresholds used and the reference file. A number without its thresholds cannot be compared later.

## Details

### 1. How professionals review animation

- **Dailies are a working session, not a grade.** A CG Wire article on dailies lists the common failures: generic notes that give the artist nothing new, supervisors reconstructing shot history from memory, and notes scattered across chats and spreadsheets. It reports that reviews which sharpen notes tend to store them per shot. **[practice]** ([CG Wire, Animation Dailies Best Practices](https://blog.cg-wire.com/manage-dailies))
- **Record the review.** The Academy Software Foundation user-story page for annotations suggests recording the review title, time, attendees, and storing the supervisor notes and annotations against each media item, so an artist can return to them. The playlist should be dynamic so items can be added mid-review. **[practice]** ([ASWF, Annotations and Notes User Stories](https://lf-aswf.atlassian.net/wiki/x/vSis))
- **No standard rubric exists for production animation.** The closest public rubric I found is a student evaluation form (MBIT Art Standard 1000) that scores content, principles, technique, software use and work habits on a 4-point scale. It is not built for dailies. **[lit, weak]** ([MBIT ART Standard 1000 Animation Rubric](https://www.mbit.org/cms/lib/PA03000116/Centricity/Domain/39/ART Standard 1000 Animation Rubric.pdf))
- **Show work early and watch reactions.** A Blender course page recommends showing animation early and watching audience reaction to see whether intent comes through. For this project that means playtester notes (see [[animation-testing-and-iteration]] section 8). **[practice]** ([Lynda, Importance of feedback, Blender course](https://origin-www.lynda.com/Blender-tutorials/importance-feedback/421798/455464-4.html))

**Implication:** the review checklist below is a proposal assembled from these pieces. It is a per-clip, per-metric checklist with fixed thresholds, not a copy of an industry standard. Verdict format for each clip: version, pass or fail per check, numbers, one sentence on the worst check.

### 2. What the assistant can and cannot judge

| Question | Channel | Works? |
|---|---|---|
| Is the pose readable (silhouette)? | Black-fill still or contact sheet | Yes, judged from images |
| Do arms or legs overlap the torso? | Top-down still, silhouette strip | Yes |
| Which frame has a pop? | Joint-angle second-difference table | Yes, from numbers |
| Does the foot slide? | Planted-foot speed from exported or sampled positions | Yes, from numbers |
| Is the loop seam smooth? | Seam pose and velocity gap | Yes, from numbers |
| Does it look heavy or floaty? | Settle frames, impact-to-stop time, ease length | Partly (proxies only) |
| Does it feel good to play? | Playtester 1 to 5 scores and notes | Needs humans |
| Does the motion read at phone size? | Thumbnail or 32 by 32 still of the silhouette | Yes, as a still |

Rule: the assistant can answer "is this measurable" and "which frame to look at". The human decides "does it feel right". Put the feel question to the playtester and use numbers to explain a complaint, not to replace it.

### 3. Metrics from joint data

Notation: positions p_f(t) for foot f, root position r(t), joint angles theta_j(t), frame step dt (seconds), t = 0..N-1. Use a fixed frame rate (Roblox timelines are 30 fps, see [[animation-testing-and-iteration]]). Sample at the rate of the timeline, or the Heartbeat rate you can justify, and keep it constant.

#### 3.1 Contact detection (planted feet)

- **Velocity and height rule [lit + memory]:** a foot is in contact at frame t when its height h(t) is below h_thr AND its horizontal speed v_h(t) is below v_contact.
  - v_h(t) = || xz(t+1) - xz(t-1) || / (2 dt) (central difference).
- **Foot velocity method [lit]:** O'Connor et al. (2007) find heel strike and toe-off from local extrema of the vertical velocity of the heel-toe midpoint. Useful when only one marker is available.
- **Fixed-threshold method [lit]:** Ghoussayni's sagittal heel and toe velocity method. A 2021 study of 16 children with bilateral spastic cerebral palsy reported that a fixed 0.5 m/s threshold was valid against ground reaction forces, and that foot strike was detected better than toe-off. It is the most-cited simple baseline. A 2025 benchmark of seven kinematic methods on 4363 gait cycles reported the Zeni method as most accurate among kinematic methods, and other methods showed systematic bias or needed dataset-specific tuning.
- **Sensitivity [lit]:** results depend on filter cutoff and threshold. Report the thresholds with every number.
- **Roblox note [heuristic]:** there is no ground-truth force plate in Roblox. Use the rig's own foot parts: LeftFoot and RightFoot exist in the R15 rig. Calibrate h_thr and v_contact on a clip you have judged visually as clean, then freeze them.

#### 3.2 Foot skate

- **Skate ratio [lit, several conventions]:** share of contact frames in which a foot moves faster than a velocity tolerance:
  skate_ratio = count(c(t) AND v_h(t) > v_skate) / count(c(t))
  Published conventions vary a lot:
  - Karunratanakul et al. (2023) convention as cited in a 2026 paper: velocity tolerance 0.025 and contact height 0.05, scored 0 to 1 where higher is better (units not stated in the snippet; likely normalised).
  - A motion-prior paper: skating when both heels move faster than 10 cm/s while below 10 cm height.
  - A robotics retargeting paper: height 0.0025 m and horizontal velocity 0.30 m/s.
  - UniMate, a skeleton-agnostic model: thresholds scale with the skeleton (5 cm and 2.5 cm at human scale); base skating ratio 0.107, reduced to 0.023 by a foot-locking post-process.
  - Survey note: there is no standard foot-skate metric; scores are not comparable across papers unless thresholds match.
- **Skate distance [heuristic]:** for each contact segment S, D_skate(S) = sum over t in S of v_h(t) * dt. Report the mean and max per segment, in studs.
- **Height-weighted sliding [lit]:** one paper weights horizontal foot velocity by a height-dependent term and reports cm per frame summed over frames. Use it when you want low-foot slides to count more than lifted-foot motion.
- **Roblox calibration [heuristic]:** Roblox's stud is commonly described as about 0.28 m **[memory, verify]**, which makes a 0.1 m threshold about 0.36 studs. Rather than converting, calibrate directly: measure skate on a known-good clip and set thresholds at a fixed fraction of that clip's stride length.

#### 3.3 Smoothness (SPARC and LDLJ-V)

- **Which measures are valid [lit]:** Balasubramanian et al. (2015, Journal of NeuroEngineering and Rehabilitation) reported that among commonly used measures, only SPARC and LDLJ-V had the properties of valid, consistent and reliable measures. A 2021 IMU follow-up found both are valid only when computed from velocity.
- **Disagreement [lit]:** in a 32-person pointing study, LDLJ, NARJ and N0C rated backward movements as smoother while SPARC rated them the opposite way. A 2023 upper-limb study found SPARC had the lowest inter- and intra-subject coefficient of variation, while LDLJ, NARJ and N0C correlated with movement time. Gulde and Hermsdorfer (2018) found all four metrics (velocity peaks per metre, SPARC, speed metric, LDLJ) separated elderly from young participants on a tea-making task. **Do not use smoothness metrics as the only grade.**
- **Segmentation [lit]:** for rhythmic movement, whole-signal, per-cycle and sub-cycle analyses can give very different values. For a walk cycle, always analyse whole cycles of the same clip length, and state the length.
- **LDLJ-V [memory]:**
  LDLJ-V = -ln( (T^3 / v_peak^2) * integral over t of (d^2 v / dt^2)^2 dt )
  where T is the movement duration and v_peak the peak speed of the velocity profile. The dimensionless-jerk version (Hogan and Sternad) uses displacement and an amplitude A instead of v_peak.
- **SPARC [memory + lit]:** take the magnitude spectrum V of the velocity, normalise it to its peak, cut it at an adaptive frequency fc (the last frequency where the normalised spectrum stays above an amplitude threshold, often 0.05, with a 10 to 20 Hz cap), and compute the arc length of the spectrum curve. SPARC is the negative of that arc length. A discrete implementation is in the Python block in section 9. Use the reference's published implementation for final numbers.
- **Practical use [heuristic]:** report SPARC and LDLJ-V as ratios to the approved reference clip on the same rig (e.g. candidate / r⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​