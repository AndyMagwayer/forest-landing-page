# forest-landing-page

## Keep a single valid document head

[index.html](index.html) opens a second `head` inside the first and declares two different page titles. Browsers can repair the markup, but the resulting document metadata does not reliably express both intended titles. When maintaining the demo, leave one head with its existing viewport and stylesheet tags and one descriptive title; inspect the parsed document before debugging the parallax itself.
