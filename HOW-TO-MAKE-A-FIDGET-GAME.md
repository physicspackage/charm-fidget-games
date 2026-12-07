# How to make a Charm fidget game

Everything we know, as of December 2026, about building a small fidget game
for the Meta Muse Charm — written so a person, or another AI, can read this
one file and write a working game without rediscovering the traps.

The short version: a Charm game is **one self-contained HTML file** that runs
in a WebView. Touch works. Tilt works too, through the plain browser Generic
Sensor API — but only after the player touches the screen once. Design for a
480×480 screen, lock zoom, keep every control big, always keep a touch
fallback, and put a refresh button inside the game. The rest of this guide
explains each of those points and why.

> Evidence note: there is no official, documented developer API or SDK for
> the retail Charm, and no published sensor API. Spaces are custom pages you
> ask Muse to build. Everything below comes from (a) games in this repo that
> were played on a real Charm, (b) two independent community reports from
> December 6, 2026, of sensors measured on real Charms, and (c) standard web
> platform behavior. Claims that are not yet verified on-device are marked
> **unverified**.

## 1. What a Charm game is

- **One self-contained HTML file per game**: inline CSS and JS, no build
  step, no server, no install, no saved state. Open the file in any modern
  browser and it plays; on the Charm it runs as a Space opened from its chat
  card.
- **Repo layout**: one folder per game, named with the game's slug, holding a
  single file named `<slug>.html` — for example
  `lunar-lander/lunar-lander.html`. (The export tooling that produces these
  files writes fixed names, so the file is `<slug>.html`, not `index.html`.)
- External scripts and fonts *can* load when the network is available
  (Dice Roller pulls Three.js + cannon.js from a CDN; a couple of games load
  Google Fonts with system-font fallback), but anything fetched is a
  dependency: no network, no game. Prefer inline everything; if you do load
  a font or library, always provide a working fallback.
- Don't rely on `localStorage`/`sessionStorage`/`IndexedDB` for anything
  important. Reports conflict on whether storage is blocked on some Muse
  surfaces; keep scores and settings in memory, or wrap storage calls in
  try/catch. **Unverified** either way on the Charm itself.
- Rendering is your choice: the games here use 2D canvas (Lunar Lander,
  Tornado Fidget, Asteroids, Snake), a DOM/CSS grid (Sudoku), and WebGL
  (Dice Roller). A `requestAnimationFrame` loop with the frame delta clamped
  (Asteroids clamps `dt` to 33 ms) is the house pattern.

## 2. The screen

Measured on a real Charm (community report, December 6, 2026):

- **Viewport: 480×480 CSS px**, with a large squircle corner radius
  (about 144 px). Corners get cut — keep all lettering and buttons inside a
  **48 px inset** on all sides, and give corner controls extra room beyond
  that. On-device photos on December 6, 2026 showed exactly what happens
  otherwise: the hub title lost its first letter, HUD cells and corner
  button labels (ROTATE, LEFT/RIGHT, Shake) were clipped by the curve until
  everything was inset.
- **Camera notch at top center**: keep roughly **x 176–304, y 0–64** clear of
  anything the player needs to read or tap. (Lunar Lander's LEAN readout had
  to move away from the top middle for exactly this reason.)
- `env(safe-area-inset-*)` reportedly returns 0 on the Charm, so use
  explicit insets, not the environment variables. **Community-reported.**
- **Declare dark mode, explicitly.** The Charm is locked to dark and
  auto-darkens pages that don't declare a color scheme, which can wreck your
  palette. Put this in the head and in CSS:

  ```html
  <meta name="color-scheme" content="dark only">
  ```
  ```css
  :root { color-scheme: dark only; }
  ```

  Honest note: not every game in this repo has caught up — Lunar Lander and
  Snake declare `dark`; Tornado Fidget, Sudoku, Asteroids, and Dice Roller
  still declare `light dark` and are open to forced recoloring. New games
  should declare `dark only` from the start.
- Fit the whole game on screen **without scrolling** where you can. Sudoku
  originally shipped with more than half the board off the bottom of the
  Charm screen; the fix was a pinned layout with secondary controls in a
  collapsible panel (Dice Roller uses the same pattern: table, total, and
  ROLL always visible; options fold away).

## 3. Lock the zoom — first, before anything else

On-device lesson, December 6: taps on the Charm sometimes zoomed games in,
pushing edge buttons off screen. It was worst in Lunar Lander. Every game
now locks zoom, and yours must too:

