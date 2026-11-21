# Retopology for game assets (portable ref)

Load for any retopo / remesh / "make it game ready" / topology-quality / UV-bake-LOD-collision-UE5
question. On Claude Code hosts with the `game-retopo` skill installed, use the skill: it has the
headless Blender + hython scripts and the grader. This file is the host-independent knowledge.

## Core idea
Accuracy comes from routing each asset to the right method and grading the result with numbers,
not from a smarter remesher. No studio publishes pass/fail numbers for game retopo: thresholds are
proposals calibrated on known-good / known-bad meshes.

## Routes
| Route | When | Method |
|---|---|---|
| humanoid wrap | humanoid + a good template (MetaHuman archetype, CC0 human base) | Houdini Topo Transfer (free, headless) or R3DS Wrap; keeps UVs/weights/blendshapes |
| creature auto-quad | deforming, no matching template, quadrupeds | Quad Remesher and Houdini Quad Remesh with density map + joint-band guides; grade both, keep the better |
| garment | separate cloth | even auto-quad, single layer, manifold, welded |
| prop (Nanite) | static, opaque/masked, UE5 only | no retopo: clean + decimate + UVs |
| prop (classic) | static, engine without Nanite / VR / translucent | budget, bake, LODs, UCX collision |
| hard surface | kitbash/CAD | bevel silhouette edges + weighted normals, bake the rest; tris OK |
Nanite: no morph targets, cloth, grooms, translucency (Epic staff, Aug 2026) -> faces/cloth never Nanite.

## Prep by source
AI meshes (Tripo/Hunyuan/Meshy): normalise scale, feet z=0 -> delete small loose parts, merge ->
split garments from body -> voxel/VDB rebuild (1-2 mm faces, 4-8 mm bodies; destroys UVs) -> light
smooth -> decimate to ~200k even tris -> quads -> rebake/reproject texture from the original.
Both QR and Houdini Quad Remesh fail on needle triangles. Scans: keep full res as bake source,
work at ~1M tris, de-light. Sculpts: retopo per subtool.

## Topology rules (gradeable)
- Hinge joints >= 3 loops, tighter on the crease side; forearm >= 3 rings elbow->wrist.
- Shoulder: deltoid loop + armpit 3-pole. Hip: waist loop splits into legs via a pole pair.
- No 6+ valence verts; 3/5-poles off bending lines; >= 98% quads deforming; 0 n-gons at export.
- Face: eye + mouth rings, nasolabial line, poles never on lid/lip edge, mirrored canthi/corners.
- Tails 3-4 loops/joint if prehensile, 1-2 rigid. MetaHuman From Template = exact archetype topology.
- Budgets (Epic MetaHuman): head 24k verts LOD0 (12 influences), body 30.5k (8), hair cards 30k.

## Grader metrics (what to measure)
Face types, valence histogram, irregular %, non-manifold / flipped / degenerate, scaled Jacobian
(Cubit: 0.5-1 fine, <0 folded), two-sided surface distance to the source (% of bbox diagonal),
closed edge loops per joint band (from the skeleton), poles in joint bands, posed deformation
(bend each joint, measure limb radius kept, folded faces) scored as a DIFFERENCE vs the rigged
reference posed identically (plain LBS has its own artefacts), skin weights (<= 8 influences,
normalised), UV flips/overlaps/padding, texel-density spread in octaves.
Measured lessons: guided QR fixed elbows/knees (9 -> 15+ loops, 0 poles) but humanoid
shoulders/hips stayed bad -> wrap humanoids. On an AI creature QR beat Houdini Quad Remesh
(H22 left n-gons, non-manifold edges, degenerate faces).

## Tool facts
- Quad Remesher settings file: TargetQuadCount, CurvatureAdaptivness, ExactQuadCount,
  UseVertexColorMap, UseMaterialIds, UseIndexedNormals, AutoDetectHardEdges, symmetry =
  `SymAxis=X` + `SymLocal=1`. Density map multiplies the target. Curve guides still WIP: use
  material/face-set borders as loop guides.
- Topo Transfer: template must be manifold; landmarks as points with a `landmark` label on inputs
  3/4; Non Linear solver for big pose gaps; Geometry Constraints for eyes/teeth/nails; finish with
  project-to-surface + tangential relax. Too many landmarks over-constrain.
- R3DS Wrap: $50/mo / $360/yr, CLI only - rent for a hard case, not a dependency.
- Blender: vertex-group removal reindexes groups - remove by name; weight-paint ops act on the
  selection only; glTF stores triangles (grade .blend/.fbx/.obj).
- SMPL/SMPL-X are non-commercial. MetaHuman usable in any engine since UE 5.6 (free < $1M).

## UE5 chain
- Split UVs at hard edges; padding 8 px @2K, 16 px @4K; texel density 10.24 px/cm FP, 5.12 TP.
- Bake: triangulate once, MikkT, bake, export that triangulation; cage encloses the high; 16-bit
  normals; Blender normals are OpenGL, UE wants DirectX (flip green).
- LODs: UE Skeletal Mesh Reduction (remaps morphs); offline only to lock seams.
- Collision: UCX_<RenderMesh>_## convex hulls in the same FBX; CoACD > V-HACD (slower).
- Export characters as FBX: UE's glTF importer truncates skin weights to 4/vertex.
- Interchange 5.5-5.7 regressions (normals discarded, bind pose from frame 0, morph + T0 crash,
  UCX broken in 5.5): legacy importer via `Interchange.FeatureFlags.Import.FBX 0`.

## UVs (research 2026-11-22)
- Flattening is solved and free (Blender 4.3+ Minimum Stretch/SLIM, Houdini UV Flatten 3.0 takes
  any seam edge group); the open problems are where to cut and how to judge. Fully automatic seams
  fail on organic shapes (Blender ~1360 charts/mesh, Smart UV makes hundreds of tiny islands);
  learned seam models (PartUV, SeamCrafter, SeamFlow) have no public code yet.
- What works: seams from anatomy. Parts from dominant skin weight (unnamed auto-rig bones: chains
  between branch points), part borders as rings, b-1 cheapest-path cuts per part (cost = length x
  camera visibility x convexity), Minimum Stretch, then cut wherever an island is squeezed below
  half density (finger/toe/claw tips). Measured: 13 islands, Sander L2 1.01 vs the MetaHuman
  template's 1.20. Never re-unwrap fingers with ABF (it crushed them).
- Seam rules: limb = ring at each end + underside line; creature long seam on the least-seen side
  (belly for third person); ring at every ear/horn/tail/leg base; fur skins: few big islands, no
  mirroring (groom_root_uv / shell fur read skin UVs); garments: panel per island, grain straight;
  hard surface: hard edge => UV seam.
- Numbers: characters ~1500 px/m, face 2x, soles 0.5x; padding 4/8/16 px at 1K/2K/4K, halving per
  mip; 4 texels between lightmap charts; one 0-1 set per material (UE UDIMs only via virtual
  texturing); mirrored copies +1 U during the bake.
- Grade with Sander stretch (L2 / L-inf, flips counted separately), density against an intended
  per-face weight, seam density jumps, hard edges not on seams, tiny islands, fill, rasterised
  padding/overlap. No tool publishes pass/fail numbers: calibrate on a template (MetaHuman body:
  L2 1.20, angle p95 3.2, fill 72%). Smart UV scores LOW stretch - judge it by island count and fill.
- Packing: CONCAVE + AXIS_ALIGNED (Blender's default rotation is free; CONCAVE + CARDINAL is buggy).
  Paid help where it pays: UVPackmaster ($44) for fill; RizomUV only if anatomy seams keep failing.
