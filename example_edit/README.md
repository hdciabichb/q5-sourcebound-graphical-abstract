# Minimal targeted-edit example (synthetic)

**Example only.** The SVG, source sentences and task are fictional and contain no real data. They are not a formal case, a prepared answer, or a benchmark result.

This folder shows the existing-SVG edit mode (`edit_svg.py`): two text elements are edited, every untargeted element of the input SVG is preserved, and the edited figure is exported to PDF / 300 dpi PNG.

Files:

| File | Purpose |
|---|---|
| `case/case.json`, `case/task.md`, `case/source.txt` | The example case, task instruction and source sentences |
| `input.example.svg.txt` | Synthetic source figure with stable IDs (`title`, `label-a`, `label-b`, ...). Copy it into `case/input.svg` before running; the package ships text resources only, and keeping the template outside `case/` keeps the source numbering stable (`source-001 = input.svg`, `source-002 = source.txt`) |
| `edit_plan.example.json` | Two `set_text` operations with reasons and evidence IDs, including the matching `source_id`/`source_sha256` |
| `evidence_records.example.json` | The two evidence records cited by those operations |

Steps (run from the Skill directory):

```sh
# 0. materialise the SVG input
cp example_edit/input.example.svg.txt example_edit/case/input.svg

# 1. Prepare editable work files and the edit-plan template
python3 run.py --case example_edit/case/case.json \
  --out /tmp/edit-out --work /tmp/edit-work --prepare-only
```

`/tmp/edit-work` now contains `edit_plan.template.json`, `evidence.json`, `review.json`, `panels.json`, `encodings.json`, `brief.json`, and `sources.json` numbering `source-001 = input.svg`, `source-002 = source.txt`, `source-003 = task.md`.

```sh
# 2. Agent edits (three things before finalizing):
#    a) append the records from evidence_records.example.json to /tmp/edit-work/evidence.json
#    b) copy edit_plan.example.json to /tmp/edit-work/edit_plan.json
#    c) set /tmp/edit-work/review.json to:
#       {"status":"reviewed","reviewer":"harness_agent",
#        "source_files_read":["input.svg","source.txt","task.md"],
#        "panels_confirmed":["problem","method","result","conclusion"],
#        "operations_confirmed":true,"notes":[],"uncertainty":[]}

# 3. Apply the plan and export
python3 edit_svg.py --case example_edit/case/case.json \
  --out /tmp/edit-out --work /tmp/edit-work
```

Expected result (tested on the authoring machine with the PyMuPDF fallback export): stdout reports `"case_status": "complete"`, `edit_audit.json` lists both `set_text` operations with exact before/after values, `source_original.svg` has the same SHA-256 as `case/input.svg`, and all untargeted element IDs are unchanged. If an operation targets a missing ID, changes an untargeted element, or cites an unresolved evidence ID, the run fails and `result.json` keeps the original figure and records the reason instead of claiming the edit was applied.
