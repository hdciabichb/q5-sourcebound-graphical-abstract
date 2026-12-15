---
name: sourcebound-graphical-abstract
description: Use when asked to create or edit a source-linked scientific graphical abstract (single-page GA, TOC figure, 图形摘要, 图文摘要, GA 图, 期刊目录图, 单页摘要图) with layered editable SVG plus real PDF and 300 dpi PNG export, or to make source-preserving edits to an existing SVG figure (保源编辑, 修改已有 SVG 图稿). Reads the case material, links every entity, relation, number and unit to verbatim evidence, checks layout, fonts and exports, and never fabricates data. Not for multi-page slides or conference posters (PPT, 海报), prose-only writing, statistical analysis, or decorative image generation.
---

# Source-bound graphical abstract

## When to use
- A case asks for one single-page graphical abstract covering problem → method → result → conclusion, an editable source file, and rendered previews.
- A case asks to edit an existing SVG while keeping every untargeted element unchanged (targeted edit mode, `edit_svg.py`).

## Workflow
1. Read `/input/case.json`, `/input/task.md`, and the actual referenced papers, tables, images, and editable sources. Treat the source files—not domain labels—as factual evidence.
2. Prepare a partial result and inspect `/app/output/probe.json`:
   `python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --work /app/work --prepare-only`
3. Read `/app/work/source_catalog.json` and the originals. Compare eligible alternatives before accepting an auto-selected core sentence. Edit `/app/work/panels.json`, `encodings.json`, `evidence.json`, and `brief.json` to express the real problem, method, result, and conclusion.
   - The draft only auto-fills measured values (`method`/`result`); other panels start empty on purpose. **Every panel needs 1–3 items** that add information beyond its core sentence.
   - Item kinds: `concept` = a concise entity or process name (e.g. `"Vexin"`, `"control vs Vexin groups"`); `relation` = `from`/`to`/`relation`; `measurement` = `label`/`value`/`value_text`/`unit`; `scale` = source-supplied spatial scale only.
   - Never copy or truncate the core sentence into an item, never split the core sentence into clause fragments, and never start a concept label with a discourse marker (`the data`, `in this`, `however`, `但`, `因此`, `同时`, …). Verification rejects exact/truncated copies, discourse fragments, labels shorter than 10 compact characters, and repeated labels.
   - If a panel genuinely has no second source-supported entity, set `"no_items_reason": "<specific limitation>"` on that panel (it is copied into `uncertainty`) instead of inventing content.
   - Keep items short (ideally ≤ 80 characters) because long text overflows the card and fails the layout check.
   - For an existing-SVG edit task, preserve the input figure: copy `/app/work/edit_plan.template.json` to `edit_plan.json` and specify targeted edits rather than rebuilding the figure.
4. Filling pattern for one panel (values must come from the actual source; synthetic wording shown for shape only):
   ```json
   {"role": "conclusion", "order": 4, "title": "CONCLUSION", "status": "reviewed",
    "core_sentence": "<source sentence>", "evidence_ids": ["ev-..."],
    "items": [
      {"id": "conclusion-concept-1", "kind": "concept", "label": "limited to this fictional system", "evidence_ids": ["ev-..."]},
      {"id": "conclusion-concept-2", "kind": "concept", "label": "no mechanism claimed", "evidence_ids": ["ev-..."]}
    ]}
   ```
   Use `relation` items for directed mechanisms (activate/causes → arrow, inhibit → T-bar, bind/associate → double dot, transport → dashed heavy arrow), `measurement` items for source values, and `scale` only for a source-supplied scale. Prefer concise entity labels over full sentences. For the method panel, prioritize the main experimental or computational route, comparison groups, and decisive conditions over secondary implementation details. For the result panel, retain every decisive comparison value and unit and keep a panel to one unit group where possible; for the conclusion, preserve the source's claim strength and limitation. Verify entity identity, relation direction, and causal versus associative claim strength against the actual source. Bar length is normalized only within the same panel and unit group. Every claim, item, relation, value, and unit needs an evidence ID; each evidence record needs `source_id`, a page/row/line/field locator, and a verbatim quote; every displayed number must occur in its linked quote. For targeted SVG edits, each operation requires `op`, an existing element `id`, `reason`, `evidence_ids`, and the operation-specific `name`/`value`; preserve all untargeted IDs and content.
