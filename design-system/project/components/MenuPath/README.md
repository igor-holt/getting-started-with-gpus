# MenuPath

An inline UI route ("File → Hub Control Panel") rendered as keys, so learners can match it to the menu on screen.

- Markup: `<span class="gl-path"><kbd>File</kbd>&rarr;<kbd>Hub Control Panel</kbd></span>`; labels exactly as the UI writes them.
- Keys use `surface-raised` with a `border-strong` edge (3:1+ in both themes) and `radius-sm`; arrows in `ink-muted`.
- Inline in body text or inside a Checkpoint; never as a button.
