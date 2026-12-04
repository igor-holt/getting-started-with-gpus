# StepList

A numbered, verb-first list of what a lesson covers, shown right under the notebook title ("In this notebook you will:").

- Markup: `<p class="gl-steps-lede">` then `<ol class="gl-steps">` with one `<li>` per step; add `is-done` on steps a previous lesson completed (recap lists).
- 4–7 items, each starting with an imperative verb, no trailing punctuation mismatch.
- The consumer supplies the step text; numbers come from CSS counters.
