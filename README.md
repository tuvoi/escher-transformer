# Escher photo transformer

A browser tool that bends an ordinary photo through complex-plane maps, in the spirit of M.C. Escher's *Print Gallery*, and turns the result into a multicolour relief you can 3D print.

**Open it:** https://tuvoi.github.io/escher-transformer/

Inspired by 3Blue1Brown's video [How (and why) to take a logarithm of an image](https://www.youtube.com/watch?v=ldxFjLJ3rVY).

## How to use it

1. Load a photo (or drag one onto the big view).
2. Pick a transform: Droste spiral, nested rings, logarithm, exponential, powers, inversion, Möbius twist, Joukowski, sine.
3. Tune it with the sliders.
4. Under **Make it printable**, set the size in cm, the shape, 2 to 4 colours and the height of each colour.
5. Click **Download for Bambu Studio**. You get a zip with a 3MF (one part per colour) and the same parts as STLs. Assign each part to an AMS slot and print.
6. Rectangular prints from 5 to 17.5 cm per side also come with a wall frame sized to fit, in its own file. It prints in one piece without supports, hangs on one nail, and the print slides in from the top.

You can also save the transformed picture as a wallpaper (Full HD, QHD, 4K, ultrawide, MacBook, phone or square) under **Save as wallpaper**.

Everything runs in your browser; photos are never uploaded anywhere.

## Adding a transform

Each transform is one entry in the `T` array in `index.html`: a name, a short description, its sliders, and a function `f(x, y, p)` that maps an output point back to a point in the photo.
