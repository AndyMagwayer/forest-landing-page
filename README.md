# forest-landing-page

## Check whether the parallax scene preserves readable text on zoom

In [main.css](main.css) the headline uses a viewport-relative `10vw` font size with a `.55em` line height, while its smaller first line uses `.20em`. The fixed viewport hero height combines with scroll updates to the headline position. For a zoomed or narrow preview, inspect the two lines separately for clipping and overlap; consider a bounded font size and enough line spacing before adjusting parallax velocities.
