# 🐸 FROGGR

A 2D browser remake of the classic Frogger arcade game, built with plain
HTML5 canvas and vanilla JavaScript — no dependencies, no build step.

## Play

Open `index.html` in any modern browser. That's it.

Or serve it locally:

```sh
npx serve .
# or
python3 -m http.server
```

## How to play

Guide your frog from the bottom strip across five lanes of traffic, over
the river, and into one of the five home bays at the top. Fill all five
homes to finish the level.

- **Road**: dodge the cars, racers, and trucks.
- **River**: you can't swim! Hop onto logs and turtles and ride them.
  Watch out — some turtles dive underwater.
- **Homes**: land squarely in an empty bay. Hitting the hedge or an
  occupied bay costs a life.
- **Timer**: each frog has limited time to get home.

## Controls

| Input | Action |
|---|---|
| Arrow keys / WASD | Hop up, down, left, right |
| Swipe / on-screen pad | Hop (touch devices) |
| Enter / Space / tap | Start game |
| P | Pause |
| M | Mute |

## Scoring

- 10 points for each new row reached going forward
- 50 points for reaching a home, plus 10 × seconds remaining
- 200 bonus for catching the fly that appears in empty homes
- 1000 for filling all five homes (level complete)
- Extra life every 10,000 points

Each level gets faster, with more racers and more diving turtles.
High score is saved in your browser (localStorage).

## Tech

Everything lives in a single `index.html`: a fixed 448×512 virtual canvas
(14×16 grid of 32 px tiles) scaled to fit the window, a
`requestAnimationFrame` loop with delta timing, canvas-drawn sprites, and
Web Audio API sound effects. All art and sound are generated in code —
there are no external assets.
