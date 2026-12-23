---
status: research
type: research
tags: [research, animation, physics-of-weight]
created: 2026-10-29
updated: 2026-12-07
team: Roblox animation
sources: 24
---

# Physics of weight for animators (pendulum, Froude, mass and settle)

Scope: the physical models behind "heavy and intentional" motion, turned into rules and conversion numbers an animator can use on your game R15 characters. This note does not repeat the principles, easing and walk-cycle advice in [[animation-weight-and-character]], [[animation-principles-for-games]] and [[animation-easing-curves-and-springs]]. It adds the maths behind them.

Evidence quality: the walking and scaling numbers come from the biomechanics literature, but several were read from search summaries, clinical or teaching pages, not from the original papers. Where a number is my own derivation, it is labelled as such. The Roblox stud-to-metre scale is an assumption (1 stud = 0.28 m; sources say about 0.28 to 0.3 m).

## Key rules (TL;DR)
- Walking is a pendulum vaulting over a stiff leg. The centre of mass (CoM) rises and falls once per step, so weight comes from how high the body is lifted at mid-step, not from the leg swing alone.
- Use the Froude number Fr = v^2 / (g l) to pick a walk speed for a given leg length l. A walk is Fr below about 1. The walk-to-run change is near Fr 0.5. At 16 studs/s the R15 is physically running (Fr about 2.65), so a "heavy walk" at that speed is not physically possible without a trick.
- Cycle time scales with the square root of leg length: T_cycle = 2.2 x sqrt(l/g) x Fr^(-1/4). A larger, heavier character at the same Fr has a longer cycle by sqrt(size ratio).
- Mass does not change a pendulum's period. Heavy cloth, capes and hair are slow because of damping and stiffness, not because of a longer period. Period depends only on length (and gravity).
- A heavier driven part takes longer to swing: for the same driving force and distance, swing time scales with the square root of mass. A 3x heavier weapon swings about 1.7x as long.
- For a spring, overshoot grows as damping ratio zeta falls. Zeta 0.6 gives about 9.5 percent overshoot; zeta 0.3 gives about 37 percent. Use zeta 0.55 to 0.7 for heavy-but-settled parts.
- For a fixed damping coefficient, settle time is proportional to mass. Doubling the mass of a swinging part roughly doubles its settle tail.
- Ground reaction shows weight at contact: the vertical force peaks above body weight after heel strike and dips below it at mid-stance. Make the hips drop into the contact and let the body rise over the foot.
- Use speed to set cycle time: 2 steps (one full cycle) take 2 x stride / speed seconds. Convert to frames at 30 fps before keying.
- Falling and pendulum swing speed depend on height only: v = sqrt(2 g h). A weapon tip that drops 1.5 studs reaches about 10.3 studs/s at the bottom, whatever its mass.

## Details

### 1. Inverted pendulum model of walking
In the inverted pendulum model the stance leg is a rigid rod pivoted on the ground. The CoM moves on an arc over the foot. Measured data show that the model is a good first approximation but overstates vertical motion.