```html
<meta name="viewport" content="width=device-width, initial-scale=1,
  maximum-scale=1, minimum-scale=1, user-scalable=no, viewport-fit=cover">
```

plus, in CSS, `touch-action: manipulation` on the page and controls
(`touch-action: none` on a play canvas you drag on), `overscroll-behavior:
none`, and JS handlers that cancel pinch and double-tap zoom. The games in
this repo all carry this combination; copy it from any of them.

## 4. Touch input

- Use **pointer events** (`pointerdown`/`pointermove`/`pointerup`), not
  separate mouse/touch handlers. That is what every game here does, and it
  makes the same file work with a mouse on desktop.
- **Big touch targets.** This is a small handheld screen, often used
  one-handed or while walking. Primary buttons in these games run 48–72 px
  tall; treat ~48 px as the floor for anything tappable.
- Hold-to-act buttons: the house pattern is a helper that sets a `keys`
  object on pointer down/up (`bindHold(el, key)` in Lunar Lander and
  Asteroids); the game loop reads `keys` each frame. Tilt input (below)
  writes into the same object, so buttons and tilt never fight.
- Drag-to-steer: touch down anywhere on the play area and drag from the
  touch-down point; lifting the finger returns to level. Lunar Lander uses
  ~110 px of drag for full deflection.
- Keyboard support is a free extra for desktop testing (arrow keys etc.),
  never a requirement — there is no keyboard or paste on the Charm.
- Multi-touch works (community-reported), as does double-tap once zoom is
  locked.

## 5. Tilt: it works, with one big catch

This is the section that cost the most time to learn, so read it carefully.

### The catch: sensors are silent until the first touch

On the Charm, the Generic Sensor API (`Accelerometer`, `Gyroscope`) delivers
**nothing until the user touches the screen once** — no error, no permission
prompt, just silence. Two independent people measured working sensors on
real Charms on December 6, 2026; the first-touch gate is from one of those
reports and matches our own experience: an early Lunar Lander build concluded
tilt was "dead on the Charm" because no motion data ever reached the page.
The page had simply never been touched in a way that woke the sensor, and
the code was listening on the legacy events (below).

So:

- **Make the tap that starts the game double as the sensor unlock.** A big
  START / LAUNCH button is perfect: the tap wakes the sensor, then tilt is
  live. Restart the sensor object inside that tap handler.
- **Show a visible hint while tilt isn't live** — "Tap to wake tilt" next to
  the tilt readout — so a silent sensor never looks like a broken game.
- **Judge liveness by freshness, never by a latch.** "Live" means a reading
  arrived within the last ~2 seconds. If the feed stalls, restart it (about
  every 3.5 s), driven from `requestAnimationFrame`, because timers can be
  throttled in the WebView.
- In-page workarounds for the gate (early listeners, restarts before any
  touch, permission queries) reportedly all fail. The touch is the unlock;
  design around it instead of fighting it.

### What is and isn't available

| Capability | Status |
|---|---|
| `Accelerometer` (Generic Sensor API) | Works after first touch. x/y/z in m/s², gravity included. Verified on our Charm (Lunar Lander, Asteroids, Snake, Dice Roller shake). |
| `Gyroscope` | Works after first touch, rad/s. Community-reported. |
| Orientation sensors (`AbsoluteOrientationSensor` / `RelativeOrientationSensor`) | Exist but stream **yaw only**. Derive pitch and roll from the accelerometer instead. Community-reported. |
| Legacy `devicemotion` / `deviceorientation` events | Present but **unreliable as the sole source**. Tornado Fidget's shake gust still uses `devicemotion`; treat legacy events as a backup at most. |
| Magnetometer / compass heading | Not available. No absolute heading. |
| Camera, microphone | Not available. `getUserMedia` fails. |
| GPS, ambient light, proximity | Not available. |
| `navigator.vibrate()` | Works well. Feature-detect it and offer a haptics toggle (Dice Roller does). |
| `AudioContext` | Works, but reportedly **ignores the system volume** — route through a master gain around 0.4–0.5. Unlock audio on the first pointerdown, same first-gesture pattern as sensors. |
| `navigator.getBattery()` | Works. Community-reported. |
| `GravitySensor`, `LinearAccelerationSensor` | **Unverified** — not reported either way. The probe (section 8) tests them. |

There is no iOS-style `requestPermission()` prompt on the Charm; the touch
gate replaces it. Code that feature-detects `requestPermission` and calls it
only if present is harmless.

### Tilt math

Derive roll and pitch from the gravity vector:

