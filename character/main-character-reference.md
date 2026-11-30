# Main Character — Reference Sheet & Generation Prompts

Working name: **Shirin** (rename freely).
Use: cinematic vertical short film (9:16), adult-oriented 3D animated realism.

---

## 1. Character bible (the "locked" description)

Keep this block **word-for-word identical** in every prompt. Consistency in image models comes mostly from repeating the same anchor text.

> **ANCHOR:** a 35-year-old Iranian woman, natural and understated appearance, ordinary educated urban adult, subtle real human beauty, oval face with softly rounded jaw, medium-light olive skin with natural texture and faint under-eye shadows, warm brown almond-shaped eyes, softly defined natural dark-brown eyebrows, straight nose with a gentle bridge, medium natural lips, shoulder-length soft-black wavy hair with a few loose strands, tucked loosely behind one ear, no visible makeup apart from light tinted balm, small plain gold stud earrings, realistic adult proportions, average height, natural medium build

| Trait | Locked value | Notes |
|---|---|---|
| Age | ~35 (reads 32–38) | Faint smile lines, not "ageless" |
| Face | Oval, softly rounded jaw | No sharp contour, no exaggerated features |
| Skin | Medium-light olive, matte, visible pores | Slight warmth around nose/cheeks |
| Eyes | Warm brown, almond, slightly hooded | Gaze often lowered or off-camera |
| Brows | Natural, soft arch, medium thickness | Not microbladed / sculpted |
| Hair | Soft black / very dark brown, shoulder-length, loose waves | Same part (left side) in every shot |
| Build | Medium, natural, ~165 cm | Neither thin nor curvy-stylised |
| Makeup | Near-none | Tinted balm at most |
| Accessories | Small gold studs, thin leather-strap watch (left wrist) | Nothing else |

### Presence / acting notes
- Calm, thoughtful, slightly reserved. Inward, observant, sensitive.
- A hint of social hesitation: shoulders very slightly drawn in, hands close to the body (one hand lightly holding the coat edge or the other wrist).
- Mouth relaxed and closed; the faintest polite half-smile at most.
- **Not** sad, broken, tearful, anxious or dramatic.

### Wardrobe (locked outfit A — "casual social outing")
- Oat / warm-beige fine-knit crew-neck top
- Relaxed straight-leg charcoal trousers, ankle length
- Long unbelted camel wool coat, open, falling below the knee
- Simple brown leather loafers
- Small dark-brown crossbody bag (optional, keep identical if used)

Palette: oat, camel, charcoal, warm brown — muted, no saturated colours.

---

## 2. Global style block (append to every prompt)

> **STYLE:** mature cinematic animated realism, adult-oriented premium 3D animation, subtle stylization, believable skin subsurface scattering and fabric textures (wool, knit), soft facial acting, natural posture, realistic lighting, art-house film quality, soft diffused studio lighting from front-left with gentle fill, plain seamless light warm-grey background, no environment, character reference sheet

## 3. Negative prompt (use everywhere)

> childish, cartoon, chibi, anime, manga, Pixar-style big eyes, exaggerated beauty, fashion model, editorial styling, glamour, heavy makeup, contouring, false lashes, perfect airbrushed skin, extreme facial features, exaggerated nose, unibrow, stereotypical ethnic costume, chador, fantasy elements, jewellery excess, hourglass figure, extremely thin, unrealistic proportions, crying, sad, dramatic expression, wide smile, dramatic lighting, busy background, text, watermark, multiple different women

---

## 4. Prompts per view

Replace `[ANCHOR]`, `[OUTFIT]`, `[STYLE]` with the blocks above.
`[OUTFIT]` = *wearing an oat fine-knit crew-neck top, relaxed charcoal straight-leg trousers, an open long camel wool coat below the knee, brown leather loafers*

### A. Full character sheet in one image (recommended first)
Generating all views in one image gives the best identity match.

```
character turnaround reference sheet of [ANCHOR], [OUTFIT].
Four views side by side on one sheet: (1) full-body front view, arms relaxed at sides;
(2) full-body three-quarter view turned left; (3) close-up head-and-shoulders portrait,
calm reflective expression, gaze slightly off-camera; (4) neutral standing pose, weight
on one leg, one hand lightly holding the edge of her coat.
Same woman, same outfit, same hair in every view, consistent proportions, evenly spaced, [STYLE]
```
Aspect ratio: **16:9** or **3:2** (sheet). Then crop individual views.

### B. Full-body front view
```
full-body front view of [ANCHOR], [OUTFIT], standing straight facing camera, arms relaxed
at sides, feet slightly apart, neutral calm expression, eyes to camera, head to toe in frame, [STYLE]
```
Aspect: 9:16

### C. 3/4 view
```
full-body three-quarter view of [ANCHOR], [OUTFIT], body turned 35 degrees to her right,
head turned slightly back toward camera, quiet observant expression, hands loosely clasped
in front, [STYLE]
```
Aspect: 9:16

### D. Close portrait
```
close head-and-shoulders portrait of [ANCHOR], [OUTFIT] visible at shoulders, calm thoughtful
expression with a trace of self-conscious hesitation, eyes slightly lowered then glancing up,
lips relaxed, visible skin texture, 85mm lens look, shallow depth of field, [STYLE]
```
Aspect: 4:5

### E. Neutral standing pose
```
full-body neutral standing pose of [ANCHOR], [OUTFIT], weight shifted onto one leg, shoulders
slightly drawn in, one hand lightly holding the edge of her open coat, the other relaxed,
head tilted a few degrees, quiet inward expression, natural posture, [STYLE]
```
Aspect: 9:16

---

## 5. Keeping her consistent across the film

1. **Generate sheet A first**, pick the best result, and treat it as the master reference.
2. Feed that image back as an identity reference for every later shot:
   - Midjourney: `--cref <url> --cw 100` for the face+outfit, `--cw 0` when changing outfit; add `--sref <url>` for look. Fix a `--seed`.
   - Stable Diffusion / Flux: IP-Adapter FaceID or PuLID with the portrait (D); or train a small LoRA on 15–25 curated frames (trigger word e.g. `shrnchar`).
   - Runway / Kling / Veo / Sora (video): use the sheet as the start-frame / character reference image, and keep the ANCHOR text in the shot prompt.
3. Never paraphrase the ANCHOR; change only pose, camera and lighting text.
4. Keep hair part (left), earrings, and watch identical — small details are what audiences use to track identity.
5. If the face drifts toward "model-pretty", add to the prompt: *slightly asymmetric features, natural imperfections, real person*.

---

## 6. Optional outfit B (for a second scene)
*soft grey ribbed cardigan over a cream cotton blouse, mid-wash straight jeans, white minimal sneakers, same studs and watch.*
