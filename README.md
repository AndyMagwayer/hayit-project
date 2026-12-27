# hayit-project

Source: [entry page](index.html).

## Allow the title to scale on small screens

[main.css](main.css) clamps the headline size to at least 3rem, so the 8vw middle value cannot keep shrinking below that. The title also clips its aurora layers with `overflow: hidden`. Test a 320px wrapper and a long replacement word: if text clips, revise the typography range or wrapping policy rather than removing the clipping needed by the decoration.