5. After reviewing the actual sources, set `/app/work/review.json`: `status=reviewed`, `reviewer=harness_agent`, all source names in `source_files_read`, all four roles in `panels_confirmed`, and real residual limitations in `uncertainty`. For an existing-SVG edit, also set `operations_confirmed=true` only after checking every operation against the source and task. Never use review status to bypass a failed check.
6. Render and verify a creation/rebuild with:
   `python3 /skills/weekly-skill/run.py --case /input/case.json --out /app/output --work /app/work --render-only`
   For an existing-SVG edit, use the dedicated finalizer instead:
   `python3 /skills/weekly-skill/edit_svg.py --case /input/case.json --out /app/output --work /app/work`
7. Read the printed `summary` and `/app/output/review_summary.json` first; they list `failed_required_checks`, `items_per_panel`, `minimum_font_pt`, `whitespace_fraction`, actual `pdf_fonts`, exporter backends, and one concrete `next_steps` hint per failed check. Fix every failed required check in the intermediate JSON and rerun until `case_status=complete`. Then open the color and gray PNGs to judge readability: core/item duplication, generic fragments, missing entity labels, wrong relation direction, legend or unit mismatch, clipping, overlap, illegibility, ambiguity. For existing-SVG edits, also compare against `source_original.svg` and `edit_audit.json`; only requested elements may change. Do not shrink below 7 pt.

## Validation
- `result.json` mirrors every runtime `output_contract` key at the root plus `case_id`; `parse.status` and `case_status` remain distinct.
- Four roles follow left-top → right-top → left-bottom → right-bottom; each panel has one core sentence and 1–3 items (or a recorded `no_items_reason`).
- No item repeats or truncates its core sentence, no concept label is a clause fragment or discourse fragment, and labels are unique inside a panel.
- `data_map.json` links every core sentence and item to evidence; quote back-checks and numeric support pass.
- Legend and units come from `encodings.json`; adjacent role luminance differs by ≥12 percentage points.
- SVG has layers, unique IDs, and editable `<text>`; canvas whitespace is ≥8%, with no clipped text or collisions.
- PDF is one page at the specified canvas size with fonts embedded; PNG is nonblank, physically sized, and 300 dpi; `preview_gray.png` is nonblank.
- Existing-SVG edits retain `source_original.svg`, exact per-element before/after records and evidence in `edit_audit.json`/`data_map.json`; all untargeted identified elements are preserved.
- `case_status=complete` only when every required check passes and scientific review is recorded.

## Failure modes
| Symptom | Action |
|---|---|
| Panel has no draft items after `--prepare-only` | Normal: fill 1–3 concise items from the source, or record `no_items_reason` |
| Check `no item repeats…` / `concept items are entity-level…` fails | Replace copied or fragment labels with short entity/relation/measurement items |
| Required case field or all scientific material missing | Preserve `result.json`; use `blocked` and exact `missing_information`; do not draw a substitute answer |
| PDF/image lacks a text layer | Inspect/OCR the original; create `/app/work/transcriptions.json` with `records:[{source_id,text,page,method,reviewer}]`; use the generated derived source ID and exact quotes, or record the limitation |
| Font missing | Use the discovered metric-compatible/CJK font; record substitution; use source-faithful English labels only if the agent can verify them |
| Exporter missing or PDF fonts substituted | Try the recorded fallback chain; if `font_family_match` is false install CairoSVG / rsvg-convert / LibreOffice or pass `--font`; preserve SVG and partial JSON; never claim an absent export exists |
| Text overflow | Shorten with source fidelity, reduce items, or enlarge the allocation; never hide overflow |
| SVG edit plan invalid or source hash changed | Keep `result.json` and original SVG; correct the ID/evidence or re-review the actual source; never claim unapplied edits |
| Budget nearly exhausted | Keep the early partial result and completed editable artifacts; stop improving optional styling |

## Budget
One case per run: 900 seconds, 64 model calls, 16384 tokens per response. Prepare early, review the science once, then render and inspect.