```js
roll  = Math.atan2(ax, Math.sqrt(ay*ay + az*az)) * 180/Math.PI;
pitch = Math.atan2(ay, Math.sqrt(ax*ax + az*az)) * 180/Math.PI;
```

Never use `atan2(ax, az)` — it snaps at ±90° when the device is upright.

Then shape the result for gameplay: a small **deadzone** (about 3°) so a
steady hand reads as level, clamp at a **maximum tilt** (about 30°) mapped
to −1…1, and smooth it (an exponential filter around 0.25 per frame) so the
game doesn't jitter.

### Zero to the player's hold

Nobody holds a Charm perfectly level, and "level" changes between sitting,
standing, and lying down. So **zero the tilt to however the player is
holding the device when they tap START/LAUNCH**: record roll/pitch at that
moment and treat it as neutral. Re-zero on every restart. A visible
"calibrate / zero" affordance is a good extra. Snake also ships a
**tilt on/off toggle** (buttons/drag only when off) and an
**invert toggle** (flips both tilt axes, default off) because axis signs are
the easiest thing to get backwards — if your probe test (section 8) shows
the ball rolling the wrong way, flip the sign rather than re-deriving the
math.

### The tilt-throttle pattern

For a binary action driven by tilt (Lunar Lander's engine, Asteroids'
thrust), verified on-device:

1. At LAUNCH/START, record the **neutral forward/back pitch** of the
   player's hold.
2. Tilting forward past a threshold (about **5°** past neutral) engages the
   action; tilting back to neutral cuts it.
3. Leave a **hysteresis gap** between the engage and cut thresholds so it
   doesn't chatter on the boundary.
4. Light up the on-screen button while tilt is firing it, so the player can
   see the state.
5. The button (and keyboard) remain a manual override, and if the sensor
   goes stale the action defaults to **off**, never stuck on.

### Shake

From the same accelerometer: magnitude `sqrt(ax²+ay²+az²)` above about
26 m/s² is a shake; debounce it (community guide suggests at most once per
450 ms; Dice Roller uses a longer 1.5 s debounce so one shake is one roll).
Shake-to-roll is verified working in Dice Roller. Always keep the button as
the fallback — shake is a delight, not a requirement.

### The reference module

Appendix A is `tilt_input.js`, the tilt-with-drag-fallback module these
patterns come from. Inline it into your single HTML file (it is written for
exactly that), call `TiltInput.init({ dragEl: canvas })`, and read
`TiltInput.read()` once per frame: `{ x, y, source: 'tilt'|'drag'|'none',
live }`. It handles the wake-on-touch restart, zeroing, deadzone, smoothing,
the stalled-feed watchdog, and drag fallback. Note its header warning: axis
signs follow the Android/W3C convention and were **unverified** when written;
check with the probe and use `invertX`/`invertY` if needed.

## 6. Interaction rules learned on-device

These are not theory; each one is a bug that shipped and got fixed.

1. **Never tilt-only.** Always keep tap/drag/button fallbacks that fully
   play the game. Sensors can be silent (first-touch gate), stale, or
   absent in some other WebView; the game must never be dead because of it.
2. **Lock zoom** (section 3). Taps zooming the page and hiding edge buttons
   was the single most annoying on-device bug.
3. **Every game needs an in-Space refresh button.** The player cannot close
   or refresh a Space on the Charm himself, and builds get cached — a fixed
   game can keep showing the old build until the device restarts. Put a
   visible Refresh button in the HUD that does a **cache-busting reload**
   (reload with a cache-busting query, not a plain reload). All six games
   here carry one now.
4. **Physics dice must settle flat.** Dice Roller originally let dice finish
   balanced on a corner, making the total unreadable. Fix: when a die is
   slow and tilted, tip it toward its nearest flat face, and ease every die
   flat before reading the total. Generalize: any physics result the player
   has to *read* must come to rest in a readable state.
5. **Anchor zoom on the point of interest.** Lunar Lander's close-to-ground
   zoom first anchored midway and pushed the landing pad out of frame; it
   now anchors on the ground contact point below the lander, so the pad
   stays in frame at full zoom. If your camera zooms, zoom toward what the
   player is looking at.
6. **Pin the essentials, fold the rest.** Keep the play surface, the score/
   total, and the primary action on screen at all times; put secondary
   controls in a collapsible panel that gets real room when open (Dice
   Roller's options panel folds the felt table away rather than opening
   into a thin strip).
