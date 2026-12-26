# Aurora text effect

## Check contrast when changing the base color

The heading uses `background: var(--bg)` and the aurora overlay uses `mix-blend-mode: darken`; the root `--bg` is black. Changing that token to a pale color changes the blend result, not just the page paint. In a test wrapper, review the letters against both the heading and surrounding body while the four blobs move. If contrast fails, tune the background and blend mode together. See [main.css](main.css).
