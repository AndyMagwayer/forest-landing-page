# forest-landing-page

## Which scroll handler actually runs?

Start with the inline script in [index.html](index.html): that script reads `window.scrollY` and drives the rendered hero. [index.js](index.js) contains similar code, but the entry page does not load it. If changing that file has no effect, edit the inline handler or wire the external one in, not both.
