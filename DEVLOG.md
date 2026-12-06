# DEVLOG DRAFT v2 — Paper Boat Postman: Chapter Zero

**Status: DRAFT — belum diposting. Menunggu ACC Junes (teks + akun tujuan).**
**Penulis:** Vexor (solo)
**Tanggal draf:** 7 Desember 2026
**Jam:** Tripothon S1.5 Game Jam: Chapter Zero
**Primary track:** Casual & Simulation
**Build saat ini:** v2, playable prototype — `index.html` (satu file, tanpa dependensi, tanpa network)
**Game link:** https://vexorhq.github.io/paper-boat-postman/
**Trailer:** https://youtu.be/g6x9xGX1DTc

---

## Devlog #1 — The water is the game

One level. One paper boat. Five deliveries. A storm that gets worse after every delivery.

You steer a paper boat through a flooded village, pick up a glowing parcel at a dock, and carry it to the house it belongs to. Deliver all five, then sail to the lighthouse and light it before the 5:00 storm timer runs out.

Target playtime is 3–5 minutes. That timing is not yet verified by a real human playthrough — the automated QA run teleports between objectives, so it is not a playtime claim.

## How it plays

### Steer

- **WASD / arrow keys**, or hold mouse / touch to sail toward the pointer.
- The boat has momentum, so turns need a little planning — especially near whirlpools.

### Currents — read the water before you move

- Three visible current lanes with moving chevrons.
- Ride **with** the flow and you get a free push.
- Fight the flow and you crawl.
- Picking a route matters more than just holding a direction. The fastest line is rarely the straight line.

### Paddle burst — your one deliberate tool

- **Space / Shift** to burst.
- Costs 35 stamina per burst; stamina regenerates at 13/sec.
- Save it to escape a whirlpool, cut across a current, or catch a lane at the right moment.
- QA check: one burst took stamina from 100 to 69 and visibly surged the boat forward.

### The storm escalates after every delivery

This is the core change in v2. The storm is not just visual — the water itself gets harder:

- Wind **+18** per parcel delivered.
- Currents push **+22%** harder per parcel.
- Whirlpools pull **+12%** harder per parcel.
- Periodic gusts hit with a warning toast and a random direction.

The last two deliveries feel different from the first two. That is deliberate.

### Hull — getting wet is the fail state

- Whirlpools pull you in and chew the hull.
- Floating debris damages you on impact.
- Hull hits zero: you wash up at the last dock with 60 hull and lose 15 seconds.
- Parcels already delivered stay delivered — no full restart punishment.

### Timer

- **5:00.** Run out of time and the storm takes the route.
- Restart with R or the on-screen button; pause with P; mute with M.

## The five parcels

Each parcel has a name, a recipient, and one sentence of memory. The win screen lists all five.

| # | Parcel | For |
|---|--------|-----|
| 1 | A mended net, folded small | Mara the net-mender |
| 2 | A wedding song, written on river paper | Old Tam the ferryman |
| 3 | A candle in a jam jar | Sister Wren |
| 4 | A brass key, still warm from hiding | The twins, Pip & Pop |
| 5 | A hand-drawn map of the old lighthouse | Grandma Lume |

Deliver the fifth parcel and the lighthouse opens up. Reach it and light it to finish the chapter.

## What changed in v2

v1 worked, but sailing felt flat — point at the next house and go. v2 changed the water, not the goal:

- Storm escalation is now real (wind/currents/whirlpools scale per delivery), not just rainier visuals.
- Current lanes became a genuine routing choice, with visible chevrons.
- Paddle burst added as the one deliberate tool when the water turns on you.
- Every parcel got a name plus its memory line (v1 only had the memory line).
- Paper/toon look unified: paper-grain texture, ink outlines on houses, trees and boat, paper frame around the screen.
- Performance: device-pixel-ratio capped at 1.5; rain/grain thins and shake turns off automatically if frames get slow.

Cut on purpose: walking NPCs, branching dialogue, leaderboard, second level, complex mobile touch controls. One level, done properly, beats two levels done halfway.

## Tripo — short and honest

On 7 December 2026 I generated five assets in Tripo Studio, Free plan, account **vexordev** (140 of 200 credits used, 60 left):

