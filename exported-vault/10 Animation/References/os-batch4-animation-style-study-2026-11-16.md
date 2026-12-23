---
type: research
status: research
tags: [animation, style, snappy, floaty, twitch, eclipse, study]
created: 2026-11-16
updated: 2026-12-07
sources: 1
---

# Open-source batch 4: "fast, floaty, twitchy" limb motion in numbers (2026-11-16)

**Summary.** The creator wants the limb style of these files recreated: "fast, floaty, but also potentially twitchy". Every KeyframeSequence in the 34 files was extracted with `animref.py rbx` (all except `slash os`, whose sequence name has a colon). Each clip was sampled at 60 fps and scored with `tools/animref/anim_style.py`. The scored set is **18 attack or move clips from 14 files**. Duplicate copies were dropped (GYUTARO USER_2 = USER, Quakeue Untitled = whitebeard). Cutscene holds, poses and emotes are scored separately. The gold kick refs are the baseline. Revised after a research-critic pass (REVISE, 2026-11-16).

What the numbers say:

- **Floaty:** 12 of 18 clips drift (moving, but under 20% of peak speed) on 17% of frames or more, median 0.21. GutsSlam drifts 0.12. True holds are under 20% in 13 of 18.
- **Fast:** 14 of 18 clips peak at 20 °/frame or more.
- **Twitchy:** 10 of 18 clips reverse a limb's direction 5 or more times a second. There are two distinct kinds (below).

Evidence is in `anim` (`anim_style.md`, `anim_style.json`, per-clip `keys.json`). The baseline is `research/inbox/anim-sword-kick-refs/study/anim_style.md`.


## How it was measured (motion, not keys)

- Eclipse bakes every half frame (120 keys a second), so key counts and easing names say nothing about style.
- **Snap** = body speed p95 / p50 over moving frames.
- **Drift** = share of moving frames slower than 20% of the clip's p95.
- **Hold** = share of frames under 0.79 °/frame.
- **Root y** (corrected 2026-11-16) = range along the RootJoint's y axis, which is the body's **forward** axis, not height. So this column is forward travel in studs. Example: Spear's 14 studs is forward travel; its vertical range is only 0.59 studs ([[fine-detail-animation-study-2026-11-16]]). **Bob** (corrected 2026-11-16) = how often the root's **height** (z axis) crosses its 31-frame moving average, in Hz, counting only swings past a 0.01 stud dead band. Before the fix it was counted on the forward axis, so the old bob numbers (Tornado 4.9, Blood Rampage 5.4) were forward jiggle, not bob. **Root height** = the root's height range in studs.
- **Reversals per second** = a limb's angular velocity turns more than 90° between frames while both frames move faster than 1.5 °/frame.
- Definitions are in the `anim_style.py` docstring.

## Which clips count (decided before reading the style numbers)

A clip is scored as attack style unless one of these applies:

- it is a cutscene or transform hold with hold share ≥ 0.5 (Reze, Katana Guy, Jin Woo, Mami, Tanjiro awakening, samurai_rwk, stuff 3/4);
- it is a hit reaction (GYUTARO VICTIM);
- it is an emote (Take The L);
- it is under 0.5 s (Sickles Spawn);
- it is camera-led with peak under 5 °/frame (rageanimation 3, Katana Man "Animation");
- it is a duplicate (USER_2, Quakeue Untitled).

Zman (hold 0.58) is excluded by the hold rule, even though it is attack-shaped (peak 51, 8.9 reversals/s).

**Sensitivity check (20 clips, adding Zman and VICTIM back):**

- drift ≥ 0.17: 12 of 20;
- hold under 0.2: 13 of 20;
- peak ≥ 20 °/f: 16 of 20;
- reversals ≥ 5/s: 12 of 20.

The conclusions do not change.

## Results: 18 attack and move clips (`anim_style.json`)

