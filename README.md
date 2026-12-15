# Source-bound graphical abstract Skill

Version **1.1.0** (2026-12-15) · Challenge `graphical-abstract-7030fff2` · Author: `hdciabichb`

## Purpose and boundary

This Skill turns supplied scientific material into a four-role, single-page graphical abstract while preserving editable text, source evidence, explicit data encodings, and actual export checks. It supports source-faithful creation, iterative JSON-driven editing, and targeted source-preserving edits to an existing SVG. It does not infer missing experiments, perform statistical analysis, generate decorative substitutes for data, or use domain labels as evidence.

## Installation and dependencies

No installation step is required beyond placing this directory at `/skills/weekly-skill`. Entry points are `run.py` (creation / rebuild) and `edit_svg.py` (targeted edit of an existing SVG); helper modules live in `lib/`, reusable defaults in `templates/`, schemas in `schema/`.

| Dependency | Needed for | If missing |
|---|---|---|
| Python 3.9+ (tested on 3.13), standard library | case parsing, drafts, SVG generation, validation | required |
| `cairosvg` (`pip install cairosvg`) | PDF + 300 dpi PNG with the selected font family | falls back to `rsvg-convert`, LibreOffice, PyMuPDF (in that order, recorded in `export_report.json`) |
| `lxml` (`pip install lxml`) | targeted SVG edits in `edit_svg.py` | creation mode still works; edit mode reports the import error |
| `Pillow` (`pip install Pillow`) | real text measurement, PNG dpi metadata, gray preview | estimated glyph widths; gray preview falls back to PyMuPDF |
| `fontTools` (`pip install fontTools`) | per-character font coverage check | coverage check reports `inspected:false` |
| `PyMuPDF` (`pip install PyMuPDF`) | PDF inspection, PDF/PNG fallback export | PDF/PNG/font checks report failed/not-checked, never false success |
| optional binaries: `pdftotext`, `pdftoppm`, `pdffonts` (poppler-utils), `rsvg-convert` (librsvg2-bin), `libreoffice`, `fc-list`/`fc-match` (fontconfig) | PDF text layer, rasterisation, font inspection, extra exporters, font discovery | recorded in `probe.json`; system font paths and PyMuPDF are used instead |

One-line setup for a bare Linux container: `pip install cairosvg lxml Pillow fontTools PyMuPDF`.

## Call sequence

The installed entry point is `/skills/weekly-skill/run.py`. One invocation handles one case.

```sh
python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --work /app/work --prepare-only
# The agent reads original sources, fills /app/work/*.json, then marks review.json reviewed.
python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --work /app/work --render-only
```

For an existing-SVG edit, prepare as above, copy `work/edit_plan.template.json` to `work/edit_plan.json`, fill its targeted operations and evidence, then use the dedicated finalizer instead of `run.py --render-only`:

```sh
python3 /skills/weekly-skill/edit_svg.py --case /input/case.json --out /app/output --work /app/work
```

Without `--prepare-only` or `--render-only`, the entry point performs both phases. Such an unreviewed run remains `incomplete`; this is intentional. A default invocation with an existing reviewed work directory resumes it instead of overwriting the review. `result.json` is written before rendering so failures leave an honest partial deliverable.

## Inputs and scientific review

- `case.json`: `case_id` (or `id`), `output_contract`, and referenced local material. Common field aliases are tolerated, but runtime contract keys are mirrored verbatim.
- `task.md`: drawing or editing instructions, canvas constraints, and target context.
- Materials: text, Markdown, JSON, CSV/TSV, PDF, existing SVG, and image references. PDF extraction uses `pdftotext` or PyMuPDF; SVG text nodes receive element locators. For image-only PDFs or raster images, the agent can create `work/transcriptions.json` as `{"records":[{"source_id":"source-001","text":"reviewed transcription","page":1,"method":"ocr_or_native_visual_review","reviewer":"harness_agent"}]}`. The derived source inherits the original hash and requires exact quotes; unreviewed or unmatched transcriptions are rejected.
- `work/panels.json`: four roles, one core sentence each, and 1–3 items. Relation items distinguish activation/causation, inhibition, binding/association, and transport. Measurement items retain source value text and units; bar length is recomputed from source values using only within-panel, same-unit normalized magnitude. A panel with no second source-supported entity sets `no_items_reason` (copied into `uncertainty`) instead of inventing content.
- `work/evidence.json`: `id`, `claim`, `source_id`, page/row/line/field locator, and exact quote. Only whitespace normalization is allowed during back-checking.
- `work/edit_plan.json`: existing-SVG edit mode only. Operations are `set_text`, `set_attribute`, `set_style`, or `remove_element`; every operation names an existing element ID, reason, and evidence IDs. The plan source hash must match the actual input, and untargeted identified elements must remain unchanged. For common SVG presentation properties, `set_style` also updates the same-named presentation attribute so fallback exporters render the requested style; both values are audited.
- `work/review.json`: records the native agent's source review and residual uncertainty. Existing-SVG edits additionally require `operations_confirmed=true`. This attestation does not override failed mechanical checks.