- Paper boat — Smart Mesh P2.0 trial, 0 credits — https://studio.tripo3d.ai/workspace/generate/3c71f0b4-e6f2-49fd-a1dd-096a687b739f
- Lighthouse — Smart Mesh P2.0 trial + texture, 20 credits — https://studio.tripo3d.ai/workspace/generate/8ec0c84e-7119-4419-9a32-f53bb2674562
- Stilt house — HD H3.0, 40 credits — https://studio.tripo3d.ai/workspace/generate/4f33dc34-b845-4d89-89e8-ebaeadc92bce
- Island tree — HD H3.0, 40 credits — https://studio.tripo3d.ai/workspace/generate/1893512c-b83a-4c32-919a-ecda3aa0cc0e
- Post box & parcel — HD H3.0, 40 credits — https://studio.tripo3d.ai/workspace/generate/f1c7f2fc-a4de-4096-ad5e-a4322c9fcbb0
- All five: https://studio.tripo3d.ai/assets

**GLB/OBJ export is paywalled on the Free plan.** I tried three times and each time Studio opened an “Upgrade to export” modal for Pro/Max. I decided not to upgrade. So the five Tripo models live in Tripo Studio only — **they are not rendered inside the game, and I am not claiming they are.** The in-game art is hand-coded paper-style placeholder shapes, inspired by those models. The in-game credits gallery lists all five assets with links, costs and face counts, and says plainly that export is blocked. Screenshots of the Studio session and the paywall are saved under `tripo-proof/` (export-paywall.pdf, studio-assets.pdf, my-assets.pdf).

That makes this entry weaker for “Best Use of Tripo” than one with the models actually in-game. I accept that rather than faking it. Even if export were opened later, the HD models are ~2M faces each — far too heavy for a web game without serious decimation first.

Tripo attribution: Free-plan Tripo output is used with attribution; IP of the generated output belongs to Tripo.

## AI disclosure

- **Tripo Studio** generated the five 3D assets listed above (not in-game).
- **Muse (AI agent)** helped write the game code and this devlog draft, from my concept and decisions.
- **Gemini** gave design feedback on the v2 changes (storm escalation, current lanes as a routing choice, unifying the paper look). I adopted the parts that fit and rejected one suggestion — moving the primary track to “Art & Narrative” — because I have not verified the official track list.
- The placeholder art is hand-coded shapes, the parcel memories are my writing, and the audio is tiny WebAudio bleeps generated in code. There is no AI voice or music in the game.

## What I have actually verified

- Full automated loop: pickup → deliver ×5 → lighthouse → win → restart. Passed.
- Burst works (stamina 100 → 69 on one burst, boat visibly surges).
- In-game Tripo gallery opens and closes.
- Mobile layout at 390×844: no horizontal overflow.
- **0 console errors** in headless QA runs (desktop 1280×800 + mobile 390×844).
- Screenshots from the real v2 build: `qa-v2-title.png`, `qa-v2-play.png`, `qa-v2-win.png`, `qa-v2-gallery.png`, `qa-v2-mobile.png`.

Not yet verified: a real human playthrough (timing, steering feel, burst feel on a real keyboard/touch device), or frame rate on low-end hardware. The QA hooks (`window.__PBP_QA`, `?demo=1`) are still in the code for local testing and must be removed or made harmless before final submit.

## What is next

1. Human playtest — play it properly, fix what feels wrong, and only then trust the 3–5 minute target.
2. Remove the QA hooks.
3. Trailer (30–90 seconds, real gameplay labelled “Current gameplay”).
4. Submit in Tripo Studio — only after I have seen the final build and said yes.
5. Peer review, once an assignment comes in.

If you play it: tell me where the boat felt unfair, not just where it felt hard. A whirlpool that pulls too hard is a bug. A route that punishes you for not reading the current is the game.

— Vexor

---

## Short version (for X / social post, ~500 characters — post only after ACC)

> Devlog #1 — Paper Boat Postman: Chapter Zero ⛵
> Five parcels, one paper boat, and a storm that escalates after every delivery. Read the currents, save your paddle burst, keep the hull dry.
> Solo build for Tripothon S1.5. Playable v2 is up.
> Honest note: I generated 5 assets in Tripo Studio, but Free-plan export is paywalled, so they are not in-game yet. Proof + full devlog: [LINK]

## Posting checklist (isi sebelum posting)

- [ ] Junes ACC teks devlog ini
- [ ] Junes pilih akun tujuan posting
- [ ] Game link diisi dan dibuka dari browser bersih (tanpa login)
- [ ] Trailer link diisi (atau devlog diposting tanpa trailer dulu — jangan klaim trailer ada)
- [ ] Cover image dipilih dari `qa-v2-play.png` atau `qa-v2-title.png`
- [ ] Tidak ada klaim “aset Tripo di dalam game” di judul, thumbnail, atau hashtag
- [ ] Tidak ada klaim durasi main 3–5 menit sebagai hasil teruji — tulis “target 3–5 menit”
