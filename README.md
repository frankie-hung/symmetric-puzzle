# 對稱拼圖 · Symmetrical Puzzle

A browser puzzle game based on the **Symmetrical Puzzle** exile match from Netflix's *The Devil's Plan: Dead Again* (Season 3). You get a box of flat, coloured polygon pieces. Turn them and fit them together, without ever flipping one over, until they form **one shape whose left and right halves are exact mirror images**. Then hit the buzzer.

![A stage in progress: three pieces fitted together, two still loose, the turn handle on the selected piece](docs/screenshot.jpg)

The look matches the earlier [Wall Go II](https://github.com/frankie-hung/wallgo2) game: a dark underground game room with chalk formulas, cold teal light and a hooded **Host** who comments on your play. The pieces lie on a bone-white tray, and the rule cards use the purple-and-parchment style of the show's rule boards.

All the code, styles and puzzle data are in one file, [`index.html`](index.html). There is no build step and nothing to install.

## Play

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. Fonts load from Google Fonts. Offline, the game still works with fallback fonts.

## Rules

1. Each round, a box of flat pieces is laid out on the table.
2. Use **every** piece to build **one connected shape** that is mirror-symmetric left to right. Pieces can be turned in 90° steps but **never flipped**, and they may not overlap. Pieces must touch along an edge, not just at a corner.
3. When you think the shape is symmetric, press the **buzzer**. A wrong buzz costs time, and the Host tells you why it failed: overlap, pieces not joined, or not symmetric.

The shape can be built anywhere on the tray. Any symmetric arrangement counts, not only the one the puzzle was cut from.

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Move a piece | Drag it. It snaps to the grid, and a dashed outline shows where it will land | Arrow keys |
| Turn clockwise | Tap the piece, tap its ↻ handle, or scroll the mouse wheel | E or R |
| Turn back | Right-click or Shift-tap | Q |
| Pick a piece | Tap it | Tab |
| Buzz | The red BUZZ button | Enter |
| Undo | Undo button | Ctrl+Z |

Pieces that overlap get a red dashed outline straight away, so you can see the problem before you buzz.

## Modes

### Stages

Ten hand-picked puzzles, from easy to devilish:

| Stage | Name | Pieces | Angles |
|---|---|---|---|
| 1 | The Shield | 2 | Tutorial, with step-by-step coaching on the tray |
| 2–3 | Gable, Arrowhead | 3 | Right angles and 45° |
| 4–5 | Lantern, Crossroads | 4 | **Blue set**: regular angles only |
| 6–7 | Watchtower, Chalice | 4 | **Green set**: irregular angles (slopes of 1:2) |
| 8–9 | Crown, Bell | 5 | Irregular |
| 10 | Devil's Horns | 6 | Irregular |

The blue and green tiers echo the show, where the blue pieces used regular angles and the green pieces did not. Solve a stage without help for ★★★. Each hint, or turning on the mirror lens, costs one star. Stars and best times are saved in your browser.

### Random

Fresh puzzles you have never seen, generated on the spot: **Easy** (3 pieces), **Normal** (4, as on the show), **Hard** (5) or **Devil** (6). Every puzzle has a code such as `N-7KQ2X`. The same code builds the same pieces on any device, so you can race a friend on one puzzle. Open the page with the code after `#` to load it directly, for example `index.html#N-7KQ2X`. **Today's puzzle** gives everyone the same 4-piece puzzle each day.

### Exile Match

Survival mode. Each round gives you **3 minutes** and a new box of pieces, and each round is harder than the last: 3 pieces, then 4 with regular angles, then irregular angles, up to 6 pieces. A wrong buzz costs 15 seconds. Hints and the lens are off. When the clock runs out you are eliminated. Your record is saved.

## Help when you are stuck

- **Hint**: the first hint draws the outline of the target shape on the tray. Each later hint moves one more piece into place.
- **Mirror lens**: draws the mirror image of your current shape as a dashed outline and tints the parts that have no mirror partner in red. It updates as you move pieces.

## Features

- Smooth dragging with grid snapping, a landing preview and animated turns
- Works with mouse, touch and keyboard. Phones get a portrait tray, with the buzzer and tools right under it
- Coaching on the first stage, and a How-to-play card on the first visit
- Synthesised sound effects (pick up, snap, turn, buzzer, win, countdown ticks) with a mute button
- A Host whose comments react to wrong buzzes, hints, fast solves and the last 30 seconds
- A glowing mirror line and a SYMMETRY stamp when you solve a puzzle

## How the puzzles work

Every piece edge runs horizontally, vertically, at 45°, or at a 1:2 slope between grid points. All lines of those slopes through grid points cut each grid square into the same 32 small regions ("atoms"). Every piece is a set of atoms. Quarter turns and left-right mirrors map atoms onto atoms, so the referee checks overlap, connection and symmetry exactly, with set operations instead of floating-point geometry.

Random puzzles are made by drawing a random symmetric silhouette (flat or pointed tops and bottoms, notches, steps and slopes) and slicing it with random straight cuts. The pieces are then merged down to the target count. Candidates are thrown away if a piece is too small, too thin or spiky, has a hole, or (on harder levels) is symmetric on its own. Pieces are scattered across the tray with random turns. Because every puzzle is cut from a symmetric shape and only turned, every puzzle is solvable.

## Origin

The game follows the rules of the Symmetrical Puzzle exile match in *The Devil's Plan: Dead Again* (Season 3): combine pieces into a single left-right symmetric shape, without flipping any piece, and buzz when done. The show's exact pieces were not available, so every puzzle here is original. This is a fan project, not affiliated with Netflix.
