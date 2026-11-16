---
name: teaching-notebook-converter
description: Convert an existing Jupyter notebook into a teaching-oriented copy while preserving its executable workflow. Use when the user asks to teach, explain, present, or visually restructure an existing .ipynb; ordinary notebook debugging, analysis, training, and from-scratch creation stay in the default workflow.
---

# Teaching Notebook Converter

Convert an existing runnable notebook into a teaching copy. Preserve the source and executable code path unless the user explicitly requests a functional change.

## Core rules

- Use structured JSON/notebook APIs; do not casually edit raw `.ipynb` text.
- Do not execute an untrusted, expensive, destructive, credentialed, or hardware-dependent notebook without explicit approval.
- Use imagegen only when spatial/process/comparison structure adds teaching value. Exact lists, metrics, gates, commands, and inventories should stay searchable as Markdown tables, cards, or text.
- Never send secrets, proprietary source code, raw personal records, tokens, or unnecessary absolute paths to image generation.
- Keep generated assets local to the teaching copy and inspect text/numbers before acceptance.

## 1. Inspect, then choose the smallest mode

Inspect the source before deciding how much work to do. Read [`references/workflow.md`](references/workflow.md) for mode criteria and artifact expectations.

Choose the smallest mode that satisfies the request:

- **quick** — focused teaching cleanup, navigation, explanations, and at most 0-2 purposeful visuals.
- **standard** — multi-stage teaching conversion with a fuller narrative and 3-5 purposeful visuals.
- **full** — showcase/course-quality conversion with 6-9 purposeful visuals.

Explicit user requirements override automatic selection. Record the mode and reason before research or image planning.

## 2. Decide whether technology research is actually required

Do **not** research technologies merely because the Skill was invoked.

Technology research is required only when at least one is true:

- the user asks why a framework/model/library/tool was selected, asks for alternatives/tradeoffs, or asks for current version/compatibility claims;
- the requested deliverable explicitly includes source-backed technology-selection rationale;
- `standard` or `full` mode needs technology-selection explanation as a material teaching objective.

When research is required, read [`references/technology-research.md`](references/technology-research.md), use current primary sources where possible, and record claim/source mapping. When it is not required, skip the research artifact entirely rather than creating ceremonial evidence.

## 3. Follow the mode-specific path

### Quick

Use the lightweight path in `references/workflow.md`. Create the teaching copy, add only the requested teaching structure, and run the `--lightweight` validator command in `references/workflow.md` to check parsing, code preservation, and supported local image/attachment references. Inspect other resource forms and any generated visuals separately. Do not create full research/prompt/manifest machinery unless the request actually needs it.

If quick mode plans any generated teaching image, read [`references/content-routing.md`](references/content-routing.md) and [`references/visual-policy.md`](references/visual-policy.md) before generation. Do not load the rest of the visual stack unless the planned output needs it.

### Standard / Full

Load only references needed by the active conversion:

- [`references/content-routing.md`](references/content-routing.md) before deciding imagegen vs tables/cards/Markdown.
- [`references/visual-policy.md`](references/visual-policy.md) before generating teaching images.
- [`references/visual-first-compression.md`](references/visual-first-compression.md) when images replace prose.
- [`references/prompt-contract.md`](references/prompt-contract.md) before writing a prompt pack.
- [`references/visual-profile-paddle-engineering.md`](references/visual-profile-paddle-engineering.md) only for Paddle engineering image series.
- [`references/validation-rubric.md`](references/validation-rubric.md) before final validation.

Follow the standard/full validation branch in `references/workflow.md`: when the research gate is active, use the existing research-backed artifact/validator contract; when it is inactive, use the static notebook checks plus the applicable visual checks documented there instead of fabricating research inputs.

## Completion

Always report the selected mode, whether technology research was required, what changed, what was validated, and any execution/verification limitation.

A conversion is not complete if it silently changes the engineering code path, invents source-locked facts, leaves broken local assets, exposes sensitive content, or claims runtime validation that was not performed.