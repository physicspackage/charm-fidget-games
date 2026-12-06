# Charm Fidget Games

Small, touch-first fidget games built for the Meta Muse Charm, by Bary Nusz.
Each game is a single self-contained web page — open it in any modern browser
and play. No build step, no server, no install.

## Games

- **Lunar Lander** (`lunar-lander/lunar-lander.html`) — Land a lunar module on one of three pads under real moon gravity. Manage thrust and fuel, steer by dragging, and watch out for wind on later levels.
- **Tornado Fidget** (`tornado-fidget/tornado-fidget.html`) — A top-down tornado vortex fidget. Debris (cars, trees, houses, a cow, a barn) drifts out and falls back to the calm eye, with lightning and a live EF0–EF5 wind readout. Tap, drag, or fling.
- **Sudoku** (`sudoku/sudoku.html`) — Fresh generated Sudoku puzzles at easy, medium, and hard, each verified to have a unique solution. Big tap-friendly cells, pencil notes, undo, erase, hints, and a timer.
- **Asteroids** (`asteroids/asteroids.html`) — Vector-style Asteroids. Rocks split large to medium to small for 20/50/100 points, three lives with safe respawn, escalating waves, and an extra ship every 10,000 points.
- **Dice Roller** (`dice-roller/dice-roller.html`) — True-shape 3D dice (d4, d6, d8, d10, d12, d20) on a green felt tray. Tap a die to re-roll just it, with totals, averages, and a roll history.

## How to play

Clone the repo and open any game's `.html` file in a browser — that's it.
The games were designed for a small touch screen (big buttons, no keyboard
needed), and they also work with a mouse and keyboard on desktop.

New games land here in their own folder as they're built.

## Notes

The games run standalone with no saved state. Two of them (Lunar Lander,
Dice Roller) load display fonts from Google Fonts when online and fall back
to system fonts offline.

## License

MIT License — see [LICENSE](LICENSE). Copyright (c) 2026 Bary Nusz.
