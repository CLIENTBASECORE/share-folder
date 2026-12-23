---
status: research
type: research
tags: [research, animation, motion-comfort]
created: 2026-10-29
updated: 2026-12-11
team: Roblox animation
sources: 30
---

# Motion comfort and accessibility for animation and effects

Related notes: [[animation-sound-camera-sync]], [[animation-destruction-and-collapse]], [[animation-game-feel-and-controls]].

## Key rules (TL;DR)
- Never produce more than 3 flashes in any one-second window, and keep any flash under the WCAG general and red flash thresholds. Hit-flashes are the main risk in your game. ([W3C Understanding 2.3.1](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold))
- Treat any full-screen white or red flash as a hazard. Make it a short, low-area, low-contrast-change flash, and give it a player toggle.
- Build one global "Reduce Motion" pipeline. Camera shake, head bob, FOV pulses, hit-stop zooms and screen flashes all read the same flag. Do not give each effect its own check.
- Respect the platform flag `GuiService.ReducedMotionEnabled`, but do not assume it covers your camera code. Roblox documents it as a UI-tween flag. ([Creator Hub GuiService](https://create.roblox.com/docs/en-us/reference/engine/classes/GuiService))
- Offer full-off options for shake and bob, not only sliders. Partial sliders still left sensitive players nauseous in reported cases. ([Battlefield 6 forum](https://forums.ea.com/discussions/battlefield-6-general-discussion-en/too-much-camera-shake/12748091))
- Default FOV to 70 to 80 degrees on phones and offer a 60 to 90 degree slider. Keep camera motion off by default for players who have not opted in.
- Never let team identity depend on colour alone. Pair colour with a shape, icon, pattern or label.
- Use text that is large by default, with at least 7:1 contrast for HUD text on busy backgrounds. Keep hit numbers and key status text on a solid plate.
- Keep blood, death and violence stylised and cartoonish. Roblox bans realistic gore and graphic death. Stylised hits are generally fine, but check the current policy before launch.
- Haptics are a supplement, not a signal. Every vibration needs a visual or audio match, and it must be switchable.

## Details

### Flash and strobe safety
- **WCAG 2.3.1 (Level A).** Content must not flash more than three times in any one-second period, or the flash must fall below the general flash and red flash thresholds. The W3C defines a general flash as an opposing pair of luminance changes of at least 10 percent of maximum luminance, and it sets an area cap for concurrent flashes: about 0.006 steradians within a 10-degree field of view, roughly 25 percent of that field. ([W3C Understanding 2.3.1](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold))
- **Red flash.** Saturated red transitions are checked separately because red flashing is more provoking. ([W3C Understanding 2.3.1](https://www.w3.org/WAI/WCAG21/Understanding/three-flashes-or-below-threshold))
- **Earlier drafts.** The 2007 WCAG working drafts used a "more than three flashes per second, below 50 Hz" test, and Graham Harding argued for 60 Hz for US display conditions. These are historical; check the current text. ([W3C list archive, 2007](https://lists.w3.org/Archives/Public/w3c-wai-gl/2007OctDec/0040.html))
- **Frequency band.** The UK Epilepsy Society's 2025 factsheet says 3 to 30 Hz is the most common trigger range, that some people are sensitive up to about 60 Hz, and that sensitivity below 3 Hz is uncommon. ([Epilepsy Society factsheet, April 2025](https://epilepsysociety.org.uk/sites/default/files/2025-04/PhotosensitiveepilepsyApril2025.pdf))
- **Secondary figures.** Secondary sites cite the Epilepsy Foundation as 5 to 30 flashes per second, and the German MDN seizure page quotes a no-more-than-3-per-second guideline. The sources disagree on the lower bound, so use the 3 per second cap as the design limit. ([MDN seizure disorders (de)](https://developer.mozilla.org/de/docs/Web/Accessibility/Seizure_disorders))
- **Broadcast guidance.** Ofcom's Broadcasting Code rule 2.13 asks broadcasters to keep PSE risk low, and its technical annex limits flashing patterns. Most of these thresholds date from the mid-1990s, before LCD, OLED and HDR screens. ([Out-Law on Ofcom and the BBC Olympics logo](https://www.pinsentmasons.com/out-law/news/bbc-broke-epilepsy-rule-with-flashing-olympics-logo-rules-ofcom))
- **Practical implication for your game.** Hit-flashes on a phone screen cover a large share of the view, and young players often have the screen close to the face. Keep each flash short (one flash, not a strobe), limit it to a corner or vignette tint, and never stack flashes from two hits within 333 ms of each other.
- **Cutscene strobes (research critic, 2026-11-20).** A cutscene peak can strobe for about 0.2 s ([[golden-pillar-cutscene-vfx-breakdown]]). Bursts follow the preset in [[standing-rules-vfx-lighting-timing]] (3-6 flat steps of 2-4 f, at least 26 f between bursts). Every strobe has a reduced version on the Reduce Motion flag: one soft flash under the WCAG thresholds above, no repeats.

### Camera shake and head bob
- **Xbox XAG 117.** Treat FOV, camera bobbing, motion blur, weapon sway and automatic camera movement as accessibility settings. Avoid repetitive side-to-side or up-and-down motion outside core gameplay, and offer a head-bob intensity option. ([XAG 117 Motion Sensitivity](https://devdocs.xbox.com/gaming/accessibility/xbox-accessibility-guidelines/117))
- **Game Accessibility Guidelines.** When head bob, weapon bob or any mismatch between input and camera movement exists, either avoid it or provide an option to switch it off. Common culprits are camera shake, tilting, motion blur and mouse smoothing. ([GAG: avoid or disable controller/camera mismatch](https://gameaccessibilityguidelines.com/avoid-or-provide-option-to-disable-any-difference-between-controller-movement-and-camera-movement/))
- **Minimal option set.** A Godot camera system's documentation proposes a shake slider, an on/off head-bob toggle, an FOV slider, an auto-centre toggle and a general reduce-motion switch. It is a developer tool, not a standard. ([Strayspark Godot camera docs](https://www.strayspark.studio/docs/godot-camera-system/comfort-and-accessibility))
- **Partial sliders fail.** Battlefield 6 players reported that the shake slider stops at 50 percent and sprint shake can be reduced but not removed, and that still caused nausea. Offer a true zero. ([EA forum thread](https://forums.ea.com/discussions/battlefield-6-general-discussion-en/head-bobbing-and-camera-shake-causing-nausea/12760421/replies/12760722))
- **Priority of options.** Madeline Miller's write-up argues that a FOV slider, frame-rate target and head-bob toggle are the "massive first step" and should be available before play starts. ([Miller, motion sickness accessibility](https://madelinemiller.dev/blog/motion-sickness-accessibility/))

### FOV effects
- Console games commonly use about 60 degrees; PC games commonly use 90 to 115 degrees. Ported games that keep 60 degrees can cause discomfort on monitors. ([FOV overview, third-party](https://west-games.com/field-of-view-calculator/))
- Viewing distance matters more than the number. Gearbox's FOV write-up makes the point that a value tuned for a couch can feel wrong at arm's length. ([PC Gamer, Gearbox FOV](https://www.pcgamer.com/gearbox-blog-fov/))
- A third-party calculator suggests starting at 90 degrees, adjusting in 5-degree steps, and flagging values below 75 or above 120 as possible triggers. This is a rule of thumb, not a standard.
- Wide FOV is not always safer. A cybersickness paper found that both small and wide fields can cause nausea. ([FOV overview, third-party](https://west-games.com/field-of-view-calculator/))
- **FOV pulses** (sprint, hit, ultimate) should be a capped delta on top of the player's chosen FOV, not an absolute value, so the slider keeps working.

### Reduce Motion design and Roblox implementation
- **What Roblox provides.** The player-side Reduce Motion toggle "disables or reduces certain screen effects" within the app and experiences. The developer flag is `GuiService.ReducedMotionEnabled` (read-only, client-side, UI capability). The docs' example only zeroes UI tween times. ([Roblox in-experience settings help](https://en.help.roblox.com/hc/en-us/articles/203314230); [Creator Hub accessibility](https://create.roblox.com/docs/en-us/production/publishing/accessibility))
- **Gap.** I found no official statement that the engine's own camera effects respond to this flag. Assume your camera shake and screen flashes do not, and read the flag yourself.
- **Proposed design.** One settings group, "Comfort":
  - Reduce Motion (on/off). Default: follow `GuiService.ReducedMotionEnabled`.
  - Camera shake (0 to 100 percent, with 0 meaning none).
  - Head bob (off/low/normal).
  - FOV (60 to 90).
  - Flash effects (on/off/reduced: reduced means a tint instead of a flash).
  - Haptics (on/off).
  - Reduce Motion turns shake and bob to 0, flashes to tints, and UI tweens to fades. It does not override a player's explicit slider once set.
- **Implementation pattern (Luau, client-side).** Store the custom values as player attributes set from a LocalScript settings menu, and have every effect module call one helper:
```lua
-- ComfortSettings (ModuleScript, client)
local GuiService = game:GetService("GuiService")
local Player = game:GetService("Players").LocalPlayer
local Comfort = {}
function Comfort.reduceMotion()
	return GuiService.ReducedMotionEnabled or Player:GetAttribute("ReduceMotion") == true
end
function Comfort.shakeScale()
	if Comfort.reduceMotion() then return 0 end
	return Player:GetAttribute("ShakeScale") or 1
end
return Comfort
```
- **Rules for the helper.** Shake, bob, FOV pulse, hit-stop zoom and flash modules must all call `shakeScale()` or `reduceMotion()` before running. Log the flag once at startup for debugging. Test by toggling the flag with Studio's client and watching that no effect plays.
- **Persistence.** Use DataStore for the player's choice, and read the platform flag at join. Do not write the platform flag back.
- **Shake module note.** A community Roblox camera-shake module exposes a strength control for accessibility and an option to leave recoil unchanged for fair play. Check it before relying on it; a related DevForum thread reports the earlier ShakerService was pulled, with the author's unconfirmed guess that it did not adapt to reduce-motion. ([GG Camera Shake](https://devforum.roblox.com/t/gg-camera-shake-screenshake-that-doesnt-suck/4731267); [ShakerService thread](https://devforum.roblox.com/t/shakerservice-the-sequal-to-camerashaker/3964127))

### Motion sickness factors
- Camera motion that conflicts with the body (bob, shake, sway while the player is still) is the core trigger. ([XAG 117](https://devdocs.xbox.com/gaming/accessibility/xbox-accessibility-guidelines/117))
- Auto-camera swings, camera smoothing that lags input, and motion blur add to it. ([GAG mismatch guideline](https://gameaccessibilityguidelines.com/avoid-or-provide-option-to-disable-any-difference-between-controller-movement-and-camera-movement/))
- Sustained repeated bobbing is worse than a single hit shake. Keep hit shake to a short decay (under about 0.3 s, my proposal) and avoid looping shake during sprinting or idling.
- Phones: the screen is close and the camera moves with the thumb, so keep the default shake low.

### Colour-blind-safe team signalling
- Do not let colour carry critical information on its own. Add shape, icon, pattern, position or text to any colour-coded element. ([CanIPlayThat colour-blindness guide](https://caniplaythat.com/?p=8897))
- Roblox's own guidance says more than 5 percent of people have some colour blindness and recommends pairing symbols with colours. ([Roblox accessibility](https://create.roblox.com/docs/en-us/production/publishing/accessibility))
- Example for your game: blue team = trian⁠‌​‌​​‌​‌‌​‌‌​‌‌‌​‌‌‌​‌‌‌‌‌‌​​‌​​