---
name: html-artifact
description: Generate interactive single-file HTML pages (comparisons, flowcharts, architecture diagrams, slide decks, reports, dashboards, animated prototypes, and more) instead of plain Markdown walls of text. Use this skill when the user asks to "compare several options," "draw a flowchart / architecture diagram / sequence diagram," "make a prototype / mockup / demo," "make a few slides," "make a dashboard / editor / configuration panel," "produce a report / weekly update / incident review," "draw an SVG explainer," "visualize dependencies / call chains," or whenever the information is spatial or interactive in a way that Markdown would flatten and lose important dimensions.
---

# HTML Effectiveness

When information is **spatial / visual / interactive**, a single-file HTML artifact is more effective than a Markdown wall of text — users will actually inspect it instead of skimming past it.

## When to use

- **Multi-option comparison** — three approaches side by side + a tradeoff table is clearer than explaining A, then B, then C linearly
- **Spatial structure** — module dependencies, call graphs, timelines, dashboards: Markdown collapses them into one dimension
- **Annotated diffs** — margin notes, severity labels, jump anchors
- **Visual design** — color palettes / font sizes / component states: rendering directly in the browser is more useful than listing hex values
- **Perceivable motion** — easing curves and transitions should be felt with sliders, not described in prose
- **Flow / architecture diagrams** — inline SVG boxes + arrows, with hover / click-to-expand behavior
- **Slide decks** — `<section>` plus roughly 20 lines of JS is enough for navigation
- **Structured reading** — accordions, tabs, and hover explanations are friendlier than a long linear document
- **Reports / weekly updates / incident reviews** — mini charts + timelines make people more willing to read the whole thing
- **Editors / dashboards / configuration panels** — drag-and-drop and live preview; these **must include an Export button** that turns state back into text

## When not to use

Simple Q&A, editing existing source files, cases where the user explicitly wants Markdown / plain text, or information that is linear and not visual — regular text is enough.

## Four principles

1. **Single-file, zero-build** — one `.html` file should be viewable with `open`; CDN libraries are fine, npm / bundling is not
2. **Use space for spatial information** — arrange with grid / flex / SVG instead of stacking `<p>` blocks
3. **Perceivable beats describable** — provide sliders / buttons for users to feel the interaction; do not just write "300ms ease-out"
4. **Close the feedback loop** — editor-style artifacts include an export button (JSON / Markdown / diff) so the result can be pasted back into the conversation; slide decks support ←→ keys

## Visual style (must follow the design language in examples)

The 20 examples share one unified "warm editorial" style. Do not invent new color palettes or typography — consistency matters more than originality. Core tokens:

- **Colors**: warm off-white background `#FAF9F5` + near-black text `#141413` + terracotta accent `#D97757`, supported by oatmeal `#E3DACC` / olive `#788C5D`; grayscale `#F0EEE6 / #D1CFC5 / #87867F / #3D3D3A`
- **Three font stacks**: headings use serif (`ui-serif, Georgia, serif`, weight 500, letter-spacing -0.01em); body text uses `system-ui, -apple-system`; labels / code / eyebrow text use `ui-monospace, "SF Mono", Menlo, monospace`
- **Eyebrow convention**: above the title, include an 11–12px monospace uppercase label with 0.08em letter spacing in gray — this is the signature of the style, and almost every example uses it
- **Cards / panels**: white background + `1.5px solid #D1CFC5` gray border + 12px border radius; centered containers with `max-width: 860–1360px` and `padding: 48–56px 24–32px`
- **No dark mode** — all examples use a light `#FAF9F5` background, so keep it consistent

**The fastest way to implement it**: before writing, run `grep -A 20 ':root' examples/<closest-example>.html` and copy the full CSS variable block as a starting point. This is faster than guessing colors from scratch and prevents style drift.

## Look at examples before building

`examples/INDEX.md` groups the 20 examples into 9 scenario categories. Match the task to a category → pick the 1–2 closest examples → grep the relevant snippets — **copy the technique (layout / interaction), not the content**.

For example: for animated prototypes, inspect how `07-prototype-animation.html` drives CSS variables with sliders; for dashboard editors, inspect how `18-editor-triage-board.html` handles drag-and-drop + export; for slide decks, inspect the scroll-snap + keyboard navigation in `09-slide-deck.html`.

After finishing, tell the user the file path and suggest `open <path>` to view it in the browser.
