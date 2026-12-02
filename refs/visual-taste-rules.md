# Visual rules — arch-viz rendering and interior photography — ref

Load when: setting up a render (light, camera, post), shooting or editing interior/hotel photography, or writing prompts for AI interior imagery. Numbers are starting points from published practitioner guides: calibrate to the shot. Where noted "unsourced", the value is a working default, not a citation.

## Arch-viz render rules
1. **One sun, then sky as fill.** One dominant daylight direction per image (sun + sky, no scattered invisible fills). A plain daylight scene is the real skill test: do not hide in blue hour.
2. **Warm vs cool, daylight dominant.** Practicals 2700-3000 K, daylight 5500-6500 K; warm lamps are accents, whites stay white.
3. **Light build order:** HDRI/sun alone -> cool fills for reflections -> small warm practicals last. Keep them in separate light-mix groups (environment / general / spots) so the mood can be rebalanced without re-rendering.
4. **Expose like a photographer:** physical camera (ISO / shutter / f-stop); windows readable, not blown; never fake it with sky multipliers.
5. **Camera height:** 1.2-1.5 m standing, ~1.1 m for seated lounges/bedrooms, detail shots at subject height. In flats with 2.75-3.0 m ceilings use 1.1-1.35 m, starting at 1.3 m: at 1.6-1.7 m the ceiling disappears and tabletops dominate.
6. **Lens 24-35 mm:** small rooms 24-28, living/kitchen 28-35, details 50-85. Never below ~20 mm (split a big room into two frames). Camera level; reframe with lens shift (two-point perspective).
7. **Compose in three layers:** foreground anchor (chair, curtain, wall edge), midground hero, background window or next room. Hero off-centre, a leading line (rug edge, counter, floor run) into it; never clip furniture at the frame edge.
8. **Vertical-first for Instagram:** feed 4:5 = 1080x1350, reels 9:16 = 1080x1920. Compose the 9:16 master with the hero inside the central 4:5 band, clear of bottom captions and right-edge icons.
9. **Imperfection drives realism** (check Styling, Organisation, Lighting, Imperfections, Detail, Design): roughness varies within a narrow band; wear only at touch points and recesses.
10. **Bevel every manufactured edge** (start 1-3 mm on furniture and worktops, ~0.5 mm on small objects; radii unsourced) so edges catch a highlight; break repeats with material variants (e.g. 4 walnut variants).
11. **Style sparsely, with a story:** props match the hour (breakfast = morning), one mood per image, no plants or people as a crutch.
12. **Process:** lock composition with clay renders; draft many angles and moods (dozens), keep the best few.
13. **Post with restraint:** render depth, AO, cryptomatte and light-mix passes; grade/LUT only after lighting is final (LUT ~30-60% opacity); subtle bloom, glare, grain, vignette. Heavy bloom reads "CG".
14. **Reels:** hero frame in the first second, then the reveal (clay to final, day to night) with a slow dolly. Cheap motion: render start + end frames and interpolate with a video model; one camera move per clip, 5-10 s.
15. Palette trend (a trend, not a rule): warm earthy neutrals, terracotta, travertine, limewash/plaster, reclaimed wood.

## Interior and hotel photography
- **P1 Light first.** Walk the rooms for light direction before composing; light at ~90 degrees to the lens, sheers drawn to diffuse, avoid hard sun patches.
- **P2 Lamps:** editorial = all lights OFF; hotel marketing = bedside lamps on and dimmed, overheads always off; dusk = lamps on before the sky goes dark. Every CFL/LED left on in daytime is the most common mistake.
- **P3 Natural first, flash when needed.** Natural light only when the light is good and time allows. Flambient (ambient base + bounced flash + window pull, Luminosity blend) for dark suites, twilight and tight hotel shot lists. Never the HDR look.
- **P4 Capture:** tripod, ISO 100, f/8-f/11; bracket 0 / -2 / +2 (-4 / +4 when the view matters); window ~0.5-1.5 stops brighter than the wall (unsourced).
- **P5 White balance:** manual Kelvin, identical on every frame of a blend, never auto. Daylight rooms stay neutral (~5000-5500 K); tune Tint on a white ceiling; kill CFL green with Tint first. Anchor warm only for bars and evening. For mixed light, add a second WB copy masked into the windows. Never alter the designer's colours.
- **P6 Lens and verticals:** 24 mm default, 17 mm only in tight rooms, 35-85 mm for vignettes and details. With a 16-35 zoom and no tilt-shift: camera level on a tripod with the electronic level, shoot 10-15% wider, raise or lower the tripod instead of tilting, then Lens Profile -> Guided Upright (2 vertical guides) -> Constrain Crop.
- **P7 Camera height:** 0.75-0.9 m for living rooms and bedrooms; 1.1-1.3 m only for kitchen counters and bathrooms; higher for corridors; never default eye level.
- **P8 Composition:** commit to one-point or two-point, never in between; never three walls in frame; 10-20 frames per project with 2-4 heroes plus vignettes; shoot verticals for magazines.
- **P9 Styling:** sparse. 1-2 lifestyle props, groups of three at varied heights, foliage in each room, flowers arranged while looking through the camera; remove remotes, bins, brochures; scale props to the shot.
- **P10 Hotel beds and people:** duvet hangs well over the mattress; 2 big white pillows (2 inserts per case) plus a few accents; steam after making; one orchid, not a bouquet; curtains hang straight. Shoot each space empty first, then the lifestyle version (hands, candid staff, with permission).
- **P11 Lightroom order** (method sourced, numbers unsourced): Temp/Tint -> Highlights -40 to -60 -> Shadows +20 to +40 -> Clarity -5 to 0, Texture +5 to +10 -> Orange saturation -5 to -15 -> cut yellow walls with a Color Range mask only, never globally (protects teak and marble) -> grade highlights hue 40-45 / sat 3-5, shadows neutral -> dodge and burn to lead the eye.
- **P12 One look per set:** perfect one hero frame, sync with Crop, Transform, WB, Exposure and Masks unchecked; separate day and evening grades; check the set in Survey view.
- **P13 70-90% in camera:** fix it at capture, not in post.

## Never do
- Lenses under 20 mm; tilted cameras or converging verticals; razor-sharp edges; uniform gloss.
- Blown windows; a flat room lit evenly from everywhere; too many light colours.
- A heavy teal-orange LUT over unfinished lighting; heavy bloom; cluttered styling; decorative trees or people as a crutch.
- Photography: auto WB, the HDR look, every light on in daytime, an in-between angle, three walls in frame, a global yellow desaturation.

## Applying to AI image prompts
Carry the lens, camera height, one light direction, lamp state and sparse-styling rules into the prompt as plain sentences (see `ai-image-video.md`); do not stack quality tags.

On Claude Code hosts the full skill `studio-taste` is installed — prefer it; this ref is the portable digest.
