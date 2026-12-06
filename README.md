# Paper Boat Postman — Chapter Zero (Prototype)

Tripothon S1.5 Game Jam entry in progress. See `JAM.md` for rules and plan.

## Run

Open `index.html` in any modern browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

No dependencies, no network calls, no build step.

## How to play

- **WASD / arrow keys** steer the paper boat; hold **mouse/touch** to sail
  toward the pointer.
- **Space / Shift** — paddle burst (costs stamina, shown in the HUD bar).
- Pick up the glowing parcel at each dock and deliver it to the marked house
  (matching colour + symbol). Five parcels, then sail to the lighthouse.
- Ride the **current lanes** (chevron bands): with the flow is fast, against
  it is slow. The storm strengthens after every delivery — stronger wind,
  currents, whirlpools, and periodic gusts.
- Whirlpools pull you in and tear the hull; floating debris damages on impact.
- Hull at 0: you wash up at the last dock with 60 hull and −15 seconds.
  Delivered parcels stay delivered.
- Storm timer is 5:00. Wind and rain grow with each delivery.
- **P** pause, **R** restart, **M** mute.
- **Tripo assets & credits** button (title screen) lists the five generated
  Tripo assets with Studio links.

## Status / honesty notes

- In-game artwork is hand-drawn paper-style placeholder. **No Tripo assets
  are integrated** — the five assets were generated in Tripo Studio
  (7 Dec 2026, 140/200 credits used), but GLB/OBJ export is paywalled on
  the Free plan, so they live in Studio only. Proof: Studio links in the
  in-game credits gallery and screenshots in `tripo-proof/`. Do not claim
  the models are in the game.
- Each parcel has a name and a one-sentence memory; the win screen lists
  all five delivered memories.
- Audio is tiny WebAudio bleeps generated in code; no music yet.
- QA hooks: `window.__PBP_QA` (state/start/teleport/burst/galleryOpen)
  exist for local testing and should be removed or kept harmless before
  final submit. `?demo=1` auto-starts a run (used for screenshots).

## QA done (7 Dec 2026, v2)

- JS syntax check pass; headless Chromium screenshots at 1280×800 (title +
  gameplay + win + gallery) and 390×844 (mobile HUD, no horizontal overflow).
- Automated full-loop test via CDP: pickup → deliver ×5 → lighthouse → win →
  restart, burst moves the boat (100 → 69 stamina), gallery opens, all 5
  memories logged — 0 console errors. Screenshots: `qa-v2-*.png`.
- Not yet verified: real human playthrough timing (target 3–5 min), feel of
  steering/burst on a real keyboard/touch device, frame rate on low-end hardware.
