# GPU Lab

A design system for hands-on GPU tutorials: notebook lessons that walk a learner from "is there a GPU?" to a trained model. Extracted from the `getting-started-with-gpus` repository (two PyTorch notebooks and one JupyterLab screenshot) and extended into a full light/dark system.

## What was extracted vs. what is new

| Source in the repo | What it gave this system |
| --- | --- |
| `docs/assets/hub_controlpanel.png` (pixel-sampled) | `surface` #ffffff, `surface-hover` #eeeeee, `border` #bdbdbd, `ink` #212121, `ink-muted` #616161, `ink-disabled` #919191, `primary` #1976d2, `jupyter-orange` #f37726; the square menu chrome (`radius-0`), 24px row pitch (`space-6`), 13px UI type (estimated by eye) |
| `torch-use-gpu.ipynb`, `torch-test-model.ipynb` | The content model: title → intro → "you will learn" list → sections → instruction + code cell → checkpoint → troubleshoot. Voice rules below. |
| New in this system | The whole dark theme, `primary-tint`, `accent-tint`, `success`, `danger`, `border-strong`, `on-accent`, `divider`, the prose type scale, `radius-sm`/`radius-md`, `shadow-menu`, and the four components. |

The repo has no stylesheet, token file, font files or logo, so there is nothing more to sync. The repo names no fonts, so the `sans` and `mono` families are generic platform stacks chosen for this system; no files are shipped.

## Content fundamentals

The notebooks have a consistent instructional voice. Keep it.

- **Second person, imperative, present tense.** "Run the following commands to…", "Assign the first GPU device to the `device` variable."
- **Open every lesson with a goal list.** One sentence on what the notebook does, then "In this notebook you will:" and a numbered list of 4–7 verb-first steps (*Import*, *List*, *Check*, *Load*, *Train*). Use the StepList component.
- **Link lessons explicitly.** A follow-on lesson recaps the previous one's list and names the file in code: "Make sure that you have run the `torch-use-gpu.ipynb` notebook first."
- **Lead into every code cell.** One sentence above the cell says what it does; a comment inside says why. Never two code cells without prose between them unless they are one step.
- **Checkpoint after every environment step.** State the expected output literally and what to do otherwise: "If the output is `cuda:0`, continue to the next step. If not, …". Use the Checkpoint component; pass = `success`, fail = `danger`, always with words.
- **Troubleshoot with a path, not a guess.** Give the exact UI route (*File* → *Hub Control Panel*, MenuPath component), the fix, then the escalation: "…contact your administrator."
- **Be honest about variance.** "from about 63% in the first epoch to about 72% in the fifth (the exact numbers might vary…)".
- Filenames, variables, devices and commands are always `inline code`. UI labels are *italic* or MenuPath keys. Sentence-case headings. No emoji.

## Visual foundations

- **Calm, utilitarian, JupyterLab-native.** Neutral greys carry the layout; `primary` blue appears only for selection, links, focus and the one primary action; `jupyter-orange` is a brand accent for marks and troubleshoot callouts, never body text.
- **Square chrome, soft content.** Menus and panels use `radius-0` like the source; code cells and keys `radius-sm`; callouts and buttons `radius-md`. Nothing rounder.
- **Hairlines over shadows.** Separate with `divider` and `border`; the only shadow is `shadow-menu` for floating menus.
- **4px grid.** `space-1`…`space-8`. Menu rows are `space-6` (24px) tall, cells are `space-4` apart, sections `space-8`.
- **Type.** Prose: `title` 30/36, `section` 22/28, `subsection` 17/24, `body` 15/24. Interface: `ui` 13/24 (the source's menu size), `caption` 12/16. Code: `code` 13/20 mono on `surface-sunken`.
- **Contrast.** `ink`, `ink-muted`, `success` and `danger` pass 4.5:1 on every surface and tint in both themes, as does dark-theme `primary`. Exceptions, kept from the source and flagged: light-theme `primary` passes only on `surface` and `surface-raised` (4.6:1) and is 3.9–4.2:1 on `surface-sunken`, `surface-hover` and the tints, so set links there in `ink`, underlined; `border` (1.9:1, decorative outlines only; control edges use `border-strong`), `ink-disabled` (disabled items only), `jupyter-orange` (2.8:1 on white, fills only; text on it uses `on-accent`).
- **State is never colour alone.** Pass/fail checkpoints carry a word ("Expected", "If not") and an icon shape (✓ / ✕ glyph in text), not just green/red.

## Iconography

The source shows JupyterLab's built-in side-bar icons (folder, running, git, table of contents, extensions) in `ink-muted` at 16px on the `surface-hover` rail. This system ships no icon set: use the host platform's icons at 16px in `ink-muted`, `primary` when active. The only mark is the Jupyter logo, which belongs to Project Jupyter; reference it, don't redraw it.

## Assets

- **Screenshots / hub_controlpanel.png** — JupyterLab's *File* menu with *Hub Control Panel* highlighted; used in the troubleshooting step of `torch-use-gpu.ipynb`, and the sampling source for this palette.

## Not synced

No CSS variables, token files, font files, logos or component library exist in the repository, so none were imported; the dark theme, signal colours and components are authored for this system and marked "new" in their usage notes.
