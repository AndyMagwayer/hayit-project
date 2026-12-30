# hayit-project

Source: [entry page](index.html).

## Keep the animation from blocking text interaction

[main.css](main.css) sets `pointer-events: none` on `.aurora`, the full-size overlay with z-index 2. If adding a link or selectable heading text in an embedded version, keep the colored layer noninteractive and test a pointer selection through it. Do not attach the interactive link to a decorative blob.
