# forest-landing-page


## Initialize parallax positions when restoring a scrolled page

The inline script in [index.html](index.html) updates layer positions only from the `scroll` event. A restored scroll position may therefore leave default styles until that handler runs. Check back navigation and reload from partway down the page; when adapting the demo, reuse one scroll-position update function for initialization and subsequent scrolling.