| Clip (file) | Snap | Peak °/f | Drift | Hold | Root fwd travel | Root height | Bob Hz (height) | Reversals/s |
|---|---|---|---|---|---|---|---|---|
| Spear OS | 4.9 | 56 | **0.41** | 0.18 | 14.1 | 0.59 | 1.1 | 11.2 |
| zmanMove Zman_3 | 3.7 | 24 | **0.37** | 0.11 | 5.7 | 1.77 | 1.57 | 3.6 |
| gyutaro Tornado | 4.2 | 39 | **0.36** | 0.12 | 0.4 | 1.15 | 0.44 | **39.1** |
| mgarou Finisher | 4.1 | 24 | **0.34** | 0.24 | 0.8 | 1.98 | 1.0 | 2.5 |
| GYUTARO USER | 3.0 | 22 | 0.30 | 0.03 | 5.7 | 1.78 | 1.8 | 5.3 |
| Sukuna ANIM | 3.8 | 25 | 0.27 | 0.37 | 0 | 0.14 | 0.0 | 1.2 |
| 10 minutes Slash | 2.1 | 14 | 0.24 | 0.01 | 3.7 | 1.09 | 3.4 | 15.2 |
| Frieren ANIM | 2.8 | 22 | 0.23 | 0.10 | 1.4 | 2.16 | 0.68 | 2.5 |
| samurai (cutscene file) | 2.5 | 63 | 0.22 | 0.17 | 19.2 | 6.3 | 2.43 | 10.4 |
| kaminari | 2.5 | 36 | 0.20 | 0.08 | 1.3 | 17.1 | 1.11 | 2.4 |
| gyutaro Blood Rampage | 1.9 | 45 | 0.19 | 0.01 | 1.0 | 0.54 | 0.18 | **34.6** |
| gyutaro Bloody Kick | 2.7 | 35 | 0.19 | 0.15 | 1.0 | 0.3 | 1.54 | 7.8 |
| samurai_r (same file) | 2.3 | 63 | 0.17 | 0.01 | 18.4 | 2.34 | 1.63 | 14.2 |
| gyutaro Cross Slash | 3.4 | 19 | 0.13 | 0.33 | 1.5 | 1.02 | 0.97 | 1.0 |
| fire sword Sword_thing_1 | 2.8 | 20 | 0.13 | 0.28 | 0.7 | 0.95 | 1.26 | 0.3 |
| sky jump | 2.0 | 14 | 0.13 | 0.01 | 4.0 | 7.48 | 1.38 | 13.0 |
| Ground_POUND | 1.9 | 19 | 0.11 | 0.25 | 0.3 | 17.31 | 0.64 | 0.7 |
| Quake (whitebeard) | 3.1 | 49 | 0.06 | 0.06 | 7.3 | 15.39 | 0.57 | 5.8 |
| *Baseline: GutsSlam* | 2.5 | 37 | 0.12 | 0.01 | 0.5 | 4.03 | 1.4 | 5.3 |
| *Baseline: WomboCombo* | 2.8 | 55 | 0.24 | 0.02 | 1.6 | 1.66 | 2.47 | 6.4 |
| *Baseline: 360 Slash* | 2.1 | 22 | 0.05 | 0.44 | 1.4 | 2.16 | 0.67 | 1.8 |

**Spread (p25 / p50 / p75 over the 18):**

| Measure | p25 | p50 | p75 |
|---|---|---|---|
| Drift | 0.14 | 0.21 | 0.29 |
| Hold | 0.04 | 0.11 | 0.23 |
| Snap | 2.3 | 2.8 | 3.6 |
| Reversals/s | 2.4 | 5.5 | 12.5 |
| Bob Hz (height) | 0.65 | 1.1 | 1.56 |
| Root height range (studs) | 0.97 | 1.78 | 5.31 |
| Root forward travel (studs; was "Root y") | 0.9 | 1.4 | 5.7 |

