# Conversion Workflow

## Mode selection comes first

Choose the smallest mode that satisfies the request before technology research or image planning.

| Mode | Typical source/request | Images | Research by default | Delivery depth |
| --- | --- | ---: | --- | --- |
| `quick` | Focused section or simple teaching cleanup | 0-2 | No | Navigation, explanations, lightweight static validation |
| `standard` | Several engineering stages | 3-5 | Only when the research gate is active | Full narrative/content-routing pass |
| `full` | Course/demo/showcase artifact | 6-9 | Only when the research gate is active | Complete visual and teaching system |

Cell counts are guidance, not a rigid classifier. Explicit user requirements override automatic selection. Record the selected mode and reason before optional research.

## Inspect

Run:

```powershell
python scripts/inspect_notebook.py .\source.ipynb --output .\artifacts\notebook_inspection.json
```

Use the report to identify notebook stages, magics/shell cells, widgets/attachments, outputs, source-locked facts, external dependencies, and execution risks.

## Research gate

Research technology choices only when the user or teaching objective requires claims about selection rationale, alternatives, tradeoffs, current versions, or compatibility. When active, follow `technology-research.md` and create `artifacts/teaching_research_sources.json`.

When the gate is inactive, omit the research artifact. Do not create placeholder research simply to satisfy a delivery template.

## Quick path

Use `quick` for teaching-only restructuring that does not change executable code.

1. Create `<source-name>.teaching.ipynb`; leave the source unchanged.
2. Preserve code-cell order, source, IDs, metadata, tags, outputs, and attachments.
3. Add only teaching structure needed by the request: orientation, stage explanations, output-reading notes, compact cards/tables, and at most 0-2 purposeful visuals.
4. If a generated visual is actually planned, first read `content-routing.md` and `visual-policy.md`; keep accepted images local and inspect text/numeric fidelity. Do not load the rest of the visual stack unless the planned output needs it.
5. Run `python scripts/validate_notebook.py <teaching.ipynb> --source <source.ipynb> --lightweight` (optionally `--report <report.json>`). This checks inline Markdown/HTML images and notebook attachments without executing code or requiring research artifacts:
   - both notebooks parse as JSON;
   - code-cell count/order/source and structural fields (IDs, metadata/tags, outputs, attachments, and execution counts) match exactly;
   - attachments on original cells and existing notebook widget metadata remain preserved;
   - local image/attachment references resolve;
   - review generation inputs separately for secret or personal source exposure; this is not proved by the validator.
6. Report the mode, validation evidence, and anything not executed.

Quick mode does **not** require the research-source, manifest, or prompt-pack artifacts unless the request independently needs them.

## Standard / full path

Create a teaching copy and preserve source structure as above. Build a content plan and route each teaching element through `content-routing.md`. Read visual/prompt/profile references only when those features are active.

Use the project-local artifact layout as needed:

```text
artifacts/
  notebook_inspection.json
  teaching_research_sources.json   # only when research gate is active
  teaching_manifest.json
  teaching_imagegen_prompts.json   # when imagegen is planned
  teaching_validation.json
  teaching_assets/
```

A full manifest records source/output notebook, source SHA-256, selected mode/reason, planned image count, content plan, generated assets, inserted cells, disclosed source/code changes, and whether execution logic changed. When technology research is active, also record `research_artifact` pointing to the research-source file.

The existing `teaching-manifest.schema.json` and `validate_notebook.py` represent the research-backed full-delivery contract. Use them when the research gate is active. If research is not part of the requested teaching objective, do not fabricate a research artifact merely to satisfy that contract; instead run the lightweight command above plus the applicable visual checks from `validation-rubric.md`, and record that the research-backed validator was not applicable.

## Editing rules

- Insert explanatory Markdown around existing code rather than moving code unnecessarily.
- Preserve code order, cell IDs, metadata, tags, outputs, attachments, and widgets.
- Functional code changes require explicit user intent and must be disclosed separately from teaching conversion.
- Do not clear outputs by default; they may be teaching evidence.
- Keep notebook image references relative when possible.

## Teaching structure

Add only sections that carry teaching value. Depending on mode, useful elements include learner orientation, route map, stage explanations, input/output contracts, output-reading guidance, failure modes, validation gates, limitations, and deliverable locations.

Technology-selection rationale is not a mandatory section. Include it only when the research gate is active.

## Execution policy

Static validation is the default. Notebook execution is opt-in when untrusted, expensive, destructive, credentialed, or dependent on unavailable hardware/services. If execution is appropriate, use a disposable copy, a timeout, and report environment failures separately from notebook defects.