- Tesio and colleagues measured 3D CoM paths in 18 adults on a treadmill. Total 3D CoM displacement ran from about 16 to 26 cm, and vertical displacement rose with speed ([Tesio et al., 2010](https://air.unimi.it/handle/2434/143140)).
- Extended models add centre-of-pressure shifts and a moving double-support pivot. Those additions reduce the predicted vertical excursion ([Movement and Sport Sciences, 2015](https://www.mov-sport-sciences.org/10.1051/sm/2013047)).
- A lowered pivot (below ground, to stand in for foot mechanics) also shrinks the predicted amplitude toward measured values ([HUMANOIDS 2010 paper](https://hal.archives-ouvertes.fr/hal-00518215)).
- Carpentier and colleagues argue that minimising vertical CoM displacement and the pendulum model imply different CoM shapes. Their compromise is a curtate cycloid whose parameters depend on height ([Carpentier et al., 2017](https://hal-univ-tlse3.archives-ouvertes.fr/hal-01377361)).

Practical reading: the pendulum tells you the shape and the speed-dependence of the bob. Keep the amplitude modest and trust the animation pass for the exact curve.

### 2. Vertical bob as a function of speed and leg length
For a stance leg of length l, with step length s (heel-to-heel of one step, not stride), the pendulum geometry gives the rise of the CoM over a step:

h = l - sqrt(l^2 - (s/2)^2)

This is the step-length relation Zijlstra and Hof use for inverted-pendulum walking ([scikit-digital-health, StepLengthModel2](https://scikit-digital-health.readthedocs.io/en/latest/ref/generated/skdh.gait.StepLengthModel2.html)). The same source notes leg length can be taken as about 0.53 x height when it is not measured. Values for the R15 worked example are below (section 9).

### 3. Ground reaction, contact and deceleration
- Vertical ground reaction force in normal walking has two peaks, one after heel contact (weight loading) and one before toe-off (push-off). Both exceed body weight. The dip between them, at mid-stance, falls below body weight. The dip occurs as the CoM rises over the stance foot ([vertical GRF summary, ISB and PubMed search results](https://pubmed.ncbi.nlm.nih.gov/26549482/)).
- Vertical acceleration of the CoM follows a_z = g (F / W - 1), where F is ground force and W is body weight. A peak of 1.2 W at contact gives an upward acceleration of 0.2 g (about 7 studs/s^2 in Roblox units). Below-W mid-stance gives downward acceleration.
- A short impact transient can ride on the weight-loading upslope within the first 0.05 s after heel strike. Its size depends on footwear, so on a stylised character treat it as a visual cue, not a value to copy ([heel strike transient, search summary](https://media.isbweb.org/images/conf/2005/abstracts/0352.pdf)).
- Deceleration of the body is mostly horizontal braking after heel contact, then horizontal push. The vertical dip is what reads as "sinking into the step".
- Race walking has no mid-stance dip, because of its straight-knee rule ([race-walk note in the same search](https://pubmed.ncbi.nlm.nih.gov/26549482/)). Do not use race-walk timing for a heavy knight.

Animator rule: the weight cue is the moment of contact. Hold the contact pose, drop the hips to the mid-stance low point, then rise over the foot. The speed-up on the rise is what sells mass.

### 4. Pendulum timing of swinging limbs and capes
A simple pendulum has period T = 2 pi sqrt(L/g), valid for small swings. A limb or cape is a physical pendulum with T = 2 pi sqrt(I / (m g d)), where I is the moment of inertia about the pivot and d is the distance from pivot to CoM ([Lumen Learning, pendulums](https://courses.lumenlearning.com/suny-osuniversityphysics/chapter/15-4-pendulums/); [Varsity Tutors, physical pendulum](https://www.varsitytutors.com/practice/subjects/ap-physics-c-mechanics/quiz/simple-and-physical-pendulums)).

- A uniform rod pivoted at one end has T = 2 pi sqrt(2L / 3g), about 0.82 times the simple-pendulum period of the same length.
- The small-angle formula is accurate to about 6 degrees. The correction is T = T0 (1 + theta0^2 / 16 + ...). At 20 degrees the period is about 0.8 percent longer, which is negligible for animation ([UT Austin, simple pendulum](https://farside.ph.utexas.edu/teaching/315/Waveshtml/node7.html)).
- Mass cancels out of the period. A heavy cape and a light cape of the same length have the same free period. Heaviness shows up in damping (how fast swing dies), in lag behind the body, and in amplitude under acceleration.
- Cape estimate (assumption: effective length about 2.0 studs from shoulder to hem): T = 2 pi sqrt(2.0 / 35.04) = 1.50 s per full swing. Use this as the natural period and key the heavy-cape settle at 1.5 s or more.
- Arm estimate (assumption: about 2.0 studs, pivot at shoulder, uniform rod): T = 2 pi sqrt(2L / 3g) = 1.23 s. A walking arm swing (one full swing per stride) is roughly 0.9 to 1.0 s at comfort speed, so the arm is a little stiffer than a free pendulum. Muscle drives it.
- The simple pendulum alone does not predict cadence. A free-swinging leg is a half-period of about 0.88 s (step) for the R15 leg, which is only about 1.1 steps/s. Real walking cadence is about 1.8 to 2.2 steps/s, because the stance phase and muscle work set the rhythm. Use the pendulum for swing shape and arm lag, not for cadence.

### 5. Scaling laws: why bigger characters look slower
Two different predictions compete.

- Dynamic similarity (Froude). Alexander and Jayes proposed that similar animals at equal Froude numbers, Fr = v^2 / (g l), move in dynamically similar ways ([search summary of Alexander, 1976; Alexander and Jayes, 1983](https://www.sfu.ca/locomotionlab/assets/dynsimwalk1997.pdf)). For walking, Fr 1 is often given as the upper limit for pendulum-like gait. Usherwood (2005) argued the maximum is at Fr 1, but limits on swing-leg frequency pull the walk-run transition to near Fr 0.5 ([search summary](https://pmc.ncbi.nlm.nih.gov/articles/PMC1617162)).
- Hill's muscle scaling (1950). Geometrically similar animals should run at the same speed regardless of size. Experiments do not support this well. Frog jump distance scales closer to mass^0.2, and the muscle exponent is nearer -0.1 than Hill's -0.33 ([search summaries of scaling studies, jexbio](https://cob.silverchair.com/jeb/article-pdf/203/12/1937/3287075/jexbio_203_12_1937.pdf)).

Test against humans. Donelan and Kram (1997) tested dynamic similarity by changing gravity so Fr stayed the same. Duty factor stayed about the same, but relative stride length differed by as much as 67 percent. The strict hypothesis was rejected for walking ([Donelan and Kram, Journal of Experimental Biology](https://www.sfu.ca/locomotionlab/assets/dynsimwalk1997.pdf)). The walk-run transition in reduced gravity happened at lower absolute speeds but at about the same Fr ([Donelan and Kram, reduced gravity](https://cob.silverchair.com/jeb/article/200/4/821/7425/Effect-of-reduced-gravity-on-the-preferred-walk)).

What this means for a game: Fr is a good guide for choosing speed and cadence, not a law. Under dynamic similarity the scaling rules are:
- At fixed Fr, speed in studs/s scales with sqrt(leg length). A character 2x as tall covers 1.41x the distance per second.
- At fixed Fr, cycle time scales with sqrt(leg length). The same character takes 1.41x as long per cycle. That is why a giant reads as slow, even at a higher ground speed.
- Stride frequency under dynamic similarity scales as mass^(-1/6), which is about L^(-1/2) with mass proportional to L^3. This matches the pendulum (frequency proportional to sqrt(g / l)). A larger stylised body should cycle more slowly by the square root of its size ratio ([search summary, dynamic similarity](https://cob.silverchair.com/jeb/article-pdf/203/12/1937/3287075/jexbio_203_12_1937.pdf)).

### 6. Mass in anticipation, overshoot and settle
Use a damped mass-spring model for any part that is driven and then released (a shield, a banner, a sword tip, a cape hem):

m x'' + b x' + k x = 0, with omega = sqrt(k / m) and zeta = b / (2 sqrt(k m)).

- Overshoot (fraction of the step) for under-damped motion: OS = exp(-pi zeta / sqrt(1 - zeta^2)).
  - zeta 0.9: about 0.2 percent
  - zeta 0.7: about 4.6 percent
  - zeta 0.6: about 9.5 percent
  - zeta 0.5: about 16 percent
  - zeta 0.3: about 37 percent
- Settle time to within 2 percent: t_s is about 4 / (zeta omega). For a fixed damping coefficient b, this becomes t_s = 8m / b, so settle time grows in proportion to mass.
- Heavier means lower omega (for fixed k) and lower zeta (for fixed b). So heavier parts both overshoot more and take longer to settle. Search summaries disagree on this. The Android SwipeMode docs say a larger mass overshoots more and settles longer ([Android SwipeMode reference](https://developer.android.com/reference/kotlin/androidx/constraintlayout/compose/S⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​