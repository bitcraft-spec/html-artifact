# HTML Effectiveness — Examples Index

20 reference HTML artifacts, all collected from https://thariqs.github.io/html-effectiveness/.

**How to use**: Before making a new HTML artifact, match the task against the table below to find 1–2 closest examples, then inspect how they handle layout / interaction / colors. **Do not copy the content; copy the technique**.

Each file is standalone HTML: single-file, zero-build, and viewable directly with `open`.

---

## 1. Exploration and planning (multi-option comparison, delivery plans)

| File | One-line summary | Technique to copy |
|---|---|---|
| `01-exploration-code-approaches.html` | Three code approaches side by side + tradeoff table | Three-column grid, pros/cons lists, embedded code blocks |
| `02-exploration-visual-designs.html` | Several visual design directions rendered live | Real component rendering (not screenshots), side-by-side comparison that can be pointed at |
| `16-implementation-plan.html` | A complete delivery plan with timeline / data-flow diagram / risk table | Timeline, phase cards, risk matrix |

**Triggers**: user says "compare several options / give me a few approaches / how should we build this?".

## 2. Code review and PRs

| File | One-line summary | Technique to copy |
|---|---|---|
| `03-code-review-pr.html` | Annotated diff with margin notes + severity labels | Diff rendering, margin notes, severity pills |
| `17-pr-writeup.html` | PR writeup: motivation / before-after comparison / per-file explanation | Before/after side by side, file-by-file sections, jump anchors |
| `04-code-understanding.html` | Module dependency map with boxes and arrows highlighting the hot path | Inline SVG diagram, hover tooltips, hierarchy relationships |

**Triggers**: user says "review this code / write a PR description / how do these modules depend on each other?".

## 3. Design systems

| File | One-line summary | Technique to copy |
|---|---|---|
| `05-design-system.html` | Color / typography / spacing tokens rendered as copyable swatches | Token grid, click-to-copy, live preview |
| `06-component-variants.html` | One component shown across every size / state / intent | Component matrix (rows = size, columns = variant) |

**Triggers**: user says "make a design system / list the color palette / what component states do we have?".

## 4. Prototypes and interaction

| File | One-line summary | Technique to copy |
|---|---|---|
| `07-prototype-animation.html` | Animation sandbox with sliders for duration / easing | Range sliders, CSS variables driving animation, instant preview |
| `08-prototype-interaction.html` | Four-screen linked clickable flow | Multiple screen switching, click targets, state machine |

**Triggers**: user says "make a prototype / demo this animation / tune the easing / let me click through the interaction".

## 5. Charts and illustrations

| File | One-line summary | Technique to copy |
|---|---|---|
| `10-svg-illustrations.html` | A reusable set of blog illustrations | Multiple independent SVG figures, unified style, reusable pieces |
| `13-flowchart-diagram.html` | Interactive flowchart with click-to-view details for each step | SVG nodes + side panel details on click |

**Triggers**: user says "draw a diagram / draw SVG / draw a flowchart / draw an architecture diagram".

## 6. Slide decks

| File | One-line summary | Technique to copy |
|---|---|---|
| `09-slide-deck.html` | A set of `<section>` slides + roughly 20 lines of JS navigation | Keyboard ←→ navigation, full-screen sections, counter |

**Triggers**: user says "make a few slides / presentation / make me a deck".

## 7. Research and learning

| File | One-line summary | Technique to copy |
|---|---|---|
| `14-research-feature-explainer.html` | Foldable steps + tabbed code + hover glossary | `<details>` accordions, tab switching, `<abbr>` tooltips |
| `15-research-concept-explainer.html` | Interactive concept visualization, such as a consistent-hashing ring | Live demo, add/remove nodes, state changes |

**Triggers**: user says "explain how X works / explain this concept / teach me X".

## 8. Reports and documents

| File | One-line summary | Technique to copy |
|---|---|---|
| `11-status-report.html` | Weekly report with mini charts and a colored timeline | Inline chart (SVG/Canvas), rhythm blocks, KPI cards |
| `12-incident-report.html` | Incident timeline with log excerpts and follow-ups | Vertical timeline, log blocks, checklist |

**Triggers**: user says "produce a weekly report / write an incident review / give me a status report".

## 9. Custom editors (**must include export**)

| File | One-line summary | Technique to copy |
|---|---|---|
| `18-editor-triage-board.html` | Drag-and-drop triage board that exports Markdown ordering | Drag/drop API, dashboard columns, export to Markdown |
| `19-editor-feature-flags.html` | Feature flag editor that copies a diff | Toggle UI, state comparison, copy diff text |
| `20-editor-prompt-tuner.html` | Template on the left / live preview on the right / tuning controls / copy | Split pane, variable binding, copy final prompt |

**Triggers**: user says "make a dashboard / configuration panel / editor / let me drag things around".
**This category must include an Export / Copy button** — close the feedback loop so the result can be pasted back into the conversation.

---

## Quick ways to inspect examples

```bash
# Open in the browser (macOS)
open ~/.claude/skills/html-effectiveness/examples/01-exploration-code-approaches.html

# Inspect source (do not dump whole files into context; select relevant ranges)
sed -n '1,80p' ~/.claude/skills/html-effectiveness/examples/01-exploration-code-approaches.html
grep -n 'addEventListener\|@keyframes\|<svg' ~/.claude/skills/html-effectiveness/examples/07-prototype-animation.html
```

Source: https://thariqs.github.io/html-effectiveness/  Author: @thariqs
