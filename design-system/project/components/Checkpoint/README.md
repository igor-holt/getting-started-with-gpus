# Checkpoint

A callout that states the expected result of the step just run and what to do if it differs; the troubleshoot variant routes the learner to a fix.

- Markup: `.gl-check` (info, `primary-tint`) or `.gl-check.is-trouble` (`accent-tint`); a `.gl-check-label` ("Checkpoint" / "Troubleshoot"), then rows of `.gl-check-mark.pass` (✓) / `.gl-check-mark.fail` (✕) beside a `<p>`.
- Always write the expected value literally in `<code>`, and always give both outcomes. Colour is never the only signal: the mark glyph and the words carry it.
- Put one after every environment step (GPU visible, device is `cuda:0`).
