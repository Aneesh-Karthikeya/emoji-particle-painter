# Emoji Particle Painter

Paint with emojis. Drag on the page and each stroke throws out emoji particles with gravity, spin and bounce, leaving a trail behind them.

![Screenshot](screenshot.jpg)

## Run it
Open `index.html` in any modern browser. It is one file: plain HTML, CSS and JavaScript on a canvas, with no libraries and nothing to install.

## Controls
| Key | Action |
|---|---|
| Drag | Paint |
| `1`–`8` | Pick a brush |
| `Space` | Shake |
| `T` / `B` | Trails / bounce on or off |
| `D` | Dark or light background |
| `C` / `S` | Clear / save as PNG |
| `H` | Hide the panel |

Size, flow, gravity, spread, spin, lifetime and trail fade have sliders in the panel. You can mix several emojis into one brush.

## How it works
- Every particle has its own position, velocity, spin and lifetime, scaled to frame time so it behaves the same at any refresh rate.
- Fast strokes are interpolated, so the line has no gaps.
- Trails are stamped on a separate offscreen canvas that slowly fades.
