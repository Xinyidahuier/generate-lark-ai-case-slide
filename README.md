# Generate Lark AI Case Slide

Turn a verified Lark or Lark + AI customer case into an English, sales-ready case package.

## What this repository contains

- `skill/` — the installable Codex skill, including references and curated visual assets.
- `docs/` — a standalone HTML guide explaining the workflow, scorecard, visual system, examples, and usage.
- `docs/index.html` — open locally in a browser to view the guide.

## Deliverables produced by the skill

1. Native Lark case-extraction document in English
2. Three product visuals
3. Editable one-page PPTX
4. Full-slide PNG preview

## Install locally

Copy the `skill` directory to:

```text
~/.codex/skills/generate-lark-ai-case-slide
```

Then invoke:

```text
$generate-lark-ai-case-slide
```

Provide a Lark Doc, Wiki, Base record, screenshots, or structured notes as source material.

## Notes

The included Figma-derived asset library is used as design reference. Product-image quality depends on the image-generation model; Codex and Mira Opus 4.8 have produced strong results in testing.
