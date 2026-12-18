# forest-landing-page

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [index.js](index.js).

## The header is higher in the stacking order

[main.css](main.css) puts the header on z-index 100 and the hero transition overlay on z-index 10. If adding a new foreground layer, check that it does not intercept the header links; test a link with the new layer visible, not just the initial still frame.
