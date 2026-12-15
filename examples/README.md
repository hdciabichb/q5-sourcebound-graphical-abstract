# Minimal invocation examples (synthetic)

**Example only:** every entity, value, and conclusion in these folders is fictional and synthetic. They are not formal test cases, prepared answers, benchmark results, or scientific findings.

## 1. Creation mode — `case.json`, `task.md`, `source.txt`

From the Skill directory:

```sh
python3 run.py --case examples/case.json --out /tmp/example-output --work /tmp/example-work --prepare-only
```

Read `examples/source.txt` and `/tmp/example-work/source_catalog.json`. The draft contains only measured values; fill the empty panels with concise entity/relation/measurement items (one worked panel is shown in `SKILL.md` step 4), link each item to evidence, then record review in `/tmp/example-work/review.json` with `status=reviewed`, all four roles in `panels_confirmed`, `README.md` and `source.txt` in `source_files_read`. Finish with:

```sh
python3 run.py --case examples/case.json --out /tmp/example-output --work /tmp/example-work --render-only
```

If you only mark review as `reviewed` without filling the three empty panels, the run deliberately ends `incomplete` and prints which panels are missing items — that is the quality gate working, not a failure.

### Illustrative outputs (`../example_expected/`)

`example_expected/` (beside this folder, so it is not scanned as case input) holds artifacts from one curated run of the synthetic example above, regenerated after the quality gate was added:

| File | Content |
|---|---|
| `example_expected/graphical_abstract.example.md` | Editable single-page SVG (180 × 120 mm) rendered from the curated `panels.json`; title starts with `EXAMPLE ONLY`. Kept as a fenced block in Markdown because the submission accepts UTF-8 text resources only; an `awk` one-liner in the file extracts it to `.svg` |
| `example_expected/review_summary.json` | The machine-readable summary the entry point writes to `review_summary.json` and prints to stdout |
| `example_expected/result_excerpt.json` | Abridged `result.json`: case status, panels/items, verification count, export facts |

PDF/PNG/gray previews are intentionally **not** stored here (binary files are outside the text-resource policy). Running the two commands above regenerates all of them, including the 300 dpi PNG and the PDF. In this example `font_family_match` is `false` only because the authoring machine had no CairoSVG and fell back to PyMuPDF, which embedded a substitute serif font; on a machine with CairoSVG or `rsvg-convert` the selected family is used directly.

## 2. Existing-SVG edit mode — `../example_edit/`

See `../example_edit/README.md`. It edits two text labels of the supplied synthetic SVG (`input.example.svg.txt`, copied to `input.svg` for the run) through `edit_plan.example.json` and preserves every untargeted element.
