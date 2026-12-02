# SketchUp interiors (build + pro detail level) — ref

Load when: building, scripting (Ruby) or reviewing a render-ready SketchUp interior model, or when a model "lacks detail / looks unprofessional".

## Rule 0: drawings drive the model
Model from the approved drawings / dimension register. Never invent a size: if TBC, model the drawn value, put it on a `zz-TBC` tag and list it in the hand-over. Units mm, 1:1, same origin as the CAD plan so the two overlay. Existing structure (walls, beams, slab, columns) is modelled as existing; never "fix" it in 3D.

## Build order (finish each layer before the next)
1. **Organise:** tags per room/system plus HEAVY tags (hi-poly furniture, plants, decor) kept off while modelling; everything a group/component; tags only on groups/components. Naming: `SH-WALL`, `JN-<ROOM>-<UNIT>`, `FF-<ROOM>-<ITEM>`, `DC-<ROOM>`, `LT-*`, materials `MAT-<code>-<desc>` or prefixed (LIV_, KIT_, CEIL_), scenes `SC-<ROOM>-<n>`.
2. **Shell:** trace EVERY door/window from the plan first (position, width, hinge side, swing direction; toilet doors too) into a doors table; then slab, walls, openings, beams as separate groups at soffit level, sills, window frames + mullions. Real thicknesses: walls 150/200 per register, carcass 18, back 8-9, shutters 18-19, glass 6-8 (partitions 10-12). Keep the shell watertight or the renderer leaks light.
3. **Ceiling and lights:** gypsum ceiling, perimeter shadow gap 15-20 mm (dark), recessed downlights as ONE component, LED/profile strips (TV canopy, shelves, under wall units), pendants with cords to the ceiling. Downlights on a grid 600 from walls, <=1500 apart, never centred over a bed head; warm 2700-3000 K.
4. **Trims:** skirting around every opening, architraves, shadow-gap recesses at joinery/wall junctions, ceiling-mounted curtain tracks.
5. **Services (mark TBC until surveyed):** switchboards 1100-1200 AFF on the latch side, bedside boards 750-900, sockets on backsplash 1100 (never behind hob/sink), split AC ~1000x320x230 on a wall facing (not above) the bed, bottom >=2100, clear of curtains/beams.
6. **Joinery:** one component per unit type. Carcass + shutters (split <=600 each, 2-3 mm gaps) + plinth 100 recessed 50 + loft stopping under beam soffit; real profiles (shaker/fluted/slab), handles with standoffs, counter edge thickness, glass cabinets WITH contents. Sizes (mm): wardrobe D600 H2100-2134 + loft 450-900; wall-hung TV unit 400 D x 400 H floating 250; crockery base 400 D + glass upper 300-350; pooja 400-450 D with platform 750-900; shoe rack 350 D ventilated; kitchen base top 850, wall units 350 D bottom ~600 above counter, chimney 900 W; king bed 1800x1950, queen 1500x1950, headboard 1000-1200.
7. **Furniture** true to size, chairs face tables, rounded/chamfered edges (1-3 mm).
8. **Soft goods:** layered bedding (duvet, 4-6 pillows, cushions, throw), double curtains (sheer + pleated drape), textured rugs anchoring every seating/bed group.
9. **Organic and styling:** plants in 3 heights per room, books, fruit; odd-numbered groups, varied heights, 30-40 % of each surface empty; no identical prop twice in one frame; one lived-in touch.
10. **Window context** beyond EVERY window (no blank glass), matching the real site.
11. **Scenes:** wide + detail per room, eye 1200-1600 (seated ~1100), two-point perspective, 24-35 mm (16-20 mm only for tight rooms), foreground element for depth, a plan view with ceiling hidden.
12. **QA, then render.** Clay render first (judge light before materials).

