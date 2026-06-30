# ACES OVER THE TRENCHES — Game Design Doc

> Working title. WW1 biplane dogfighting over a battlefield, in the browser.
> Inspired by tinyskies — arcade flight, low-poly, instantly playable, no install.

**Status:** v0.2 — core direction locked (see §0). Refining toward a build plan.
**Stack:** single `index.html`, three.js (same setup as GEARWRECK), no build step.
**Platform:** desktop browser, mouse + keyboard. Served locally; eventual GitHub Pages portfolio piece.

---

## 1. The One-Line Pitch
You're a WW1 ace in a canvas-and-wood biplane. Climb, dive, and bank through the
clouds over a muddy battlefield, hunting enemy fighters, popping observation
balloons, and bringing down lumbering zeppelins — all while your engine sputters
and your guns jam at the worst possible moment.

## 0. Locked Decisions (v0.2)
1. **Controls — Mouse-flier.** Nose chases the cursor (pitch + turn blended),
   W/S or scroll = throttle, hold click = fire. Instantly playable, tinyskies-style.
2. **Run model — One life, high-score chase.** You die once, you see your score,
   you restart. Every run is a fragile push for a better rank.
3. **...but with between-wave upgrade picks.** Surviving a wave lets you choose ONE
   upgrade (repair, more ammo, gun cooling, tighter turns, etc.). A roguelite spine
   on an arcade body — risk/reward builds across a single life.
4. **Tone — Gritty period mood.** Muted browns/greys, mud and smoke, somber WW1
   atmosphere. **Caveat for readability:** keep *gameplay-critical* elements
   high-contrast against the murk — bright tracers, a warm rim-light on enemy
   planes, balloons that pop against the haze. Grit in the world, clarity in the
   targets.

> These four resolve Open Questions 1, 2, 3, and 5 below. Remaining open: death
> screen details, win condition (endless vs. eventual goal), and the name.

## 2. Design Pillars
1. **Arcade, not sim.** Easy to fly in 10 seconds. No throttle-mixture-rudder
   homework. Forgiving physics with just enough weight to feel like a plane.
2. **The romance of WW1 air war.** Wood, canvas, tracer fire, scarves in the wind.
   Readable low-poly art, warm period palette, a sky that feels alive.
3. **Always something to shoot.** The skybox is populated — balloons, blimps,
   fighters, ground targets. You're never bored looking for the next kill.
4. **Short, punchy runs.** A session is 3–8 minutes. Score, survive, push your luck.

## 3. Core Gameplay Loop
```
SPAWN over the battlefield
   ↓
HUNT targets (fighters / balloons / zeppelin) → earn score + kills
   ↓
MANAGE risk: ammo, engine heat/health, enemy fire, the ground
   ↓
ESCALATE: waves get tougher, a zeppelin appears as a mini-boss
   ↓
DIE or survive the wave → score tally → again, push for a high score
```
The minute-to-minute loop is **acquire → maneuver into firing cone → burst →
re-position.** The whole arc is a survival/score chase with escalating waves.

## 4. Flight Model (the heart of feel)
Arcade flight, "mouse-flier" style like tinyskies:

- **Mouse steers** the nose (pitch + yaw/roll blended). Plane chases a target
  direction — smooth, not twitchy.
- **W/S or scroll = throttle.** Speed affects turn rate and lift. Go too slow →
  stall and drop. Dive → gain speed.
- **A/D = roll** for trim/barrel rolls (optional polish).
- **Banking turns:** rolling into a turn carves harder than flat yaw — rewards
  real maneuvering.
- **Gravity is always pulling.** Energy management (trade altitude for speed) is
  the skill ceiling, kept gentle.

*Open question: full mouse-flier (cursor = where the nose goes) vs. WASD-primary
with mouse aim? tinyskies is mouse-primary. Leaning that way.*

## 5. Weapons & Combat
- **Twin Vickers MGs.** Hold to fire, forward-firing, visible tracers. Limited by
  **heat/jam** — sustained fire overheats and can jam (period-accurate + adds
  rhythm: burst, don't hold).
- **Ammo** is generous but finite per life (or regenerates slowly). TBD.
- **Lead your targets** — projectiles travel, fighters juke.
- *Stretch:* bombs for ground targets, rockets for the zeppelin.

## 6. Enemies & Targets
| Target | Behavior | Threat | Reward |
|---|---|---|---|
| **Enemy fighter (Fokker)** | Pursues, juke/turn-fights, shoots back | High | High |
| **Observation balloon** | Static, tethered, fat target. Has AA gunners nearby | Low (the AA bites) | Medium |
| **Zeppelin / blimp** | Slow, huge, multiple hit-zones, defensive gun turrets | Mini-boss | Big |
| **Ground (AA guns, trucks, trench)** | Shoots up at you, optional strafe targets | Ambient | Small |

Wave structure: start with fighters + balloons; a **zeppelin** drifts in every
N waves as a set-piece.

## 7. The World
- Low-poly battlefield below: trenches, no-man's-land craters, two front lines,
  a river, a village, the odd burning wreck.
- Layered sky: ground haze → clouds you can weave through → open blue above.
- **Clouds as cover** — break line of sight, lose a pursuer. (Nice depth if cheap.)
- Day-into-dusk palette for mood (single scene to start).

## 8. Progression & Meta
- **Score + kill count** per run, with a local high score.
- **Wave counter / "rank"** (Recruit → Ace → Red Baron) as you survive.
- *Stretch:* between-wave choice (repair, more ammo, cooler guns) for a light
  roguelite hook — matches your DECKDIVE/Spellward instinct. Optional, post-MVP.

## 9. UI / HUD
- Minimal: airspeed, altitude, ammo/heat, health, score, kills, wave.
- Off-screen target indicators (arrows to balloons/zeppelin).
- Damage = screen shake, smoke trail off your own plane, engine cough audio.
- Title screen, wave-clear card, death/score screen, restart.

## 10. Audio
Engine drone (pitch tied to throttle), MG chatter, wind, distant artillery
rumble, wood-creak on hard turns, a triumphant sting on a zeppelin kill.

## 11. MVP Scope (what "playable" means)
**Milestone 1 — Fly:** controllable biplane, sky + ground, camera that feels good.
**Milestone 2 — Fight:** guns + tracers, one enemy fighter that chases & shoots,
hit detection, you can kill and be killed.
**Milestone 3 — Targets:** balloons + a zeppelin, score/kills HUD, death/restart.
**Milestone 4 — Game:** waves, escalation, audio, title/score screens, juice.

Everything past Milestone 4 (bombs, roguelite upgrades, dusk, multiple planes) is
stretch.

## 12. Open Questions (let's workshop)
1. **Controls:** mouse-flier (recommended) vs WASD-primary?
2. **Death model:** one life + high score (arcade) or lives/checkpoints?
3. **Tone:** scrappy-fun (bright, cartoony) or grittier period mood? (Affects palette.)
4. **Win condition:** endless waves only, or a "campaign" of set missions?
5. **Roguelite upgrades between waves — in for MVP or stretch?**
6. **Name:** "Aces Over the Trenches"? "Trench Run"? "Canvas Wings"? "Dawn Patrol"?
