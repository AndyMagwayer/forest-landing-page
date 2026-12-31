# forest-landing-page

## Describe the layered scene without five unnamed image announcements

The hero in [index.html](index.html) contains five `img` elements for birds, forest, rocks and water with no `alt` attributes. [main.css](main.css) positions them as overlapping visual layers and disables pointer events, which does not hide them from assistive technology. If the scene is decorative beside the headline, use empty alternatives on the layers; if it conveys information, provide one concise scene description. Verify meaningful reading order with images disabled.