Not scored as attack style: Reze transform (hold 99.6%), Katana Guy (79%), Jin Woo (88%), Mami rifle (56–57%), Tanjiro awakening (75%), stuff sequences 3 and 4 (55–69%, forward travel 56–68 studs), Zman (58%), samurai_rwk (72%), rageanimation 3 (peak 3 °/f, camera-led), Take The L (emote), Sickles Spawn (0.47 s).

## The three ingredients

### Floaty: drift instead of holds
- **Drift.** 12 of 18 clips drift on 17% or more of frames. Outside: samurai_r 0.17 (borderline), Ground_POUND, Quake, Cross Slash, fire sword, sky jump.
- **Holds.** 13 of 18 hold under 20%. Outside: Ground_POUND, Sukuna, Cross Slash, mgarou, fire sword.
- **->evidence +1** for the "moving hold" in [[snappy-animation-method]]. These files stretch it beyond the contact to most of the clip.
- **Reference recipe.** It holds in 10 of 14 files, so it is general in this batch. It still needs the creator's yes before it becomes a gate.
- **Root travel (corrected 2026-11-16: forward travel, not height).** Only 8 of 18 move the root 3 studs or more forward: lunge and travel moves (Spear 14, samurai 18–19, Quake 7.3, GYUTARO 5.7, Zman_3 5.7, sky jump 4.0, 10 minutes 3.7). In the other 10 the float is in the limbs, not in root travel. Vertical root range is small in every clip ([[fine-detail-animation-study-2026-11-16]]).

### Fast
- 14 of 18 peak at 20 °/frame or more. Outside: 10 minutes 14, Ground_POUND 19, Cross Slash 19, sky jump 14.
- **->evidence +1** for ANIM-43 (big strikes peak at 25 °/frame or more: Spear 56, samurai 63, Quake 49).

### Twitchy: two kinds, and most clips are neither
10 of 18 clips reverse 5 or more times a second.

Gap = frames between reversals; swing = degrees of limb rotation between them; medians (`anim/twitch_kinds.json`, from `tools/animref/batch4_cards.py`, same reversal test as `anim_style.py`):

| Kind | Clip | Arm R gap / swing | Leg R gap / swing | Leg L gap / swing | 1-frame gaps | Bob |
|---|---|---|---|---|---|---|
| **Flurry** | Blood Rampage | 5 f / 161° | 5 f / 95° | 5 f / 119° | 0% | 0.18 Hz (root height flat) |
| **Vibration** | Tornado | none | 1 f / 4.3° | 1 f / 1.9° | 76% / 97% (legs) | 0.44 Hz (root height flat in the spin) |
| Big jump attack | Spear OS | 7 f / 98° | 3 f / 56° | 3 f / 92° | 0–25% | 1.1 Hz |
| Ordinary | samurai_r | 14 f / 80° | 15 f / 109° | 9 f / 34° | 0% | 1.63 Hz |
| Ordinary | GutsSlam (gold) | 8.5 f / 65° (33–243) | 24 f / 161° (40–281) | 44 f / 300° | 0% | 1.4 Hz |

- Both twitch kinds come from one file (gyutaro all things), so they are reference recipes only.
- **->method (attacks and specials only):**
  - "Twitchy" = one deliberate, long burst. Either a flurry (reverse every 4–6 frames, 90°+ swings) or a 2–4° one-frame vibration on one limb during a spin or charge.
  - **Burst length (measured, round 4):**
    - Blood Rampage's flurry runs about 1.7 s as a strike loop (speed peaks f29–119, plus one 10 f cycle). Its unbroken reversal run, with every gap 6 f or less, is longer: arm f21–176 (2.6 s), legs f21–184 (2.7 s).
    - Tornado's vibration runs on the left leg only, f115–225 (1.8 s, 111 one-frame reversals). The right leg has only 0.07 s flickers.
    - So a burst lasts 1.5–2.7 s, not a fraction of a second. The earlier "0.3–0.6 s" was wrong and is withdrawn.
  - Never between clips: standing rule "momentum carries, no twitchy turn-around between clips" (`standing-rules` line 162).
  - Never in idles: idles are not "on caffeine" (line 181).

