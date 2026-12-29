# forest-landing-page

## Keep article paragraphs inside their styled elements

In [index.html](index.html), the first paragraph closes immediately after its opening sentence; much of the article then appears as bare text, followed by another closing paragraph tag. [main.css](main.css) sets white article text on `.sec p`, not the whole `.sec` block. Inspect text nodes and their computed color before adjusting the background; put each paragraph in valid markup so the intended contrast applies.