Illustrative item syntax (field names only; values must come from the actual case):

```json
{"id":"method-relation-1","kind":"relation","from":"Source entity","to":"Target entity","relation":"activate","evidence_ids":["ev-source-id"]}
{"id":"result-measurement-1","kind":"measurement","label":"Source group","value":42.0,"value_text":"42.0 arbitrary units","unit":"arbitrary units","evidence_ids":["ev-source-id"]}
```

## Quality gates for items (added in 1.1.0)

The preparation stage only auto-fills measured values; other panels start empty and must be filled from the source. Rendering refuses to report `complete` when any of these fails:

| Gate | Rule |
|---|---|
| Panel coverage | every panel has 1–3 items, or a non-empty `no_items_reason` (recorded in `uncertainty`) |
| No clones | no item label equals, prefixes, or is a long substring of its panel's core sentence (normalised, ≥ 16 compact characters and ≥ 50 % of the core length) |
| No fragments | concept and entity labels must be at least 10 compact characters and must not start with discourse markers (`the data`, `in this`, `however`, `we investigated`, `但`, `因此`, `同时`, `本研究`, …) |
| No repeats | item labels are unique inside a panel |

As a result, marking `review.json` as `reviewed` without curating the panels ends `incomplete` with the failing panel named in `review_summary.json` and on stdout. `SKILL.md` step 4 contains a worked panel pattern.

## Outputs

`/app/output` contains `graphical_abstract.svg`, `graphical_abstract.pdf`, `graphical_abstract.png`, `preview_gray.png`, `panels.json`, `encodings.json`, `graph.json`, `evidence.json`, `sources.json`, `data_map.json`, `layout_audit.json`, `export_report.json`, `change_log.json`, `review_summary.json`, `probe.json`, and `result.json` when the corresponding stages succeed. Existing input SVG is preserved as `source_original.svg` when supplied. Targeted edit mode also writes `edit_audit.json` with exact per-element before/after values and untargeted-element checks; its PDF/PNG retain the source canvas dimensions.

`review_summary.json` (also printed as `summary` by the entry point) is the text-only feedback channel: `case_status`, `items_per_panel`, `failed_required_checks`, `failed_details` (first six), `minimum_font_pt`, `whitespace_fraction`, `selected_font`, `pdf_fonts`, `font_family_match`, `export_backends`, `missing_information`, and one `next_steps` hint per failed check. An agent that cannot view images can iterate from this file alone.

`data_map.json` connects panel/core/item IDs to evidence records in creation mode, or edited SVG element IDs to exact operations and evidence in existing-SVG mode. Source hashes and case version are recorded in `result.json`; before/after hashes are retained when the agent edits drafts.

## Templates and reuse

Defaults are plain JSON and can be copied to `work/layout.json` (read at render time) or edited in `encodings.json` for per-case reuse.

| File | Field | Meaning (default) |
|---|---|---|
| `templates/layout.json` | `canvas.width_mm` / `height_mm` / `units_per_mm` | physical canvas (180 × 120 mm; 10 SVG units per mm) |
| | `margins.left/right/top/bottom` | canvas margins in SVG units (60 / 60 / 140 / 100) |
| | `panel.horizontal_gap` / `vertical_gap` / `header_height` | spacing between the four panels and coloured heading band (36 / 30 / 54) |
| | `panel.core_font` / `item_font` | font sizes in SVG units (25.5 / 25.0 → 7.09 pt minimum) |
| | `typography.title_font` / `role_font` / `footer_font` / `minimum_print_pt` | title 42, role 28, footer 25, floor 7 pt |
| | `export.png_dpi` | PNG density and metadata (300) |
| | `constraints.*` | whitespace ≥ 8 %, ≤ 3 items per panel, ≤ 6 colours, ≥ 12 % adjacent luminance |
| `templates/palette.json` | `colors.problem/method/result/conclusion` | four categorical accents (dark navy, teal, amber, lavender) |
| | `ink` / `muted` / `background` | neutral text and canvas colours (not data categories) |

Reading order is problem (left top), method (right top), result (left bottom), conclusion (right bottom). Four categorical accents have adjacent WCAG relative-luminance differences of at least 12 percentage points; neutral text/background colours are not data categories. Minimum text is 7 pt. The audit checks every text block's font size, clipping, text collisions, canvas bounds, and container bounds. Final whitespace verification uses the actual near-white raster fraction when available, with geometric panel spacing as a recorded fallback. Area encoding remains unused unless a source-backed sample size is explicitly added.

