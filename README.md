# island-courier

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Dwifax/island-courier/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Dwifax/island-courier/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Island Courier** — a golden-hour parcel run over the Ember Isles. Thread all
10 glowing delivery rings between volcanic islands, patchwork fields and teal
lagoons, then put the little courier plane down on the lit strip at Port
Saffron. Chase view over procedural terrain, lit instrument gauges (altitude,
speed, heading), a compass strip, an archipelago minimap, streak scoring, hull
damage, a cockpit camera, and a tiny synth engine — all drawn in code, no
assets, no network requests.

Controls: ← → / A D bank & turn · ↑ ↓ / W S climb & dive · SHIFT/CTRL throttle ·
SPACE boost · hold the mouse to steer · C camera · P pause · M sound · R restart.

## Run it

```sh
# play: open game/index.html in a desktop browser, or serve it:
npx serve game        # then open the printed URL

# hand-in check (Node 22): copies game/ + screenshots/ and writes dossier.json
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game's own code
(`game/index.html?shot=title|play|ring|win`, see `shots.json`).

---

<sub>Entered on [make.fun](https://make.fun/?ref=9pyta02m&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
