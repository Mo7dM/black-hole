# Black hole in text

![A glowing black hole made of text characters above a dark lake](preview.jpg)

A live black hole drawn entirely with glowing text characters. It runs in the browser with WebGL 2, in a single HTML file with no libraries and no build step.

**[Open it live](https://mo7dm.github.io/black-hole/)**, or download `index.html` and open it in a browser.

## Controls

| Action | Mouse or touch | Keyboard |
|---|---|---|
| Orbit the camera | Drag | Arrow keys |
| Throw in a star | Click or tap the sky | Space |
| Throw in a bigger star | Press and hold, move it where you want, then let go | |
| Zoom | Scroll or pinch | `+` and `-` |

Until you touch the page, a star falls in by itself every 15 seconds.

## What you are seeing

1. **A dying star.** An orange star swells, turns white-hot and collapses to a point.
2. **The explosion.** Sparks and a blue shock ring burst outward, and the black hole appears behind them.
3. **The black hole.** A hot disk of matter circles a black shadow. Loose matter spirals in from outside, and two blue jets leave the poles.
4. **The lake.** The water mirrors whatever is glowing in the sky.

### Why the disk looks bent

The disk is flat. It seems to arch over and under the hole because gravity bends the light coming from its far side, so you see the back of the disk above the shadow. Drag until you look straight down and it becomes a plain ring.

One side is brighter because the matter there is moving toward you, an effect called Doppler beaming.

### What happens to a star

A thrown star is a cloud of 200 to 660 separate particles, each pulled by the hole's gravity. The nearer ones are pulled harder and orbit faster, so the star stretches into an arc. As the hole swallows it, the disk flares, the jets brighten and a ripple runs outward through the disk.

## How it works

Each frame is drawn in these steps:

1. **Trace the light.** For every character cell, the graphics card follows up to four light rays through curved space, in up to 110 steps each, and records where they hit the disk.
2. **Turn light into text.** Each cell's brightness picks a character, from dim to bright: `` .':-~=+x*o%#@ ``
3. **Add the particles.** Background stars, falling matter, jets, sparks and thrown stars are drawn on top as single characters.
4. **Reflect and glow.** The sky is blurred and mirrored into the lake, then a soft glow is added to everything.

The bending comes from the equation for light near a non-rotating (Schwarzschild) black hole. Distances are measured so that the event horizon is at `r = 1`:

```glsl
vel -= 1.5 * h2 * pos / pow(r, 5.) * dt;
```

### Real physics and artistic choices

- **Based on real physics:** the light paths, the size of the shadow, the brighter side of the disk, and inner rings turning faster than outer ones.
- **Simplified:** thrown stars use an approximate gravity formula, and particles behind the hole are shifted with a simpler lens formula than the disk.
- **Artistic:** the colours, the speeds, the jets, the explosion and the lake.

## Performance and accessibility

- The page lowers its detail if the device can't keep up.
- If your system is set to reduce motion, the page skips the star's collapse and explosion, slows the scene, keeps the camera still and doesn't throw stars by itself.
