# html-artifact

A Claude skill for creating interactive, single-file HTML artifacts such as comparisons, flowcharts, architecture diagrams, slide decks, reports, dashboards, editors, and animated prototypes.

## Repository structure

```text
skills/
└── html-artifact/
    ├── SKILL.md
    └── examples/
        ├── INDEX.md
        └── *.html
```

## Skill

The skill lives at:

```text
skills/html-artifact/SKILL.md
```

It instructs Claude to use single-file, zero-build HTML when information is spatial, visual, or interactive enough that Markdown would lose important context.

## Installation

Clone this repository and make it available to Claude Code as a skills repository:

```bash
git clone git@github.com:bitcraft-spec/html-artifact.git
```

Then reference or install the `skills/html-artifact` skill according to your Claude Code skills setup.

## Examples

![SVG illustrations example](assets/svg-illustrations.png)

The 20 example files under `skills/html-artifact/examples/` are sourced from https://thariqs.github.io/html-effectiveness/ and listed in:

```text
skills/html-artifact/examples/INDEX.md
```

Each example is a standalone HTML file that can be opened directly in a browser:

```bash
open skills/html-artifact/examples/01-exploration-code-approaches.html
```

## Usage

Install or reference this repository as a skills repository, then use the `html-artifact` skill when asking Claude to create visual or interactive artifacts.

Typical prompts:

- "Compare these three implementation approaches visually."
- "Draw an architecture diagram for this service."
- "Make a clickable prototype for this flow."
- "Create a slide deck for this proposal."
- "Turn this incident review into an interactive report."

## Attribution

The 20 standalone HTML example files under `skills/html-artifact/examples/` are sourced from [ThariqS/html-effectiveness](https://github.com/ThariqS/html-effectiveness) and its published site, [The unreasonable effectiveness of HTML](https://thariqs.github.io/html-effectiveness/).

`assets/svg-illustrations.png` is a preview image for one of those examples.

## License

This repository's original content is released under the [MIT License](LICENSE).

The upstream `html-effectiveness` example files did not include an explicit license at the time this repository was prepared. They are included here with attribution for reference and demonstration; please review the upstream project before redistributing or using them beyond that context.
