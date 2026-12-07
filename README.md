# Painting generator

A single-page sketcher for abstract paintings: layered colour fields with asemic writing on top.

Live: https://thevangelist.github.io/painting-generator/

## How it works

- One model, driven by a seed and the sliders. `Vary all` re-rolls everything except the aspect ratio.
- Colour schemes are coherent families of 1 to 7 hues. Each hue has a partner hue it is laid beside and
  keeps one stroke manner (tool, size, length, shape, paint load, wetness) through the whole painting.
- Lines are drawn by a spring-driven hand, so they overshoot or cut corners and their width follows speed.
- The edges stay empty, and every colour appears in at least 7 of the 9 zones of a 3 x 3 grid.

## Run

Open `index.html` in a browser. There is no build step.

`?seed=<n>` reproduces a painting, `&fast` draws it without animation.
