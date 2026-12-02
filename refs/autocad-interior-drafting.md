# AutoCAD interior drafting — ref

Load when: producing, checking or automating interior working drawings (plans, elevations, ceiling, electrical, joinery) in AutoCAD/DWG/DXF.

## Rule 0: never invent a dimension
A plausible guess is worse than a blank. List every missing dimension (walls, heights, openings, sills, beams, fixtures, furniture) and ask, or issue a **site-measurement sheet** (numbered tags on a key plan + fill-in table). If derivation is authorised, record each derived value and its basis in a **Dimension Register** (mm), tagged `SITE / CLIENT / BROCHURE / DERIVED / TBC`; show `DERIVED`/`TBC` on the sheet. Sale-plan sizes are carpet-ish clear sizes with wall thickness unstated: say so on the sheet.

## Workflow
1. Inputs: approved plan, client layout, photos, measurements. Photo log: photo # -> room -> observation (beams, columns, sills, platforms, switchboards).
2. Dimension Register = single source of truth.
3. Route: scripted geometry (Python/ezdxf -> DXF -> open in AutoCAD, layouts, DWG, plot PDF; re-run when a dimension changes) for full sets; live entity calls for small edits (each call is a round trip, batch via LISP above ~50 entities); Grasshopper for parametric jaali/fluting/panels.
4. Model 1:1 in mm, `INSUNITS=4`; never scale geometry to fit paper. Fixed origin at a building corner; rotate the north arrow, not the plan.
5. QA: render every sheet to an image and look. No text over walls/other text; chain dims sum to overall; room sizes match register; every door swing, window, beam (dashed, with depth), sill, FFL/FC level shown; nothing under the title block. Status "for approval / not for execution" until site-verified.
6. Deliver DWG + DXF, multi-page PDF, PNG previews, generator script, open-questions list.
Honesty: scale, date, revision, status on every sheet. Beams/columns/slab/wall removal are drawn as existing; any change needs a structural engineer. Quote standard dimensions as "practice range", not code.

## Layers (AIA/NCS-style) and lineweights
A-WALL (cut walls, 0.50) / A-WALL-PATT (poche, 0.09) / A-COLS (0.50) / S-BEAM (beams above, DASHED, 0.25) / A-DOOR + A-GLAZ (0.25) / A-FURN new vs A-FURN-EXST existing (0.25/0.18) / A-CLNG (false ceiling) / E-LITE E-POWR E-SWCH (0.18) / A-FLOR-PATT (0.09) / A-ELEV, A-ELEV-UNIT / A-ANNO-DIMS, -TEXT, -NOTE (0.18) / A-ANNO-TTLB (0.35) / A-VERIFY (TBC markups).
Hierarchy (plan): cut walls 0.50-0.70 > openings 0.35 > furniture 0.25 > hatches 0.09-0.13 > text/dims 0.18. Elevations: section cut 0.50, unit outlines 0.35, shutter lines 0.18. Drive lineweight ByLayer with one master CTB; avoid TrueColor entities if you rely on colour-to-pen mapping.

## Text, dims, scales, layouts
- Plotted text heights: sheet title 5.0, drawing title 3.5, room names 3.0, notes/dims 2.0-2.5, minimum 1.8 mm. Model-space height = plotted height x scale (1:50, 2.5 mm -> 125).
- Dims: architectural tick, text above line, 0 decimals, ext offset 1-1.5, ext beyond 1.25. Chain per room + overall string; vertical dims in elevations (FFL, sill, door head, beam soffit, FC, slab). Pick ONE method per drawing: traditional (DIMSCALE = scale) or annotative (DIMSCALE 1). **Check `DIMLFAC=1`**: a wrong value makes dims lie (3500 shown as 350000).
- Scales: key plans 1:100, overall plan 1:50 (A3), room plans/elevations 1:25-1:50, joinery 1:10-1:20, edge/shutter sections 1:5-1:2.
- One layout per A3 landscape sheet; title block as attributed block (project, sheet no, title, scale, date, rev, status); viewports locked; `PSLTSCALE=1 MSLTSCALE=1 LTSCALE=1` so dashes plot right.
- Conventions: existing grey/thin, new full weight, demolition dashed red (engineer sign-off). Door: quarter arc + leaf; sliding: double line + arrows; window: three lines in wall band. Level tags: FFL +/-0, beam soffit, FC (e.g. +2900), slab level. North arrow + key plan on every plan sheet; revision cloud + delta.

## Typical A3 residential set
Cover/index/notes -> concept sheet -> measured existing plan (1:50, beams dashed, levels) -> furniture layout (clearances, swings) -> setting-out dims -> room enlarged plans (1:25-30) -> wall elevations A,B,C,D (stand in the room; A = entry wall, then clockwise; key on plan) -> false ceiling/RCP -> electrical (module count, heights, 5/15/20 A, USB, data, TV, AC, geyser, chimney) -> flooring/wall finish (pattern start, thresholds, skirting) -> joinery details (1:10-1:20, sections 1:5) -> plumbing/toilet details if in scope.

## Joinery detail checklist (per unit)
Front elevation with shutter splits and hinge side, loft line, plinth 75-100; plan with depth, carcass 18 mm BWR/BWP (BWP in wet zones), back 8-9 mm (18 with ventilation on external walls); section with shelves, hanging rod (long hang 1600+, short 1000), drawers; internal layout (pull-outs, saree rack, locker); material/finish tags, edge band, hardware schedule (soft-close hinges, channels, lift-ups); fixing via ply battens, scribe gaps 10-15 mm to walls/ceiling; stop or notch the loft at beam soffit and show it; profile-light and cut-out routing.
Practice ranges (mm): kitchen counter 815-915 (depth 600-660), wall units 300-350 deep with underside 600-650 above counter, wardrobe depth 600-700, height 2100-2400 + loft 450-600, king bed 1800x1950-2000, queen 1500x1950, study table 600 D x 750 H, TV unit 350-450 D, shoe rack 300-350 D, door height 2100, passage >=900, bed clearance >=600, dining pull-back 750-900.

## Standard notes block
All dims in mm; do not scale from drawing; verify on site before fabrication; no cutting beams/columns/slab without structural engineer (and society NOC where applicable); wet areas BWP ply/WPC only, keep waterproofing, check for concealed plumbing before drilling; electrical per IS 732 by a licensed electrician, points indicative until finalised.

## Automation gotchas
Check backend status first (live AutoCAD vs headless ezdxf). A loaded AutoLISP dispatcher is per drawing: confirm it is loaded in the ACTIVE document (`(type c:fn)` returns `SUBR`) or add it to the Startup Suite. Plot, offset/fillet/chamfer and undo need live AutoCAD; block definition may be headless-only. Prefer real ActiveX/COM methods over `SendCommand` for bulk work.

On Claude Code hosts the full skill `autocad-interior-drafting` is installed — prefer it; this ref is the portable digest.
