# hayit-project

Source: [entry page](index.html).

## Keep animated offsets independent of the containing document

[`index.html`](index.html) is a markup fragment with a heading containing decorative `div` elements. If integrating it into a complete page, use phrasing-content wrappers such as spans for those decorative descendants, preserve `.title` as the positioning container, and verify the document's heading outline. The title text should remain a single heading; no aurora markup needs to become a separate content section.
