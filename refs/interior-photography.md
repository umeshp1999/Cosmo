# Interior and architectural photography — ref

Load when: planning, shooting, editing, checking or delivering interior/hotel/cafe/home/exterior photography. Short rules P1–P13 are in `visual-taste-rules.md`; this is the full workflow. Assumes a full-frame body, 16-35 mm f/4 zoom (no tilt-shift), tripod, Lightroom Classic, natural light + bracketing. Slider values are starting points, not measured settings of any photographer. Give numbers and steps, never general advice.

## Where sources disagree (default / older value)
- **Daytime lamps:** OFF for editorial; hotel marketing = bedside lamps on and dimmed, overheads off. An older workflow preps with lamps on: use that only as an extra lamps-on frame.
- **Camera height:** 0.75-0.9 m living/bedroom, 1.1-1.3 m kitchen counters/bathrooms. Older workflows use 1-1.2 m living, 0.8-1 m beds/dining.
- **Brackets:** 0/-2/+2 EV (add -4/+4 for an important view), or 5 frames at 1 EV: choose by contrast; always protect highlights.
- **Widest lens:** 24 mm default, 20-28 for heroes, 16-17 only in tight rooms with furniture away from corners.

## 1. Pre-production
- Brief: purpose (website, OTA, social, magazine/award, print), image count, must-have spaces, references, deadline, usage rights. Editorial candidate: written photography/usage consent, agree who pitches, keep images unpublished until the story runs.
- Window direction per room (plan + sun-path app); schedule each space for its best light. Monsoon/overcast: flat exteriors, even interiors; winter is cleanest.
- Client prep: matching bulbs, steamed linen, greens, clean glass/floors, TV off, cables and personal items hidden, lived-in not staged.
- Kit: tripod, remote/2 s timer, polariser, grey card, cloths, tape, white card, clamps, step stool, level, spare batteries.

## 2. Shot lists
- **Hotel:** exterior day + blue hour, entrance/lobby, reception, 1-2 room types (wide from door, wide from window, bed detail, desk/seating, bathroom), restaurant, pool, spa, corridor, signature feature, amenities.
- **Airbnb:** living hero, bedrooms, kitchen, dining, bathrooms, balcony/view, entrance, 3-5 details; never distort rooms.
- **Cafe:** bright empty set, warm evening set, counter, signature item, seating, signage.
- **Home:** hero of every room including kitchen + one bathroom, 1-2 vignettes each, material close-ups, one room-to-room flow frame, portrait if consented.
- **Exterior:** front elevation, two three-quarters, context, entrance, facade details, transitions, sunrise/sunset + blue-hour hero.
- Typical count: 10-15 wides, 5-8 vignettes, 5-10 details (smaller jobs 10-20 frames, 2-4 heroes).

## 3. Composition
One-point for symmetry, two-point for corners; offer both for hero rooms. Three depth layers, diagonals, negative space; do not show every corner. Leave 5-10 % for 4:5/16:9/3:2 crops. Avoid ceiling-heavy frames, cut furniture, clutter, the camera in mirrors.

## 4. Capture
- Raw, ISO 100, f/8 (f/11 max), stabilisation off on tripod, manual focus magnified about one-third in, level on both axes. Grey-card frame per room and lighting change.
- Commit to one dominant light per frame. Window-pull frame 2-3 stops under. Never fake the view. Sheers, early/late or overcast for bright windows; polariser for glare.
- Exteriors: 20-24 mm, level; tall buildings = vertical panorama or wider + crop. Blue hour about 15-30 min after sunset.

## 5. Lightroom: speed
Smart Previews, ~50 GB Camera Raw cache, SSD. Neutral import preset only (profile, CA, light sharpening). Collections by room + light. Finish one hero, sync, EXCLUDING crop, transform, spot removal, masks and (when light varies) WB/exposure; Auto-Sync off afterwards. Mask presets: Window Pull, Ceiling Gradient, Hero Lift. Targets: ~10 min hero, ~3 min supporting (supporting skips HSL, depth masks and lamp work).

## 6. Lightroom: edit order
1. Profile + CA; Upright (Guided for heroes); Constrain Crop; check both axes.
2. HDR merge: align off on tripod, deghost off/low, auto settings off; edit the DNG.
3. WB on grey card, then by eye for the dominant light.
4. Tone by preset:
   - **Soft Daylight:** Contrast -5/0, Highlights -60/-75, Shadows +45/+62, Whites +10/+18, Blacks -4/-10, Texture +5, Clarity +2, Vibrance +4, Saturation -5, Vignette -5; Exposure +0.3/+0.9.
   - **Warm Evening:** WB to lamps; Contrast +3, Highlights -55, Shadows +40, Blacks -10, Dehaze +3, Vibrance +3, Orange sat -5; window pull -1 EV; lamp radial +0.3.
   - **Mixed:** daylight WB, Soft Daylight tone, casts fixed locally.
5. Mixed light: lamp spill = soft brush + Color Range, Temp -10/-25; window spill = soft radial; light just out of frame = wide gradient; green cast = Tint to magenta, locally.
6. Windows: Luminance Range/Select Sky, Exposure -0.5/-1.5, Highlights -30. Dark corners: Shadows mask +0.3 EV, not global Shadows above ~+65. Halos: Photoshop layers with the window-pull frame.
7. Depth: hero +0.3 EV, surroundings -0.3, ceiling -0.4, floor -0.2; Clarity +5 only on textures that lead the eye.
8. HSL: Orange sat -5/-15 lum +5, Yellow hue -5 sat -10 (wall casts via Color Range so teak/marble survive), Green sat -10/-20, Blue sat -5; keep increases under 15 %.
9. Remove cables, stickers, switch marks, dust. 10. Sharpen 40-60, radius 1, masking 60+; noise 0-15; no grain. 11. Zoom out: realistic, never over-pushed.

**Exteriors:** straighten with grid; sky mask -0.3/-0.8, Highlights -30, Dehaze +5/+15, no replacement unless asked; facade mask Texture +8/+15, Clarity +5/+10; lit face Temp +3/+8; blue hour = warm glow vs cool sky; remove cars, wires, bins.

## 7. Magazine and awards
Print editors want unpublished, exclusive, lived-in work with a story, a standout room and linking shots. Designer/architect/PR usually pitches, one title at a time; exclusivity can run 90+ days. ArchDaily: 15+ photos, 2880 px+ wide, full credits, project text (verify current rules; same for awards). Submission: 15-20 images, both orientations, 5000 px, sRGB, one look, credit sheet.

## 8. QC and delivery
- Verticals/horizon straight; whites neutral; wood consistent; no green/yellow cast; windows hold detail; no clipped key surfaces, blacks soft not crushed; no reflections, cables, marks; edges sharp at the wide end; three depth layers; consistent set.
- Names `Project_Space_Angle_001`. Folders Heroes, Vignettes, Details, Exteriors, Web + contact sheet. Client: sRGB JPEG q90, 4000-5000 px; web/social: 2048 px or 1080x1350, screen sharpening. Raws + edits in two places. Publish nothing before sign-off. Match stills to the film grade.

On Claude Code hosts the `interior-architecture-photography-master` and `interior-magazine-edit` skills may be available — prefer them for depth, but apply the conflict defaults above.
