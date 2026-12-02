# Projection-mapping content pipeline — ref

Load when: planning, producing, rendering, delivering or troubleshooting projection-mapping, video-mapping, LED-stage or immersive content (facades, scrims, drapes, multi-projector walls).

## Pipeline
0. Brief, surface, **pixel map** (canvas per surface, projector plan) -> 1. plates (AI outpaint/repaint, wall-sized stills) -> 2. depth + true-3D parallax (depth estimation, then a 3D app such as Blender) -> 3. living characters (image-to-video AI, or keyframe optical-flow morph / procedural motion as fallback) -> 4. reveals, finishing, projection grade (Blender shaders / After Effects / Fusion) -> 5. score and sync (stems timed to reveal beats, SMPTE if fixed show) -> 6. masters (HAP Q / DXV3) and playback (Resolume Arena or other media server) -> 7. QC and pitch kit.
Run phase gates for every job; read the relevant stage notes before each stage; run the QC list before anything goes to a client.

## Non-negotiable rules
1. **Pin the canvas first.** Exact pixel map per surface before making anything (example: 5184x1152 = 3 WUXGA projectors with 288 px blends; slices 1920x1152 offset 1632 px). Keep faces and figures out of blend zones, deep fabric folds and the bottom ~10% (heads in the crowd).
2. **Layout is sacred** once depth, masks or AI clips exist. AI repaints must keep composition ("Redraw Image 1 in the style of Image 2"); pilot first, verify by edge correlation, not by eye.
3. **Physical props are never projected:** crop above them/outpaint, and mask them in the media server on site.
4. **No single-sheet displacement** (it melts arches and columns). Displace along camera rays (rest view stays pixel-identical), tear the mesh at depth discontinuities, put a filled background layer behind.
5. **Every animated element is a seamless loop** with an explicit wrap check (last-to-first difference <= a normal frame step). Ship REVEAL (play once) + LOOP (forever) + FULL.
6. **Cut AI start frames from the final, sharpest plate**; AI keeps whatever quality it is fed.
7. **Pilot before batch** on every paid generation: 1 tile / 1 take, check, then the rest. Choose variations by measurement (alignment score), not taste alone. Prompts name only what is in frame; camera lock first for video; prompt-enhance off.
8. **Projection is not a monitor:** strong contrast, no hairline detail, black where nothing should be lit, colour shifts on tinted fabric. Grade for the projector.
9. **Architecture builds, it does not fade in:** trace its lines, assemble in structural order with weight (overshoot on lock), light it, then open depth. Exit by destruction, not a fade.
10. **Win on the idea:** one concept tied to place and brand; open on the true architecture; 2-3 illusion beats; climax at 70-85%; resolve to the real building or black. Pick ONE spine style (deconstruct/reconstruct, narrative heritage, light-as-sculpture, data painting, organic generative, illusion, holographic layer, hybrid); others only as single acts.
11. **LED is authored at native pixels per face** (no scaling, no blending); projection is authored to the template and blended; hybrid shows share one timecode. LED for high ambient light, close audience, camera capture (pitch by the closest viewer); projection for architecture, huge scale, light on real material.
12. **Density for event clients:** a new act every 2.5-3.5 s (about 18-20 acts/minute), first wow under 3 s, every object alive, blackout breaths as punctuation. For heritage/luxury, slower and fewer.
13. Keep v-numbered archives until the new build is verified; one "latest" hand-off folder.

## Safety (do not skip)
Flash check on every master (ITU-R BT.1702: no more than 3 flashes in any 1 s, where a flash is an opposing luminance change >= 10% of max over > ~25% of the screen; saturated red flashes are worst; sequences > 5 s add risk). A mapping wall fills far more of the visual field than a TV: treat limits as a ceiling. Camera moves slow and eased, no roll. Audio-reactive hits ramp, not cut. Post a strobe notice if strobe/laser is used. Document music and AI-tool licences in the hand-off; plan permits, weather and power for outdoor shows.

## Delivery and codecs
- **HAP Q** for gradient-rich art (standard HAP bands gold and sky gradients; about 2x the size; 5184x1152 at 25 fps is roughly 120 MB/s, so play from internal NVMe). HAP for flat colour; **DXV3** for Resolume-only; HAP/HAP Q for disguise, Watchout, TouchDesigner, Millumin; ProRes only for archive.
- Dimensions multiples of 4; HAP chunks >= physical cores of the playback PC (not threads). Example: `ffmpeg -framerate 25 -i f_%04d.jpg -c:v hap -format hap_q -chunks 8 -compressor snappy out.mov`. HAP Q Alpha may not be encodable by your ffmpeg build: verify. A/B gradients if quality matters.
- Review H.264s: set BT.709 / TV-range flag explicitly. Verify durations and frame counts with ffprobe; measure loop seams; check audio per section with volumedetect.
- Loop construction: crossfade the loop tail into the frames before the loop start so REVEAL->LOOP and LOOP->LOOP are both seamless; test the handover on the show machine.

## Resolume Arena mapping
Composition size = canvas at the content frame rate. Advanced Output: Input Selection (one slice per projector, offset by canvas width minus blend), Output Transformation (warp/mesh-warp to the real surface), edge blending per slice (Arena only; re-verify after closing the window), masks for props and non-rectangular blends. Clip transport: REVEAL = Play Once & Hold then Autopilot to next; LOOP = Loop. Match projector white points and brightness before blending.
Lumens: lux = lm/m2; field rule lm ~ 3 x ambient lux x area (vendor rule); urban facade ~100 lm/m2; doubling the size needs 4x the lumens.

## Decisions
- No video AI? Keyframe stills (e.g. eyes open, head turned) + optical-flow morph, plus procedural motion (rock, breath, sway, drift).
- Reveal in the 3D app's shader (procedural, re-renderable) vs After Effects (hand-animated strokes, particle plug-ins) vs Fusion (free; 2.5D card parallax, grade, finishing).
- Pre-rendered for narrative hero; real-time (TouchDesigner/Notch) for interactive, data or live music. Fixed show with finished score = SMPTE-locked clips; live music = audio-reactive or operator cueing.

## QC checklist
Before paid AI: inputs from final plate, no props in style refs, pilot approved. After AI: alignment measured, tile seams inspected at 100%, clips free of background drift/extra limbs/identity drift, clean loop wrap. Render: rest frame equals the flat art, no melting on camera moves, torn edges acceptable at 100% on the real canvas size, background layer has no holes, characters form from a ghost not a cut-out, no halo. Delivery: REVEAL + LOOP + FULL in HAP Q, chunks set, ffprobe durations, seams measured, flash check PASS, test patterns + technical rider + playback README, no unintended brand logos, no overclaiming captions. Check at DELIVERY resolution: previews hide thin lines and dead gaps.

## Pitch kit
Pitch film (1080p): title, venue previz (content behind the real set with light spill and soft floor reflection), second surface, native wall strip, end card, real music. Plus wall masters at native canvas + HAP show files, 6 venue stills, a process breakdown (source, widened, repaint, depth, layers, reveal, final), technical rider (canvas maths, projector count and lumens, blends, media server, codec, fabric notes, test patterns), one-line idea and talking points.

On Claude Code hosts the full skill `projection-mapping-pipeline` is installed — prefer it; this ref is the portable digest.