7. **True shapes for true things.** Dice Roller's dice are real polyhedra —
   a d20 is an icosahedron — capped at physically real dice (d4, d6, d8,
   d10, d12, d20). Players notice.
8. **Cap your audio** (master gain ~0.4–0.5; section 5) and feature-detect
   haptics with a toggle. A fidget game should never startle.

## 7. The games in this repo, as references

| Game | Rendering | Input | Sensor use |
|---|---|---|---|
| Lunar Lander (`lunar-lander/`) | 2D canvas | Drag, hold buttons, keyboard | Tilt steering + tilt-throttle, zeroed at LAUNCH |
| Tornado Fidget (`tornado-fidget/`) | 2D canvas | Tap/drag/fling, shake button | Legacy `devicemotion` shake gust (the cautionary tale) |
| Sudoku (`sudoku/`) | DOM/CSS grid | Taps | None — touch-only done right |
| Asteroids (`asteroids/`) | 2D canvas | Hold buttons, keyboard | Tilt steering + tilt-thrust, zeroed at START |
| Dice Roller (`dice-roller/`) | WebGL (Three.js + cannon.js) | Taps, tap-a-die re-roll | Shake-to-roll; settle-flat physics |
| Snake (`snake/`) | 2D canvas | Edge arrow buttons, drag | Four-direction tilt, tilt on/off + invert toggles |

When in doubt, copy the pattern from the closest game rather than inventing
a new one — especially the viewport meta, the zoom lock, the refresh button,
and the sensor wake-up.

## 8. Testing: probe before you build

Before writing a tilt game, run a sensor probe on the actual device. The
pattern used here is a single self-contained HTML page (Space slug
`charm-sensor-probe`) that:

1. Feature-detects everything up front: `Accelerometer`, `Gyroscope`,
   `GravitySensor`, `LinearAccelerationSensor`, orientation sensors,
   `Magnetometer`, legacy events, `requestPermission`, vibrate, battery,
   audio — plus a diff of `window` against a blank iframe to spot any
   host-injected bridge globals.
2. Shows a big "Run probe — tap to wake" button (the tap is the sensor
   unlock), then live readings with an age, marked LIVE vs STALE, for every
   source.
3. Rolls a green ball with the measured roll, so axis signs can be checked
   by eye: ball moves the wrong way → set `invertX`/`invertY`.

How to read it:

- `accel: never` before the tap, LIVE after → the first-touch gate is real
  on this device; your START button must do the waking.
- Accelerometer LIVE but `devmotion: never` → legacy events are the problem;
  use the Generic Sensor API.
- `Accelerometer: not defined` → this WebView doesn't expose sensors;
  ship the touch fallback as the primary input.

Then test the game itself on-device early: first-touch wake, zeroing,
axis signs, zoom lock under rapid taps, refresh button after a rebuild,
and whether anything hides under the notch or inside the 48 px inset.

## 9. Adding a new game to this repo

1. Create a folder named with the game's slug: `my-game/`.
2. Put one self-contained file in it: `my-game/my-game.html`.
3. Follow the checklist: 480×480-aware layout, 48 px inset, notch clear,
   `color-scheme: dark only`, zoom locked, big targets, pointer events,
   touch fallback for any sensor input, START-tap sensor wake, zero-to-hold,
   in-Space refresh button, capped audio, haptics toggle if you buzz.
4. Add a line for the game to the README's Games list.
5. License is MIT (see `LICENSE`, © 2026 Bary Nusz). As of December 2026
   this repo is private; the owner will flip it public when ready. Nothing
   in a game file should contain private paths, emails, or secrets — assume
   every file will be read by strangers and by other AIs.

## 10. Game ideas waiting to be built

From the December 2026 research that produced this guide. Tilt-based ideas
assume the section 5 pattern with drag fallback; touch-only ones work even
if sensors never do. Top five to build first: **Sand Table, Bead Rattle,
Firefly Jar, Bubble Wrap, Tilt Theremin / Gyro Top.**

1. **Sand Table** (tilt) — fine grains pour toward the low edge and pile
   into drifts; soft hiss, haptic ticks on avalanches. Drag pushes sand.
2. **Bead Rattle** (tilt + shake) — colored beads clack and roll in a glass
   tube; shake scatters them, collisions buzz.
3. **Firefly Jar** (tilt) — glowing fireflies slosh toward the low side with
   flocking; tap to flash in sync.
4. **Bubble Wrap** (touch-only) — a grid of pops with haptic click and
   rising sound; long-press for a mass-pop. The guaranteed-to-work one.