## Editing an existing SVG (targeted edit mode)

`edit_svg.py` never redraws the figure. It loads the input SVG with entity resolution and network access disabled, requires a unique ID for every operation, refuses to remove a root or nested identified element, and finally compares a before/after snapshot of every identified element. Each operation needs `op`, `id`, `reason`, `evidence_ids`, and for `set_text`/`set_attribute`/`set_style` a `value` (plus `name` for the latter two). Outputs: preserved `source_original.svg`, edited `graphical_abstract.svg`, `edit_audit.json` with per-operation before/after and presentation-attribute twins, and PDF/PNG at the original canvas size. A complete runnable example is in `example_edit/`.

## Reproducibility and determinism

Rendering from identical intermediate JSON produces a byte-identical SVG and PNG; only the PDF hash changes between runs because the PDF writer stamps creation metadata. Exporters are tried in a fixed order (`cairosvg`, `rsvg-convert`, `libreoffice`, `pymupdf-svg`); the first candidate passing PDF page size, embedded fonts, PNG pixel size, dpi metadata, and non-blank checks wins, and every attempt is listed in `export_report.json`. `result.json` records case hash, per-source SHA-256 and `probe.json` runtime facts.

## Dependencies and fallbacks

Core case parsing, intermediate JSON, SVG generation, and validation use the Python standard library. Source-preserving SVG edits use `lxml` with external entities and network access disabled. Real text measurement uses Pillow when available; CJK support is checked with fontTools when available. Font discovery uses fontconfig and system fonts. Export tries CairoSVG, `rsvg-convert`, LibreOffice, and PyMuPDF; PDF rasterisation uses Poppler or PyMuPDF. Pillow or PyMuPDF creates the gray preview. `probe.json` records actual modules, commands, versions, paths, and fonts for the running sandbox. Missing exporters or inspectors produce failed/not-checked verification, not false success. If `font_family_match` is `false` the PDF still embeds its fallback font, and `review_summary.json` adds a `next_steps` hint to install CairoSVG / rsvg-convert / LibreOffice or pass `--font`.

## How to verify gain (self-check protocol)

This is a checklist a reviewer can rerun on any case; it makes no claim about official scores.

1. **Without the Skill**, ask an agent to produce the figure directly (free-hand SVG or a PNG). Record: whether an editable SVG exists, whether every number/entity has a verbatim source quote with a locator, whether labels were clipped or fonts substituted, and whether a gray preview was checked.
2. **With the Skill**, run prepare → fill panels → review → render and read `result.json` / `review_summary.json`. The same facts are printed mechanically: number of verification checks (28 in creation mode, 22 + contract coverage in edit mode), failed required checks (must be 0 for `complete`), `items_per_panel`, `minimum_font_pt`, `whitespace_fraction`, `pdf_fonts`, `font_family_match`, `export_backends`.
3. **Comparable evidence**: the synthetic example in `examples/` runs offline in seconds. Marking review without editing yields `incomplete` with three named empty panels — the gate catches the same "core-sentence copy / fragment card" output that a free-hand baseline typically produces. Re-running the render twice shows byte-identical SVG/PNG.
4. State limits honestly: the protocol measures structural traceability, layout gates, and export facts, not aesthetic preference or scientific truth, which still require human/LLM review.

## Result states and limitations

- `parse.status`: whether case/source input could be parsed.
- `case_status=complete`: all required scientific, evidence, layout, editability, and export checks pass and review is recorded.
- `incomplete`: artifacts exist but a required check or inspector remains unresolved (including any open quality gate above).
- `blocked`: required input, output-contract mapping, readable scientific material, or a required panel is unavailable.
- `failed`: an unhandled runtime error occurred; the exact reason is preserved.

A source limitation belongs in `uncertainty`; a required missing field belongs in `missing_information`. Neither may be replaced with fabricated content. The Skill renders the scientific judgement supplied by the reviewing agent; heuristic draft selection alone is not considered adequate.

## Minimal synthetic examples

See `examples/README.md`: creation mode (`examples/case.json`) with illustrative outputs in `example_expected/`, and targeted edit mode in `example_edit/`. All entities and numbers there are explicitly fictional and are not formal test answers or benchmark results.

## Maintenance

Single-directory Skill with no build step: edit `lib/*.py`, bump the version above, and re-run the two synthetic examples before any change is shipped. Entry points return exit code 1 only on unhandled exceptions; every check failure is recorded in `result.json` with a concrete reason. Issues found while running a case should be fixed in the intermediate JSON first; only change code when the same check fails for a source-faithful input. No separate license file is bundled with this submission package; contact the author before redistribution.
