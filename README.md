# forest-landing-page

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## Make hero photos readable without animation

[`main.css`](main.css) places a gradient above the bottom of the opening section with `section::before`. Preserve that transition when replacing photographs: check that the bottom edge blends into the next section before tuning scroll speeds. The photos themselves use `object-fit: cover`, so inspect the crop separately on a narrow screen.
