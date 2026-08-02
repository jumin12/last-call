Original prompt: Build an extensive single-file index.html gritty mature satirical bartending game inspired by the provided concept-art mood. It should be a fun Hot Dog Bush-like service game about a broken modern city, with consistent dirty early-2000s visual art, customizable bartender hands, escalating levels and new customer archetypes, absurd dialogue, active bar chaos, fake brands/ads, story/progression, and all art and sound included in the one HTML file. Do not copy any existing franchise or artist.

Visual overhaul request (Aug 1, 2026): Replace the clean procedural patrons, bottles, hands, and UI with a fully coordinated gritty raster art set matching the supplied concept's medium and density. Redesign the gameplay flow and HUD to prevent overlap, make drink mixing clearer, add location/drink unlock progression, and support landscape mobile play.

Asset expansion request (Aug 1, 2026): Fill the remaining art gaps, improve atlas cropping—especially the bartender hands—and substantially expand both the patron roster and ridiculous dialogue.

## Build plan

- Create a coordinated set of original AI-generated locations, patrons, hands, bottles/tools, and distressed UI atlases from the supplied image as a style/mood reference, then embed every asset directly in index.html.
- Draw the interactive drink, liquid, ice, nail/tattoo overlays, particles, and animation details procedurally over the raster art for consistent silhouettes and reliable gameplay.
- Implement title/customization, five-night campaign, endless unlock, recipes, customer moods, patience, intoxication, dialogue, events, scoring, pause/fullscreen, audio, persistence, and text-state hooks.
- Generate all sound at runtime with Web Audio so the finished game remains one self-contained file.
- Playtest every core interaction with the supplied Playwright client, inspect screenshots and console output, and iterate.

## Status

- Reference image inspected; workspace initially empty.
- Skills and relevant image-prompt guidance read.
- Generated an original wide bar environment using the supplied concept as style/mood reference only; embedded its PNG bytes directly in index.html.
- Implemented the full single-canvas game: title/customization/training, five campaign shifts plus endless mode, 15 recipes, 15 customer archetypes, changing orders, ID checks, overserving, six chaos event types, synthesized sound, persistence, responsive scaling, pause/fullscreen, and deterministic test hooks.
- JavaScript syntax validation passed.
- First Playwright run reached active Night 1 gameplay with two patrons, correct orders/text state, no captured console errors, and visually correct environment/UI layering.
- Visual QA found and fixed a HUD clock formatting error (63 seconds incorrectly displayed as 02:04).
- Verified successful service payout/clear/second-round behavior, wrong-drink penalties, pause and recipe book, visual hand customization, fake-ID raid handling, and Night 5 success/endless unlock.
- Added mechanically meaningful shaken recipes, a mop-able vomiting/biohazard incident, unpaid-tab runners, and relocated event alerts away from order tickets.
- A final replay exposed recipe selection depending on fractional frame timing; made initial order generation deterministic for reliable gameplay/tests.
- Final client replay: correct three-ingredient service produced $22, +0.3 reputation, x1 streak, cleared the glass, and produced no console errors.
- Final scenario probes: fake-ID raid bounty, relocated event banner, vomit incident, click-to-mop cleanup, required-shake recipe, Night 5 success/endless unlock, and explicit failure result all passed with zero page/console errors.
- Self-containment audit: index.html contains one canvas, no external HTTP references, no leftover image placeholder, and both required deterministic/text hooks.
- Generated and embedded coordinated 15-patron, 12-prop, five-hand, eight-piece UI atlases plus four distinct venue scenes; compressed WebP art keeps the one-file build practical while preserving the distressed detail.
- Rebuilt play layout around separate ingredient grid, mixing board, three patron lanes, and large utility/touch targets. Order tickets, dialogue, patrons, the work deck, and event alerts occupy distinct layers with no control overlap.
- Added automatic location progression: dive bar (Nights 1-2), rooftop (Night 3), nightclub (Night 4), gas-station grill (Night 5/endless); later ingredients and recipes remain visibly locked until earned.
- Final desktop serving replay passed: an exact three-ingredient drink paid $22, advanced the streak, cleared the glass, and logged no console/page errors.
- Final visual progression probes passed at title, hand customization, Nights 3/4/5, and 844x390 touch-landscape. The mobile touch tap registered in the drink build and the complete HUD/work deck remained visible without portrait blocking or clipped controls.
- Added a second tightly-framed 15-patron atlas, bringing the roster to 30 total and six available/new archetypes per campaign night.
- Expanded dialogue to 224 character-specific lines plus 36 situational reactions for empty serves, wrong drinks, order changes, second rounds, valid IDs, and fake IDs.
- Replaced the old hand sheet with a uniform five-pair atlas and aspect-preserving crop helper. Gameplay uses a close hand/wrist crop; customization uses a taller forearm crop without horizontal stretching.
- Replaced the original 12-cell prop sheet with a tightly-framed 16-cell ingredient/tool sheet, including finished utility art for every action button.
- Added finished drink art for all 15 recipes. Correct builds now visibly resolve to their unique completed glass, and every recipe ledger card shows the matching finished drink.
- Added a 12-cell event/clutter sheet. Spills, vomit, power, raids, fights, livestreaming, trends, bills, CRT clutter, trash, and mop assets now share the same raster medium.
- Constrained spill/vomit art to the two gaps between patron lanes, keeping it clear of faces, tickets, dialogue, nameplates, alerts, and the work deck.
- Final v3 visual probe passed new-atlas edge cells, three-patron Night 5 crowding, event art, all-recipe art, custom-hand cropping, and 844x390 mobile landscape with zero page/console errors.
- Final supplied-client replay still served the exact Night 1 recipe for $22 with a clean state transition and no errors.

