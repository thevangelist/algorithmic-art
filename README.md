# Algorithmic art

![Ten generated paintings in different formats, palettes and hands](hero.jpg)

One painter's style, written down as rules a browser can follow. Abstract expressionism and informalism with
asemic, calligraphic writing. All-over composition, layered colour, one hand per line.

Every painting is new. Nothing is drawn from a library of images.

**Paint one: https://thevangelist.github.io/algorithmic-art/**

## The style, as rules

- The edges are sacred: a ragged border of bare ground, and marks shorten and fade towards it.
- A colour scheme is one coherent family of 1 to 7 hues, mixed from each other. A clashing colour is the exception.
- Each hue has one tempo, one tool and one way of joining its partner hue: beside it, along its seam, on top,
  at its ends, or in the hollow or on the bulge of a bend.
- Each hand writes one motif through the whole painting. Stroke lengths repeat, so the writing has a rhythm.
- Every colour appears all over the painting, in at least 7 zones of a 3 x 3 grid.
- A painting builds up in layers: a faint underpainting, colour, washes that run in the drying direction,
  scraped lines, and writing on top.

## Using it

- `Vary all` makes a new painting. Three times out of four it stays with the basic formula.
- `Vary one`, `Nudge` and `Restyle` change one setting, all settings a little, or all settings on the same seed.
- `Save PNG` saves the canvas as shown, at 2 to 24 megapixels.
- `Play` reads the finished painting as music. The painting sets tempo, length, direction and scale itself.

## How it was made

The painter described the style from photographs of finished paintings, then corrected the output round by round.
The code was written with Claude Code in that conversation.

It is one HTML file of plain JavaScript on the Canvas 2D and Web Audio APIs. No build step, no dependencies.
Instrument samples for the music are fetched from two public sample collections on first play.

## Run

Open `index.html` in a browser. `?seed=<n>` reproduces a painting, `&fast` draws it without animation.
