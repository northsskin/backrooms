# THE BACKROOMS — noclip

A single-player 3D first-person Backrooms escape game in **one self-contained
HTML file**. Three.js is embedded inline, all textures are generated on a
canvas, and all audio is synthesized with the Web Audio API — no external
files, no plugins, no build step, no internet required.

## Run it

- **Double-click `index.html`** in any modern browser, or
- serve it locally: `python3 -m http.server` then open <http://localhost:8000>

## Controls

| Input | Action |
|---|---|
| `W A S D` | move |
| Mouse | look (click to capture the pointer) |
| `Shift` | sprint |
| `F` | flashlight on/off |

Walk into items to pick them up.

## How to play

You noclipped into the Backrooms. Each level is a procedurally generated maze
of yellow rooms. Find all the **keys**, then reach the glowing green **exit
door** to descend. Survive three levels to escape.

- **Sanity** drains over time — faster in darkness and near entities. Rest in
  the **green-lit safe rooms** to recover. At zero, it's over.
- **Flashlight battery** drains while on; grab the blue batteries scattered
  around the maze.
- **Wanderers** (tall dark figures) erode your sanity up close.
- **Stilt-walkers** — bulbous-headed things on long spindly legs — hunt you
  on line of sight. If one catches you, you're taken with a jumpscare.

Levels get larger, demand more keys, and spawn more, faster entities.
