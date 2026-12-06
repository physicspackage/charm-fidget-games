# Charm Fidget Games

A collection of fidget games built for the Meta Muse Charm. Each game lives in
its own folder and is a single self-contained web page — open the game's
`.html` file in a browser to play. New games land here in their own folder.

## Games

- **lunar-lander/** (`lunar-lander.html`) — Land a lunar module on one of three
  pads under real moon gravity. Manage thrust and fuel, steer by dragging, and
  watch out for wind on later levels.
- **tornado-fidget/** (`tornado-fidget.html`) — A top-down tornado vortex
  fidget. Debris (cars, trees, houses, a cow, a barn) drifts out and falls back
  to the calm eye, with lightning and a live EF0–EF5 wind readout. Tap, drag,
  or fling.
- **sudoku/** (`sudoku.html`) — Fresh generated Sudoku puzzles at easy, medium,
  and hard, each verified to have a unique solution. Big tap-friendly cells,
  pencil notes, undo, erase, hints, and a timer.
- **asteroids/** (`asteroids.html`) — Vector-style Asteroids. Rocks split large
  to medium to small for 20/50/100 points, three lives with safe respawn,
  escalating waves, and an extra ship every 10,000 points.
- **dice-roller/** (`dice-roller.html`) — True-shape 3D dice (d4, d6, d8, d10,
  d12, d20) on a green felt tray. Tap a die to re-roll just it, with totals,
  averages, and a roll history.

## Notes

These games were built as web apps for the Charm's touch screen — big buttons,
no keyboard needed. They run standalone with no server and no saved state.
Two of them (Lunar Lander, Dice Roller) load display fonts from Google Fonts
when online and fall back to system fonts offline.
