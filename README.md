# KK House 3D Plan

An interactive 3D model of a two-storey house, built from its ground and first floor plans. This is version 2: it adds three first floor balconies, a full-wall cupboard in every bed room, windows with four folding shutters, new washrooms and a crown on the stair room.

**Live site:** https://itsurkk.github.io/kk-house-3d-plan/

![KK House from the front](assets/hero.jpg)

## What you can do

- **Walk through every room** at eye level, move from room to room, up the stair and out to the lawn.
- **Lift out a floor** as a map, or see the floors together or side by side, with the plan drawing underneath.
- **Day, sunset and night**, with switchable lights for each group and each room.
- **Interior looks**: Cool, Warm and Classic, plus outside colours and wall patterns.
- **Structure**: an RCC frame with indicative sizes, ready for a future floor.
- **Sun shading and a heat plan** for each floor.
- **Cupboards that open**: tap a cupboard door to see hanging space, drawers and shelves.
- **Guided tour** of about twelve minutes, with pause and stop.

Quick links: [3D house](house/) · [Play the tour](house/?tour=1) · [Walk-through](house/?walk=1)

## How it's built

- `index.html` is the portfolio front page.
- `house/index.html` is the 3D page, and `house/app.js` holds its code with [three.js](https://threejs.org) r160 bundled in. It needs no server or build step.
- On phones the 3D page has a bottom bar within thumb reach, menus that slide up from the bottom, and it only draws while something moves, to save battery.
- `assets/` holds the pictures used on the front page.

To run it locally, open `index.html` in a browser, or serve the folder with any static server, for example `python3 -m http.server`.

## Version 1

The first version is commit `981e940` in this repository's history; checking it out brings version 1 back.

## Note

Column, beam, slab and footing sizes in the model are indicative only. The balconies, the roof crown and the cupboard lofts add weight to the frame and must be designed by the engineer too. A licensed structural engineer must design and sign off the final sizes and steel after a soil test. Site sizes around the house are estimates.

three.js is © its authors and used under the MIT licence.
