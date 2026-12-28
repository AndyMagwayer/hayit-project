# hayit-project

Source: [entry page](index.html).

## Check letter-spacing bounds independently of font size

The `--ls` token in [main.css](main.css) uses `clamp(-1.75px, -0.25vw, -3.5px)`. The minimum is numerically larger than the maximum, so the minimum wins rather than giving a fluid range. Inspect computed letter spacing at 320px and 1440px; if a responsive negative spacing is intended, arrange the bounds in numerical order and then check title readability.
