# ACES Over the Trenches

A WW1 biplane dogfighting browser game. Fly the trenches, down enemy aces, pop observation balloons and bring zeppelins out of the sky across escalating waves. One life, high-score chase.

**▶ Play: https://nikolai-paquin.github.io/Aces/**

## Controls

| Input | Action |
| --- | --- |
| **Mouse** | Steer — fly toward the reticle |
| **Hold left-click** | Fire twin guns |
| **Right-click / B** | Drop bombs |
| **Space** | Boost |
| **W / S** | Throttle up / down |
| **A / D** | Roll left / right |
| **Shift** | Zoom aim |
| **ESC / P** | Pause |
| **M** | Mute |

Clear each wave to earn an upgrade. Don't fly into the ground.

## Features

- Arcade mouse-flier flight model — pitch/bank/yaw, energy & stall, boost
- Twin guns with gunsight pipper, bullet drop, heat & jam; bombs with predicted impact ring
- Escalating waves with a between-wave roguelite upgrade pick (one life, high-score chase)
- A skyful of enemies: fighters, scout triplanes, bombers, zeppelins, observation balloons
- Ground war: AA flak, machine-gun nests, gas mortars, mission objectives, frontline artillery cross-fire
- A living battlefield — trenches, craters, troops, artillery, ruined villages, and a grey-to-green biome gradient from the destroyed front to the forested rear
- Fully procedural Web Audio music (5 mood tracks) and SFX — no asset files
- Redesigned HUD, menus, pause, directional damage, and onboarding

## Tech

Single self-contained `index.html` — [three.js](https://threejs.org/) (r0.160, via CDN importmap) and the Oswald webfont. No build step, no dependencies to install.

Run locally by serving the folder over HTTP, e.g.:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Credits

Built by [Nikolai Paquin](https://nikolaipaquin.com).