## Destinations

1. **->question for the creator, conflicts with ANIM-142 (leg twitch over 12 °/frame banned).** The flurry kind breaks ANIM-142; the vibration kind does not. Allow flurry only as a deliberate burst in specials?
2. **->preset (draft, from the p25–p75 band of the 18 clips):**
   - drift 0.14–0.29, target about 0.21;
   - hold under 0.23;
   - snap 2.3–3.6;
   - bob (root height) about 0.65–1.6 Hz; the flurry and vibration bursts keep the root height nearly still (Blood Rampage 0.18 Hz, Tornado 0.44 Hz), so the burst lives in the limbs, not in a root bob (corrected 2026-11-16: the old 1.1–1.7 Hz and 5 Hz figures were counted on the forward axis);
   - root height range about 1.0–5.3 studs (p25–p75); 13–17 studs only for jump and slam moves (kaminari, Ground_POUND, Quake);
   - root forward travel 0.9–5.7 studs for attacks; 14–19 studs only for big lunges (corrected: this measured forward travel, not height).
3. **->method:** score any new clip with `python -I tools/animref/anim_style.py <dir>` and place it on this table before showing it.

## Breakdown cards (`anim/cards.json`, frames at 60 fps)

Easing per segment is Linear everywhere: Eclipse bakes every half frame, so the authored curves live in the baked spacing, not the key easing. The per-frame speeds are in each clip's `keys.json`.

**Spacing per strike (round 5; `anim/strike_spacing.json`, script `tools/animref/strike_spacing.py`).**

How it is measured:
- Each strike in `anim/cards.json` is split into two segments, measured on the effector's own speed:
  - **strike:** strike start → contact;
  - **recovery:** contact → the end of the recovery or the next strike, whichever comes first.
- **Progress** is the share of the segment's rotation done at 25 / 50 / 75 % of its frames.
- **Peak** is where the fastest frame falls (0 = start, 1 = end).

The labelling rule needs both measures to agree:
- **ease-in:** p50 under 0.4 and peak over 0.65;
- **ease-out:** p50 over 0.6 and peak under 0.35;
- **even / in-out:** p50 0.4–0.6 and peak 0.35–0.65;
- **mixed:** anything else.

For the flurry and the spin (Blood Rampage, Tornado), only the first cycle is measured.

| Clip | Limb | Strike f | Progress | Peak | Label | Recovery f | Progress | Peak | Label |
|---|---|---|---|---|---|---|---|---|---|
| Spear OS | arm R | 68–77 | 0.11 / 0.39 / 0.94 | 0.78 | ease-in | 77–85 | 0.14 / 0.38 / 0.69 | 0.88 | ease-in |
| Spear OS | arm R | 85–92 | 0.26 / 0.35 / 0.50 | 0.86 | ease-in | 92–98 | 0.61 / 0.66 / 0.80 | 0.17 | ease-out |
| Spear OS | arm L | 98–100 | 0.14 / 0.88 / 1.00 | 0.50 | mixed (3 f) | 100–108 | 0.33 / 0.60 / 0.87 | 0.12 | mixed |
| Spear OS | arm R | 108–115 | 0.27 / 0.75 / 0.92 | 0.43 | mixed | – | | | 1 f recovery |
| samurai_r | arm R | 110–114 | 0.00 / 0.00 / 0.93 | 0.75 | ease-in | 114–162 | 0.40 / 0.59 / 0.73 | 0.83 | mixed |
| Blood Rampage (cycle 1) | arm R | 26–36 | 0.13 / 0.55 / 0.93 | 0.30 | mixed | – | | | next strike starts at contact |
| Tornado (cycle 1) | arm L | 135–143 | 0.42 / 0.65 / 0.87 | 0.00⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​