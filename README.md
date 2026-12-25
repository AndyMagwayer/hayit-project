# Aurora Text Effect

CSS-only heading animation. See [index.html](index.html) and [main.css](main.css).

## Motion timing map

| Layer | Movement cycle | Direction |
| --- | --- | --- |
| First | 12s | alternate |
| Second | 12s | alternate |
| Third | 8s | alternate |
| Fourth | 24s | alternate |

All four share the six-second `aurora-border` radius morph. To create a reduced-motion variant, disable both animation tracks for `.aurora__item` inside a `prefers-reduced-motion: reduce` override; disabling only the movement leaves the border morph active. This is a suggested adaptation, not implemented in this checkout.
