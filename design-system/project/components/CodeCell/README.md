# CodeCell

A notebook code cell with its execution prompt and optional output, for docs that reproduce notebook steps outside Jupyter.

- Markup: `.gl-cell` grid with `.gl-cell-prompt` (`In [n]:` / `Out[n]:`), `<pre class="gl-cell-src">` and `<pre class="gl-cell-out">`; wrap comments in `<span class="c">`.
- Always preceded by one prose sentence saying what the cell does (see README, Content fundamentals).
- Uses `code` type on `surface-sunken`, `radius-sm`, a `divider` hairline. No syntax colours beyond muted comments.
