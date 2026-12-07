# Charm Fidget Games

Small, touch-first fidget games built for the Meta Muse Charm, by Bary Nusz.
Each game is a single self-contained web page — open it in any modern browser
and play. No build step, no server, no install.

## How to make your own

**[How to make a Charm fidget game](HOW-TO-MAKE-A-FIDGET-GAME.md)** — everything
we know about building one: the 480×480 screen and camera notch, locking zoom,
touch patterns, how tilt really works on the Charm (including the first-touch
sensor wake-up), the in-game refresh button, on-device lessons, a sensor-probe
testing pattern, and a list of game ideas waiting to be built. Written so a
person or another AI can read it and write a working game.

## Games

- **Lunar Lander** (`lunar-lander/lunar-lander.html`) — Land a lunar module on one of three pads under real moon gravity. Manage thrust and fuel, steer by tilt or dragging, tilt forward for throttle, and watch out for wind on later levels.
- **Tornado Fidget** (`tornado-fidget/tornado-fidget.html`) — A top-down tornado vortex fidget. Debris (cars, trees, houses, a cow, a barn) drifts out and falls back to the calm eye, with lightning and a live EF0–EF5 wind readout. Tap, drag, or fling.
- **Sudoku** (`sudoku/sudoku.html`) — Fresh generated Sudoku puzzles at easy, medium, and hard, each verified to have a unique solution. Big tap-friendly cells, pencil notes, undo, erase, hints, and a timer.
- **Asteroids** (`asteroids/asteroids.html`) — Vector-style Asteroids. Rocks split large to medium to small for 20/50/100 points, three lives with safe respawn, escalating waves, and an extra ship every 10,000 points. Tilt to steer and thrust, or use the buttons.
- **Dice Roller** (`dice-roller/dice-roller.html`) — True-shape 3D dice (d4, d6, d8, d10, d12, d20) on a green felt tray. Tap a die to re-roll just it, or shake the Charm to roll, with totals, averages, and a roll history.
- **Snake** (`snake/snake.html`) — Classic Snake on a 20×20 board. Steer by tilting, with big arrow buttons on all four screen edges and drag as fallbacks, plus an invert toggle for tilt direction.
- **Sand Pendulum** (`sand-pendulum/sand-pendulum.html`) — Drag the brass bob back and let it swing, carving rosette patterns into the sand as it slowly precesses. Tilt to keep it swinging, switch the sand color without losing the pattern, and smooth the sand to start clean.
- **Bugs** (`bugs/bugs.html`) — A blank white screen until you tap: a swarm of ants pours in from the edges to that spot, touches it, then jitters and wanders until they drift off the edge and it's white again. Tap somewhere new and the bugs still out there head for it, topped back up to a configurable maximum.

## How to play

Clone the repo and open any game's `.html` file in a browser — that's it.
Or open the hub (`fidget-games/fidget-games.html`) for a card list of every
game, and tap through to the one you want; each game has a back button that
returns to the hub.
The games were designed for a small touch screen (big buttons, no keyboard
needed), and they also work with a mouse and keyboard on desktop.

New games land here in their own folder as they're built.

## Notes

The games run standalone with no saved state. Two of them (Lunar Lander,
Dice Roller) load display fonts from Google Fonts when online and fall back
to system fonts offline.

## License

MIT License — see [LICENSE](LICENSE). Copyright (c) 2026 Bary Nusz.
