# forest-landing-page

## Check the water layer against the moving forest

The inline scroll handler in [index.html](index.html) obtains `water` alongside the other scene elements but never assigns it a position. The water image starts at the fixed section origin in [main.css](main.css), while `forest` and `rocks` receive different vertical offsets. Inspect the water/rock seam while scrolling before adding movement to the water; leaving it stationary is the behavior of this checkout.
