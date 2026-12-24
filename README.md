# Aurora Text Effect

A compact CSS-only browser visual with four animated color layers inside the heading.

## Preview the HTML fragment correctly

[`index.html`](index.html) contains only the heading and subtitle markup; it does not link a stylesheet. For a local preview, place that fragment in the body of a test HTML document and add `<link rel="stylesheet" href="main.css">` inside its head. If the heading is plain text instead of animated, confirm that [`main.css`](main.css) was loaded before changing the keyframes.

The CSS combines `mix-blend-mode: darken` on `.aurora` with `overlay` on each `.aurora__item`. Its color tokens are defined in `:root`, while `--fs` scales the headline with the viewport. The external Inter font falls back to DM Sans, Arial and sans-serif.