## Practical-placement QA (mandatory before showing any view)
- Door swing quadrant: nothing inside. Approach zone both sides 600 deep x opening width, clear.
- Wall art/mirror/lamp/hook only on a real wall, never on a door, opening or wardrobe face. Art centre 1450-1550 AFF (or bottom 200-250 above furniture), width 1/2-2/3 of the furniture below. Bed wall lamps on the headboard wall 150-250 outside the mattress, ~1100-1200 AFF.
- Mirror: 900 standing space in front; full-length 1600-1800 tall, bottom 300-400 AFF.
- Wardrobe front 600 min clear (800 comfortable); bed 450-600 clear on one long side; walkways 600 min (750 preferred); dining chair tucked 0-100 under the edge, 750-900 pull-out behind.
- Curtains must not cross a door. Decor rests on a surface (no floating, no sinking), never on a hob/sink.
- Check for: door-swing clashes, items on doors, overlaps, objects inside walls, floating objects. Where plan and practicality conflict, ask the client a multiple-choice question with a recommendation.
- Then dimension spot-check against the register, no stray edges or reversed faces on rendered surfaces, purge, version the file (`_v01`).

## Ruby / API gotchas
- Internal length unit is inches: always `.mm` (`3048.mm`). Wrap each build step in `start_operation ... commit_operation` with rescue -> `abort_operation`; keep each call small and idempotent; return short summaries (counts, bounds).
- Mount wall items by ray-test from inside the room so they sit on the finished surface; skip if the ray hits furniture/curtain.
- One definition for repeated items; instances are cheap. Newer SketchUp versions purge unused definitions on save: place or park a downloaded component immediately.
- Long jobs: queue with a timer and write results to a file; never block the main thread waiting for a render.
- Faces: white front out; low segment counts for non-hero curves (12-24), hero curves 48+; keep loose downloaded furniture < ~50k faces; check scale of downloaded models.

## Extension stack (ask before installing anything)
Profiles: Profile Builder, Dynamic Skirting. Bevels: RoundCorner/FredoCorner. Lofts/organic: Curviloft, SubD, Vertex Tools, Artisan. Shells: JointPushPull. Fabric: ClothWorks, Curtain Craft. Scatter: Skatter. Hi-poly proxies: Skimp, Transmutr, Chaos Cosmos proxies. Materials: Architextures/PBR libraries. Clean-up: CleanUp3 + Purge.

## V-Ray essentials
- Order: clay + draft -> key light (sun/sky or window) -> fill -> real materials -> environment/HDRI -> camera exposure -> final + denoiser -> Light Mix/post.
- Daylight interior camera: shutter 1/40-1/60, f/5.6-f/8, ISO 400-800, white balance ~warm-neutral; default noon sun + default shutter renders too dark/orange. Place rectangle lights as portals in window openings.
- Artificial: IES downlights at 2700-3000 K, rectangle lights for coves (hide from reflections if they flare). Use Light Mix to balance sun vs lamps afterwards.
- Materials (roughness = 1 - gloss): matt laminate gloss 0.6-0.7 with weak bump; veneer+PU gloss via a clear-coat layer (base 0.6, coat 0.85-0.9), not the whole material; matt wall paint reflection ~0.15 gloss 0.35-0.45; polished tile gloss 0.9-0.95; clear glass IOR 1.52; fluted glass needs a bump/normal map or modelled flutes; cane needs an opacity map; brass = metalness 1, roughness 0.3-0.4.
- Textures at real size (laminate sheet 1220x2440, tile 600x1200, plank 1200-2400 x 150-200). Draft: noise limit 0.05-0.1 + denoiser; final 0.01-0.02, ~3000 px long edge. Output Light Mix, Denoiser, Reflection, Refraction, Cryptomatte for post.
- Renders are design intent, not a promise of the site; say so on the presentation.

## Realism checklist
No razor edges; no floating/intersecting objects; real thicknesses; scale-check handles (1000-1100), switches (1100-1200), art, lamps; bump/roughness on wood, stone, fabric; not everything shiny; daylight dominates by day (switch on only the lights that tell the story); each project keeps its own 60-30-10 palette; grade in post, never ship raw output.

On Claude Code hosts the full skills `sketchup-interior-modeling` and `sketchup-pro-interior-workflow` are installed — prefer them; this ref is the portable digest.
