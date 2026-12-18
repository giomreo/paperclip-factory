# Paperclip Factory

A short idle game in a single HTML file, made as a side project to learn how to build web games with a frontier AI model (Claude Opus 5.5).

A swinging pendulum powers a wire bender, and the factory grows machine by machine (forklift, auto-pusher, furnace, hopper, steam boiler, governor, loading dock, dispatch tower, factory brain) while the camera zooms out. Ten unlockable skins restyle the page.

## Play

Play it in the browser at https://giomreo.github.io/paperclip-factory/, or download `index.html` and open it in any modern browser.

Progress is saved in your browser (localStorage).

## Who did what

**giomreo (human): direction, design and playtesting.**

- Chose the theme (a paperclip factory with a continuous power signal, in the spirit of Revolution Idle) and the overall vision: start small, add one visible machine per mechanic, and zoom out into a large factory.
- Set the design rules: capped upgrades, up to 10 machines taking about 5 minutes each to max, each machine adding a click job that a later machine automates, a short tutorial per machine, and 10 skins as the long-term goal.
- Playtested every version and asked for the fixes and changes, such as pendulum physics and pusher timing, readable skins, text that never jumps or overlaps, an upgrades layout that keeps the factory in view, and many visual details.

**Claude (AI): implementation.**

- Wrote all of the code, the canvas art and animations, the machine mechanics and the upgrade text.
- Designed the machine chain within those rules and tuned the economy with a pacing simulation.
- Tested each version in a headless browser on desktop and mobile sizes.

## Notes

- Version 1.0, the final first version.
- Licensed under MIT (see `LICENSE`).
