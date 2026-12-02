# Quality gate — ref

Load when: about to hand over any substantial deliverable (model, drawing set, render, photo edit, concept sheet, projection content, prompt set, script, page, config change), or the user asks "check it / review / rate it / is it good / make it better".

Substantial = created or changed a file, model, drawing, catalogue or setting, or took more than 3 edit/tool steps. Quick answers and explanations skip the gate. **Inspect first, score second: a rating without evidence is worthless.**

## The loop (max 2 improvement rounds unless asked for more)
1. **Bar:** one line: what the brief asked + what a senior professional would expect.
2. **Inspect the real output** with the medium's check below. Look at it; do not reason about what it "should" be. Tool success is not acceptance.
3. **Critique:** set the output beside the brief AND the client's references (side by side when visual). What did I overlook? What would a demanding client criticise first? List the 3 weakest points ranked by impact, each specific ("sofa 300 mm too close to TV wall", not "spacing could improve").
4. **Fix** what is clearly in scope and safe. Direction, scope, cost changes or anything irreversible: propose, do not do.
5. **Re-inspect.** Another round only if a fix broke something or a big gap remains.
6. **Report** with the block below.

## How to inspect each medium
| Medium | Inspect with | Must check |
|---|---|---|
| 3D (Rhino / Grasshopper) | context query, viewport capture (read visible-object count, scene bbox, camera), a scene audit script | units and scale vs brief, layers/naming, invalid/open objects, duplicates |
| Render-engine readiness (e.g. D5) | prep report | materials per layer, normals, scale, sync-ready, no materials only on hidden layers |
| SketchUp | exported scene image + placement/ergonomic QA scripts | tags, components vs loose geometry, clearances and heights, materials |
| AutoCAD | plot to PDF/PNG, layer and dimension queries | dimension accuracy, layer + lineweight standard, text heights, title block |
| Lightroom | read back develop settings, look at an exported preview | neutral whites, verticals, no clipped highlights, consistency across the set |
| Images / renders / AI output | open the file and look | brief match, artifacts, hands/text, lighting realism, composition |
| Video / projection | contact sheet of frames at **delivery resolution** (one per beat), flash check, loop wrap (last-to-first difference <= a normal step), `ffprobe -count_frames` on masters | line weight >= 3 px at full res, no dead/black gap > 2 s unless intended, palette, frame count |
| Any edit to a desktop app | read back app state (ids, counts, settings) vs baseline; confirm a checkpoint existed | nothing half-applied, no duplicates after a timeout |
| HTML / sheets | browser screenshot desktop + mobile | hierarchy, spacing, type, overflow, links |
| Scripts | run on a safe sample, read the output | errors, edge cases, Windows paths, shell-version pitfalls |
| File operations | re-list, re-count, compare sizes/hashes | nothing lost, totals reconcile |
| Agent/config setup | parse frontmatter, confirm it loads and runs | no duplication or conflict, kept lean |
If there is no way to inspect: say so; the score is **provisional**, max 7.

## Scoring
Criteria (use those that fit): brief fit, craft, design quality, practicality, reliability. For interior design critique use a /40 design rubric converted to /10.
Calibration: **5** works but generic; **7** solid professional; **8** client-proud; **9** portfolio-grade AND verified; **10** almost never, needs a stated reason. An honest 6 with a path to 8 beats a fake 9.
- **8+ needs evidence.** A screenshot alone never justifies 8+: pair it with data (counts, dimensions, settings, file checks). No evidence = provisional, max 7.
- Never bend the brief to raise the score. If the work is already excellent, say why more changes have diminishing returns instead of changing things to show effort.
- If the previous version was rejected, the new score starts from why it failed (quote the words) and the critique must show each failure point fixed.
- Do not default to generic output: tie each decision to this project's brief, references, scale, client and site; if a choice is a template default, say so and offer the better specific option.

## Report: this ONE block replaces the usual closing status table
```
QUALITY GATE
Score: X/10  [verified | provisional — why]
Evidence: what was actually inspected
Fixed this pass: ...
Weakest remaining: 1) ... 2) ... 3) ...
Next level: 1-2 concrete upgrades (what + why it raises the score)
Needs you: anything only the user can do (or "nothing")
```

## Independent review (high-stakes handovers: client delivery, final renders, drawing sets, config changes)
A fresh-eyes reviewer without app access needs evidence on disk first: viewport capture, exported scene PNG, plot PDF, small JPEG export, browser screenshot. Give it the brief + paths, then reconcile its verdict with yours before reporting. State exactly what could not be checked.

On Claude Code hosts the full skill `quality-gate` is installed — prefer it; this ref is the portable digest.
