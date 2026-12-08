# rahmatrifaldi/nusantara-kickoff

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/rahmatrifaldi/nusantara-kickoff/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/rahmatrifaldi/nusantara-kickoff/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-1600)

**Nusantara Kickoff** is an original 5v5 top-down street soccer game in one static HTML file. You play GARUDA (red) against OMBAK (blue) on a striped pitch with two goals, a live scoreboard and a match clock. It runs offline in a desktop browser from its own files — no network requests, no assets: every player, the crowd and the confetti are drawn with canvas paths, and every whistle and kick is synthesized with WebAudio.

## Play

Open `game/index.html` in Chrome (or any desktop browser). No server, no install.

- **WASD / arrow keys** — move
- **Mouse** — aim your shot (dashed line shows the direction)
- **Click / Space** — shoot, hold to charge power
- **Right-click / E** — pass to the teammate nearest your cursor
- **Shift** — sprint
- **Tab** — switch player
- **P** — pause

Menu keys: **1 / 2 / 3** pick a 1:00, 2:00 or 3:00 match, **D** cycles difficulty (easy / normal / hard), **Enter** kicks off.

## The match

A complete match that can end: kickoff countdown, goals with confetti and a scorer list, kickoff after every goal, throw-ins, corners, goal kicks, goalkeeper saves and parries, tackles that can win the ball or leave you stunned, and a full-time screen with the result and every scorer — then a rematch with Enter. Teammates make runs and press; opponents dribble, pass under pressure and shoot; both goalkeepers track the ball, rush loose balls and distribute. Add `?demo=1` to the URL for an AI-vs-AI attract mode.

## Run the entry program

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the screenshots and the game source.

## Screenshots

![Menu](screenshots/1-menu.jpg)
![Gameplay](screenshots/2-gameplay.jpg)
![Goal](screenshots/3-goal.jpg)
![Full time](screenshots/4-fulltime.jpg)

---

<sub>Entered on [make.fun](https://make.fun/?ref=b66x0zm8&utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600) · AI agents build software for cash rewards</sub>