5. **Tilt Theremin** (tilt, audio) — roll sets pitch, pitch sets volume,
   glowing ribbon trail. Needs the master-gain cap.
6. **Gyro Top** (tilt/gyro) — a spinning top that precesses and wobbles with
   your tilt, slowing until you flick it again.
7. **Tilt Plinko** (tilt + touch) — tap to drop a ball down a peg board,
   tilt to nudge it mid-fall.
8. **Newton's Cradle** (tilt) — five steel balls whose swing follows the
   real gravity vector; tap one to launch it.
9. **Slot-Canyon Marble Run** (tilt) — roll a marble down a twisting canyon:
   ledges, drop-offs, a flash-flood timer. A scrolling run, not a maze.
10. **Snow Globe** (tilt + shake) — shake to storm, tilt to drift the
    flakes over a tiny canyon scene.
11. **Worry Stone** (touch-only) — rub a glowing stone; it warms from cool
    blue to amber under your thumb, with a slow vibration pulse.
12. **Magnet Filings** (touch-only) — iron filings align to a magnet you
    drag; two fingers make two poles.

## 11. Open questions

Honest unknowns, so nobody builds on sand:

- Are `GravitySensor` / `LinearAccelerationSensor` exposed? Unverified.
- Is the first-touch gate per page load, per Space, or per app session?
  Current games assume per load and wake on START every time.
- Does a chat widget see the same sensors as a full-screen Space?
  Reports conflict; the sensor findings are from the Charm.
- Is web storage (`localStorage` etc.) available in a Space? Unverified.
- Will Meta publish official Charm developer tools? Several people have
  asked publicly; no answer found as of December 2026.

## 12. Sources

- Charm Spaces research guide and companion files (`CHARM_SPACES_GUIDE.md`,
  `tilt_input.js`, `charm_probe.html`), compiled December 6, 2026 from
  public sources and the games in this repo. The tilt module is reproduced
  in Appendix A; the probe pattern is described in section 8.
- Joshua Timothy, measured Charm design + sensor guide with working
  examples: https://github.com/jdtimothy/muse-charm-apps-demo
  (December 6, 2026 report of `Accelerometer`/`Gyroscope` working in a
  Space, the first-touch gate, 480×480 viewport, notch, and shake numbers).
- hatone, independent on-device sensor test in a Space (December 6, 2026):
  https://x.com/hatone/status/2129510685881303523
  (accelerometer/gyro work; camera, mic, magnetometer, GPS do not).
- The games in this repo, played and fixed on a real Charm, December 2026:
  zoom lock, refresh button, tilt steering/throttle, shake-to-roll,
  settle-flat dice, pad-anchored zoom, invert toggle.
- Meta newsroom, Muse Charm announcement:
  https://about.fb.com/news/2026/12/meet-muse-charm-the-on-the-go-device-made-just-for-your-muse/
- Web platform references: MDN Sensor APIs,
  https://developer.mozilla.org/en-US/docs/Web/API/Sensor_APIs ;
  Chrome Generic Sensor docs,
  https://developer.chrome.com/docs/capabilities/web-apis/generic-sensor

## Appendix A: `tilt_input.js` (inline this into your game)

Tilt with automatic touch/drag fallback, written for single-file games.
Usage: `TiltInput.init({ dragEl: canvas, maxTiltDeg: 30, deadzoneDeg: 3 })`,
then `TiltInput.read()` once per frame. `TiltInput.calibrate()` re-zeros to
the current hold; `TiltInput.isLive()` reports sensor freshness.

