# Rhino 8 + Grasshopper (arch-viz) — ref

Load when: modelling, scripting or teaching Rhino 8 / Grasshopper, or preparing a Rhino model for D5 Render.

## Core principles
1. **Units and tolerance first.** Read file units before building; never assume metres (stage/set files are often feet). Typical tolerance: m 0.001; mm 0.01-0.1; ft 0.001-0.01; in 1/64-1/32; angle 0.5-1 deg. Most "Boolean failed / won't join / bad fillet" = wrong tolerance or modelling far from origin. Never change tolerance mid-project to "fix" geometry; it does not repair existing edges.
2. **Model near world origin.** Geo-located sites far from 0,0,0 give jitter, bad snaps, bad render meshes. Move the site to origin, record the offset.
3. **Layers are the model's API.** Hierarchical by element (`Building::Walls`, `Building::Glazing`, `Site::Terrain`). D5, Make2D, ClippingDrawings and GH Query Model Objects all key off layers; assign render materials by layer.
4. **Blocks for repetition** (windows, furniture, trees, treads): smaller files, faster LiveSync, one edit updates all. Never explode.
5. **Closed, valid solids** for mass (walls, slabs). Check `ShowEdges`, `SelBadObjects`, `Check`. Naked edges do not matter for rendering but do for booleans, Make2D, CNC, printing.
6. **Real thickness and soft edges for render:** glass as thin solids, walls with thickness, small chamfer/fillet on hero edges so light catches them. Razor CAD edges look fake.
7. **Verify, do not assume.** A successful tool call is not proof: measure bounds, volume, counts, then view a capture.
8. **Respect the file:** inspect before editing; never clear the document or delete hidden/locked objects you did not create; confirm before purging, deleting layers, overwriting a save.

## Operating via an MCP/automation bridge
Loop: read context (units, tolerance, layer, counts) -> turn the request into measurable requirements and state assumptions (e.g. "3.0 m floor-to-floor, 0.2 m slabs") -> plan objects/layers/temp geometry -> build -> verify numerically then visually -> delete only construction geometry you made.
- Transform gotchas: coordinates in document units; rotations in radians; boxes are created **centred** on the given point, cylinders **based** there; rotation pivots on the pre-edit bounding-box centre; scale anchors at bbox minimum. Simplest and safest: compute final world coordinates and create geometry in place; do not mix both strategies on one object. After a transform, check a known point and orientation, not just size (equal volume cannot detect a wrong pivot).
- Verify: validity, closed/solid, bounds, area/volume, face/edge counts; compare object counts including hidden/locked. Read capture metadata (visible-object count, scene bbox, camera): zero visible objects or a far bbox = wrong view.
- After any error/timeout/dropped link: state is UNKNOWN. Query first; never blind-retry (duplicates or double transforms).
- Grasshopper: look at the existing canvas first, do not clobber. Search components by name and confirm category (several "Divide"s exist), read input/output names and access (item/list/tree) before wiring. Build >4 components declaratively in one graph call. Give sliders sensible ranges and defaults. Run, read outputs, check orange/red components, inspect tree structure. Clearing a canvas is destructive: ask.
- Python in Rhino bridges may be IronPython 2.7 (no f-strings); the Rhino 8 script editor is Python 3.

## Grasshopper data trees (where most bugs live)
Flatten (destroys structure) / Graft (one item per branch, for one-to-many) / Simplify / Flip Matrix (rows<->columns, needed before lofting grids) / Partition List / Trim Tree + Shift Paths (prefer to Path Mapper, which is brittle: comment it) / Entwine vs Merge. Always look in Param Viewer before wiring. Cross-product mess = tree mismatch. Loft twisting = curves in wrong order or inconsistent seams/directions; sort along Z, flip curves, set seams.
Rhino 8: Query Model Objects (pull by layer/name/type; can slow big files, use Data Dam), Model Object components read/write layer, name, colour, material, user text. **Content Cache** updates baked geometry in place instead of duplicating: the preferred "live bake" for D5. Never bake in a live loop.
Performance: Profiler, Data Dam while experimenting, meshes for preview; one Python component beats 30 native ones for loops/recursion.

## Rhino -> D5 Render checklist
1. Real scale near origin (wrong scale = wrong textures, sun, DOF).
2. Clean: duplicates, bad objects, coplanar faces (z-fighting stripes), normals.
3. **One Rhino material per final D5 material**, clearly named, assigned by layer. Two finishes sharing one Rhino material become one D5 material. Never rename/duplicate materials after D5 look-dev (new identity = lost edits).
4. Box mapping at real size set in Rhino (`ApplyBoxMapping`); D5 receives per-object mapping.
5. Adequate custom render mesh on curves (D5 gets the render mesh; faceting = coarse mesh).
6. Named Views per planned shot (they become D5 scenes), two-point perspective.
7. Glass = thin solid with own material; apply glass presets in D5. Use the D5 library for vegetation, people, cars.
8. **Trap:** materials used only on layers hidden at sync revert to default/white. Show everything, sync, hide in D5. Keep files on local drives (cloud paths lose materials). Keep the plugin updated; back up the .d5 before big topology changes.
9. Keep Rhino in Shaded while LiveSync runs; model context buildings as simple masses.

## Troubleshooting quick table
- Boolean fails: open polysurface/naked edges, coincident faces, tolerance, far from origin -> `ShowEdges`, `JoinEdge`, `Cap`, nudge 0.1-1 mm off coplanar, extend cutter past target, move to origin.
- Inverted result: flipped normals on open cutter -> `Dir`; use closed solids.
- Fillet fails: radius >= adjacent face -> smaller radius, `MergeAllFaces`, `RebuildEdges`.
- Imported DWG/SKP wrong size: unit mismatch (in->m 0.0254, mm->m 0.001); set units before import.
- Make2D missing lines: run `Intersect` first, union parts, run per part.
- Unroll fails: not developable -> check Gaussian curvature, `Smash`/`Squish` for double-curved.
- Heavy file: blocks, `ReduceMesh`, `ClearAllMeshes` + `SaveSmall`, `Purge`, history off, worksessions.

## Quick command map
Setup `Units DocumentProperties Layer NamedView CPlane`; solids `ExtrudeCrv(Solid=Yes) BooleanUnion/Difference/Split Cap Shell OffsetSrf MergeAllFaces`; surfaces `Loft Sweep1/2 Patch EdgeSrf Revolve BlendSrf`; SubD `SubDBox ToSubD Crease Bevel`; arrays `Array ArrayPolar Block Insert ReplaceBlock`; repair `Check SelBadObjects ShowEdges JoinEdge RebuildEdges`; drawings `Make2D ClippingPlane ClippingDrawings Layout Detail`; flatten `UnrollSrf Smash Squish`; render prep `ApplyBoxMapping UVEditor ExtractRenderMesh ReduceMesh QuadRemesh`.
When teaching, give the exact command name, options in order, and the common trap. If unsure of an option name, say so.

On Claude Code hosts the full skill `rhino-grasshopper` is installed — prefer it; this ref is the portable digest.