## Neon art-direction switch (Aug 1, 2026)

- Replaced the entire gritty raster set with 12 newly generated, original, smooth neon-cartoon production assets: four venues, two 15-character atlases, 16 props, 15 finished drinks, eight hand animation poses, five real-art hand customization variants, 12 UI components, and 12 event illustrations.
- Embedded all 12 WebP assets directly into `index.html`; the one-file game has no runtime art dependency and retains synthesized Web Audio.
- Recolored the full interface to cyan, magenta, lime, orange, ultraviolet, and deep navy; replaced jagged panel geometry with rounded illustrated controls and improved action-label contrast.
- Added action-aware hand animation for idle, bottle pour, ice drop, stir, centered shaker, left/right shake, and tray serve. Added liquid streams, motion streaks, particles, neon trails, a curved finished-drink delivery path, impact rings, and customer reaction squash/bounce.
- Renamed the venues to The Neon Wake, Skyline Static, Dead Signal Club, and Afterglow Grill while preserving five-night progression, 15 recipe unlocks, 30 patrons, 224 character-specific lines, and 36 situational reactions.
- Supplied-client replay passed after the redesign with a ready three-ingredient drink and no browser errors.
- New v4 visual suite passed title, gold hand customization, pour, stir, ice, shake, successful serve, three-patron Night 5 crowd, and 844×390 touch-landscape frames with zero console/page errors.
- Serving regression paid $23, raised reputation to 7.3, advanced the streak, launched the delivery animation, and assigned the next order. Mobile touch registered a vodka pour and exposed the active animation state.
- Full progression/event regression suite passed six scenarios with zero errors after the visual and animation rewrite.

## Returning-regulars / alpha-art rebuild (Aug 1, 2026)

- Replaced the seven boxed character/prop/drink/event/hand sheets with ImageGen-remastered chroma-key atlases, removed their backgrounds with the ImageGen alpha workflow, converted them to lossless alpha WebP, and embedded every asset back into the single HTML file. Cutout art now composites with `source-over`; characters, bottles, hands, drinks, and event props are opaque without rectangular atlas cells.
- Generated four additional full eight-pose bartender-hand atlases so all five custom hand sets retain their own skin color, tattoo design, nails, jewelry, and sleeves through idle, pour, ice, stir, three shake frames, and tray serve. Re-keyed the lime set against magenta to preserve its fluorescent color. Removed runtime recoloring/filtering and the old overlay customization controls.
- Added a 2× backing canvas (2560×1440 internal rendering with 1280×720 logical coordinates), fully opaque UI bases, fitted button typography, a rebuilt hand customization screen with live pose previews, and a rebuilt shift-results screen with regular-story summaries.
- Replaced the 30-random-patron loop with six persistent regulars (Maya, Lenny, Graham, Kiki, Nova, Tyler). Each remembers visits, service quality, trust, advice, chapter, and story path. Advice alters trust, visible accessories/lighting, later dialogue, and the shift summary.
- Added 24 authored story chapters and 72 player advice choices. Advice is presented as three tappable player speech bubbles beneath a patron speech bubble; time and patience pause during the conversation, and the selected response is spoken back in a follow-up bubble.
- Added eight random citywide events with unique color lighting, briefing/HUD copy, complaints, pay multipliers, patience pressure, and spawn effects. Every arriving regular comments on the current crisis and can refer to prior service or advice.
- Added three workstation pages (basic bottles, mixers/ice, bar actions) with landscape-touch arrows. TALK and CHECK ID are available on the action page and the permanent right-side action cluster; fake-ID checks were verified to award the bounty and reset the tool.
- Removed the requested title/tagline phrases and confirmed no SVG markup or SVG data remains.
- Final `v5_visual_probe.mjs` passed title, three hand variants/poses, returning crowd, paged workstation, pour, advice choice/consequence, fake ID, results, and 844×390 mobile landscape with `errors.json` equal to `[]`.
- Final supplied Playwright client replay passed after deleting its stale prior error artifact; it created no new error file. Embedded image audit confirms all 16 WebP declarations have complete RIFF byte lengths.

## Final verification artifacts

- Core replay: `output/web-game/v2-client/shot-0.png` and `state-0.json`.
- Progression/mobile suite: `output/web-game/v2-scenarios/` with six screenshots, per-night state, mobile state, and an empty `errors.json`.
- Expanded-art suite: `output/web-game/v3-visual/` with forced new-patron crowd, event, recipe, hands, and mobile screenshots plus `crowd-state.json` and empty `errors.json`.