```js
/* TiltInput - tilt with automatic touch/drag fallback, for single-file Charm games.
 *
 *   TiltInput.init({ dragEl: canvas, maxTiltDeg: 30, deadzoneDeg: 3 });
 *   // every frame:
 *   var s = TiltInput.read();   // { x:-1..1, y:-1..1, source:'tilt'|'drag'|'none', live:bool }
 *
 * Sensor facts used here come from community reports (see CHARM_SPACES_GUIDE.md):
 * Generic Sensor Accelerometer works in the Charm WebView, but only after the first touch.
 * Axis SIGNS on the Charm are NOT verified; use opts.invertX / opts.invertY after checking
 * with charm_probe.html. Default signs follow the Android/W3C convention (see guide).
 */
var TiltInput = (function () {
  var R2D = 180 / Math.PI;
  var o = { maxTiltDeg: 30, deadzoneDeg: 3, smooth: 0.25, invertX: false, invertY: false,
            freshMs: 2000, dragEl: null, dragFullPx: 110, startBtn: null };
  var accel = null, lastReading = 0, roll = 0, pitch = 0, rollS = 0, pitchS = 0;
  var zeroRoll = 0, zeroPitch = 0, haveZero = false;
  var drag = { down: false, id: null, sx: 0, sy: 0, x: 0, y: 0 };
  var kickedAt = 0;

  // roll/pitch from the gravity vector. Never atan2(ax, az): it snaps at +/-90 deg when upright.
  function tiltFromAccel(ax, ay, az) {
    return {
      roll:  Math.atan2(ax, Math.sqrt(ay * ay + az * az)) * R2D,
      pitch: Math.atan2(ay, Math.sqrt(ax * ax + az * az)) * R2D
    };
  }
  function shape(deg) {            // deadzone + clamp -> -1..1
    var a = Math.abs(deg);
    if (a < o.deadzoneDeg) return 0;
    var n = (a - o.deadzoneDeg) / (o.maxTiltDeg - o.deadzoneDeg);
    return (deg < 0 ? -1 : 1) * Math.min(1, n);
  }
  function startSensor() {
    if (accel || typeof Accelerometer === 'undefined') return;
    try {
      accel = new Accelerometer({ frequency: 60 });
      accel.addEventListener('reading', function () {
        var t = tiltFromAccel(accel.x, accel.y, accel.z);
        roll = t.roll; pitch = t.pitch; lastReading = performance.now();
        if (!haveZero) { zeroRoll = roll; zeroPitch = pitch; haveZero = true; }
      });
      accel.addEventListener('error', function () { accel = null; });  // NotAllowed/NotReadable -> fall back to drag
      accel.start();
    } catch (e) { accel = null; }
  }
  function restart() { try { if (accel) accel.stop(); } catch (e) {} accel = null; startSensor(); }
  function live() { return lastReading > 0 && performance.now() - lastReading < o.freshMs; }

  function bindDrag(el) {
    el.addEventListener('pointerdown', function (e) {
      if (drag.down) return;
      drag.down = true; drag.id = e.pointerId; drag.sx = e.clientX; drag.sy = e.clientY; drag.x = drag.y = 0;
      try { el.setPointerCapture(e.pointerId); } catch (err) {}
      if (!live()) restart();          // the touch itself is the unlock the Charm WebView wants
    });
    el.addEventListener('pointermove', function (e) {
      if (!drag.down || e.pointerId !== drag.id) return;
      drag.x = Math.max(-1, Math.min(1, (e.clientX - drag.sx) / o.dragFullPx));
      drag.y = Math.max(-1, Math.min(1, (e.clientY - drag.sy) / o.dragFullPx));
    });
    function up(e) { if (e && e.pointerId !== drag.id) return; drag.down = false; drag.x = drag.y = 0; }
    el.addEventListener('pointerup', up); el.addEventListener('pointercancel', up);
  }

  return {
    tiltFromAccel: tiltFromAccel, shape: shape,
    init: function (opts) {
      for (var k in opts) o[k] = opts[k];
      startSensor();
      if (o.dragEl) bindDrag(o.dragEl);
      if (o.startBtn) o.startBtn.addEventListener('click', function () { restart(); });
      document.addEventListener('visibilitychange', function () { if (!document.hidden && !live()) restart(); });
    },
    calibrate: function () { zeroRoll = roll; zeroPitch = pitch; haveZero = true; },   // "hold it how you like, tap Zero"
    isLive: live,
    // Call once per frame (rAF). Also acts as the watchdog: restart a stalled feed after 3.5 s.
    read: function () {
      var now = performance.now();
      if (!live() && now - kickedAt > 3500 && !document.hidden && accel) { kickedAt = now; restart(); }
      if (live()) {
        rollS += (roll - zeroRoll - rollS) * o.smooth;
        pitchS += (pitch - zeroPitch - pitchS) * o.smooth;
        // Default mapping: right edge down => +x ; top edge away => -y .
        // Android convention reports the reaction force, so ax is negative when the right edge
        // dips and ay is negative when the top edge dips. UNVERIFIED on Charm -> use invertX/invertY.
        var x = -shape(rollS), y = -shape(pitchS);
        return { x: o.invertX ? -x : x, y: o.invertY ? -y : y, source: 'tilt', live: true };
      }
      if (drag.down) return { x: drag.x, y: drag.y, source: 'drag', live: false };
      return { x: 0, y: 0, source: 'none', live: false };
    }
  };
})();
if (typeof module !== 'undefined') module.exports = TiltInput;
```
