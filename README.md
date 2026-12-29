# hayit-project

Source: [entry page](index.html).


## Size the colored blobs for an embedded preview

[main.css](main.css) gives each `.aurora__item` a square footprint of `60vw` × `60vw`, while the containing `.aurora` covers the headline itself. A narrow card inside a wide window may therefore have much larger color blobs than its own title. Test the same heading in a narrow component on desktop and at a narrow viewport; use component-relative dimensions in a future reuse if the composition should remain similar.
