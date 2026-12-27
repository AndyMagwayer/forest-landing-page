# forest-landing-page

## Provide a stationary hero for motion-sensitive readers

The inline scroll listener in [index.html](index.html) changes text, bird, button, rock, forest and header positions on every scroll event. It does not check the user's reduced-motion preference. When adapting the demo, guard the active listener with `prefers-reduced-motion` and keep those layers at their initial composition for the static version. Test scrolling through to the article while reduced motion is enabled; the header and text should remain readable without layer movement.
