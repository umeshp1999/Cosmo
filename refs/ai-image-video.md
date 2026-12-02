# AI image and video prompting (Seedream, Higgsfield models, prompt log) — ref

Load when: writing a prompt for an AI image or video model (Seedream, GPT Image, Nano Banana, Seedance, Kling, Veo, Soul, etc.), choosing a model, or logging a result the user has rated.

## Before writing any prompt
1. Check your prompt log for the same model + use case; start from the best-rated (4-5 star) entry, swap the subject, avoid patterns listed as failures.
2. Apply the user's visual taste rules (see `visual-taste-rules.md` for arch-viz and interior photography).
3. Otherwise write fresh using the model rules below.

## Seedream (ByteDance Seed image model, 4.x / 5.x)
Follows the official ModelArk guide. Limits (max reference images, max set size, resolutions) depend on version and front-end; check there.
1. **Short and precise: 2-5 plain sentences.** Stacked adjectives and repeats dilute the instruction. Do NOT reuse long tag-stacked Midjourney/Stable Diffusion prompts.
2. **Natural language, not tags:** subject + action + setting + style. Not "fisherman, pier, dawn, 8k, masterpiece".
3. **State the purpose** ("a product photo for an online store", "a movie poster"): it steers layout, light and finish.
4. Name subject, composition (close-up, wide, top-down), style/medium, mood. Drop quality words ("ultra detailed, 8k, best quality").
5. **In-image text goes in "double quotes"**, with position and look; keep it short.
6. Aspect ratio/size via the settings, not the prompt, where possible (9:16 phone, 16:9 banner, 1:1 avatar).
**Editing:** one clear instruction + what stays unchanged ("Change the jacket to dark green leather. Keep face, pose, background and lighting exactly the same."). Name things ("the woman on the left", "the red car"). Use verbs matching the edit: add / remove / replace / change colour / move / restyle. For hard regions, mark the input (arrow, box, circle) and refer to it. Big change or broken result = rewrite and regenerate, do not stack edits (quality drifts per pass).
**Reference images:** say what to KEEP and what to GENERATE. With several inputs give each image one numbered job ("person from Image 1, outfit from Image 2, background from Image 3"). Style transfer: "Redraw Image 1 in the style of Image 2: same composition and subject, Image 2's colours, brushwork, texture." Supply every view you have (front + side beat one) when generating a new angle.
**Consistent series:** ask for "a set of N", one line per image, then state what stays the same (characters, product, style).
Templates:
- Text-to-image: [Purpose]. [Subject doing something] in [setting]. [Composition/camera]. [Style or medium], [lighting/mood].
- Product: "A clean e-commerce product photo of the [product] from the reference. Keep shape, colour, logo, proportions exactly. Centred on plain white, soft even studio light, gentle shadow."
- Background change: "Replace the background with [setting]. Keep subject, pose, clothing and lighting direction. Match the new background's light to the subject."
- Poster: "A [genre] poster. [Main image]. The title "[TITLE]" in [font feel, colour] at the [position], and "[subtitle]" smaller below."
**Review checklist:** followed the main instruction? what should stay the same actually stayed (face, product shape, logo, colour)? hands, fingers, text spelling, logos (these break most); unasked extras or watermark-like text? If off: shorten and sharpen, regenerate. Clearer beats longer.

## Higgsfield-style multi-model hubs
Model choice (names as of late 2026; confirm in the tool's live model list):
- Default image: GPT Image 2.5 (design, UI, banners, typography, on-image text, editing). Character sheets or face edits from reference photos: Seedream 5.0 Pro. Cartoon/illustrated characters or heavy-texture photos: Nano Banana 2. People/portraits: Soul family; cinematic stills: Soul Cinema; locations without people: Soul Location; logos/vector: Recraft. Cheap drafts: smaller/faster variants.
- Default video: Seedance 2.5 (multi-shot, identity consistency, image-to-video, edit/extend, 4-30 s, up to 1080p); use Seedance 2.0 when native 4K is needed; cheaper/faster: Kling Turbo / Veo Lite. Ads and UGC: a marketing-studio mode. Audio/SFX/music: a Seed Audio-type model.
- Use a model the user names for all follow-ups on the same work.
Prompt rules (concrete, sensory):
- Subject + setting + style; add camera (lens 35/85 mm, low/overhead angle, dolly/tracking), lighting (rim, neon, backlight), medium. Keep under ~200 tokens; long prompts distort.
- **Image-to-image:** describe only what changes, do not redescribe the input. Bad: "a man with brown hair in a leather jacket made into anime". Good: "transform into anime style, vibrant colours, soft cel shading".
- **Image-to-video:** the start image anchors frame 1; the prompt describes motion only (zooms in, dollies left, slow push, whip pan; "smoke rises slowly"). Use start/end frames for transitions and reference mode for identity.
- **Negative phrasing:** most models have no negative prompt; phrase positively ("tack sharp" not "no blur"; "uninhabited landscape" not "no people").
- Aspect: 16:9 cinematic, 9:16 social, 1:1 icon; 4:3, 3:4, 21:9 are model-dependent.
- Avoid real public figures, sexual content, trademarked/branded characters: content filters terminate the job. Failed job: rephrase, then retry; 429 = back off.
- Do not pre-optimise for cheaper models unless asked; deliver the result link plus one line (model, duration).

## Prompt log: what to record after the user rates an output
Log ONLY when the user gave a verdict (pick, rating, "good", "bad"). Never invent a rating. One entry, at most 8 lines:
```
### <yyyy-mm-dd> · <model> · <use case> · <1-5 stars>
Project: <generic label> | Settings: <aspect, duration, seed/strength>
Prompt: <exact prompt>
Refs: <reference files or "none">
Why it worked / failed: <1 specific line>
```
Keep a "Proven patterns" section (merged from 4-5 star entries) and a "Known failures" section at the top; compact every ~30 entries by merging duplicates. Search the log by model + use case rather than reading all of it.

On Claude Code hosts the full skills `seedream-prompting`, `higgsfield-generate` and `ai-prompt-library` are installed — prefer them; this ref is the portable digest.
