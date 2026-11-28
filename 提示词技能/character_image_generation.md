# Character Image Generation — Create, Shape, Refine

Distilled 2026-11-28 from a method set the user supplied (source archived at `~/workspace/agents/参考提示词/AI人物生成方法-造人三视图洗人物.md`). This skill covers still-image character work: creating a person, shaping the body, and refining ("washing") an image while preserving identity. Division of labour: locking an already-approved person's face across images is `virtual_person_face_replica`; video prompts are `video_prompt_craft`. Where this skill touches a locked character, the character-consistency master rules and the replica skill win (see Guardrails).

## The four-step workflow

1. **Has an authorized real photo** → wash it into an AI character with the identity-preserving refinement prompts (step "Refine, don't redesign"), source-stated model image 2.5 pro.
2. **No photo** → create the person from text with the film-still creation template, source-stated model MJ v8.2.
3. **Shape the body** → three/four-view body sheet with the view-sheet spec, face excluded, source-stated model image 2.5 pro.
4. **Optional quality wash** → run the skin-texture refinement pass over a generated portrait to raise texture quality, source-stated model banana 2.1.

Model notes are the source's platform-credit figures for external canvases (LibTV, Jimeng canvas, etc.), recorded as reference, not verified against our accounts. These are external services: uploading a locked character's face images to any of them needs the user's explicit approval first, exactly as the replica skill requires for hosted services.

## Create a person from text (no reference)

Prompt in English, structured as a film still:

- **Frame first**: `Photorealistic film still`, aspect (4:3 horizontal in the source examples), tight head-and-shoulders, eye-level 50mm, full face and both eyes visible, complete crown in frame with a small headroom.
- **Identity block**: age, nationality, build (height, neck, shoulders in concrete words), and the person's presence/role aura in one phrase.
- **Hair**: colour, parting, volume, individual strands visible, matte finish — hair described as physical strands, never as a style label alone.
- **Face in shape words**: cheekbones, jawline, brow shape, eye quality; light understated makeup; a genuine relaxed expression (smile with a hint of upper teeth, lifted cheeks) when the brief wants warmth.
- **Wardrobe and setting**: tailored garments with materials; a believable interior with softly blurred walls, panels, props and real depth.
- **Light and skin**: broad soft daylight from a named direction, gentle modelling, natural catchlights; youthful/mature skin with fine visible pores, subtle colour variation around cheeks and nose, naturally uneven sheen; real camera texture, delicate film grain.
- **Negative tail, always**: no skin smoothing, no artificial glow, no text, no watermarks.

## View-sheet spec (body shaping)

- Order: front full body, side full body, back full body (three-view); add an upper-body close-up as fourth for the four-view.
- State the body metrics in the prompt (height, weight, proportions) and keep the figure elongated with a small head.
- Pure white seamless background, no texture, global illumination, no cast shadows, no text or labels anywhere.
- Photorealistic, 8K, film-grade colour; natural standing pose, relaxed limbs, normal hands and feet, no facial distortion.
- For body-only sheets the face carries no identity (the source blurs/removes it): a body sheet never enters a face reference pool.

## Refine, don't redesign (the "wash")

The refinement prompts work because they split the job: the supplied portrait is the **sole** source of identity; directions may only change pose, expression, styling, framing and lighting.

- **Preservation list, stated verbatim in the prompt**: exact facial proportions, natural asymmetry, eye shape and opening, iris size, eyebrow shape/tension, nose, lip shape, mouth corners, cheek volume, jawline, chin, apparent age, and visible natural marks of the source. "Do not redesign his/her face."
- **Black-and-white → colour**: same preservation list plus original head rotation, tilt, chin angle and neck posture; colourize and refine only.
- **Studio wash framing**: vertical 4:5, complete crown to upper chest, small clean margin above the hair, chin about two-thirds down, eye-level 85mm perspective, head turned slightly, eyes into the lens, calm expression, lips slightly parted with no visible teeth.
- **Light spec**: soft Rembrandt from a large parabolic softbox through rectangular diffusion, front-left and slightly above eye level, 5200K neutral; soft triangular highlight under the shadow-side eye; gentle fill keeps both eyes readable; natural rectangular catchlights; restrained warm rim from rear-right on hair strands, ear and shoulder; smooth highlight transitions, shadow detail preserved.
- **90-degree side profile**: generate only from a colour reference of the same person; true profile facing frame left, near eye and brow only (naturally foreshortened), gaze along the nose, crown-to-collarbone framing with space before the nose; infer the unseen profile **conservatively** from the visible structure. Avoid: frontal/three-quarter drift, visible far eye, gaze to camera, exaggerated nose or chin projection, added jewellery or makeup.
- **Finish constraints, always**: optical clarity, zero digital sharpening, very fine restrained film grain; no face reshaping, no symmetry correction, no eye enlargement, no skin smoothing, no added wrinkles, no exaggerated pores, no uniform texture overlay, no plastic/waxy sheen, no beauty filter, no text or watermark.

## Skin texture core block (reusable)

Paste into still-image prompts wherever skin realism decides quality; it is the still-image counterpart of the anti-beautification specs in `video_prompt_craft`, so do not restate it there.

- Skin tone: light to light-medium neutral-warm beige.
- Pores: visible individual pores with depth — fine and irregular around the nose, nostril sides and inner cheeks, finer toward outer cheeks, temples and forehead.
- Fine structure: natural eyelid folds, micro-lid texture, under-eye micro-wrinkles, delicate lower-lid creases, fine vertical lip lines.
- Uneven texture: subtle unevenness on the upper cheek rendered by micro-shadowing for depth; gentle cheek microcontrast, never a uniform overlay.
- Peach fuzz: velvet peach fuzz catching side light along cheeks and jaw.
- Sebum sheen: natural, uneven, stronger on convex areas; forehead and nose bridge catch slightly more light.
- Subcutaneous colour: capillary flush, weak melanin gradient, subtle local redness and small skin-tone variations; lip colour stays the source's, slight sheen at the centre.
- Grain and optics: fine organic film grain throughout; zero digital sharpening, all sharpness optical; elevated blacks with shadow detail retained inside pores and lash shadows.
- Light: 5200K neutral key (soft, parabolic), warm rim under a beauty dish, soft rectangular catchlight in the eyes.
- No post-processing look: no makeup look, no retouching, no smoothing, no filters. The eye and surrounding skin must look uncomfortably realistic — dermatological-study photography.

Hair gets the same treatment when washing: preserve original colour, part, hairline and fall; fine strands in correct growth directions, distinct locks where light lands, softly merging detail in shadow, natural variation in strand thickness and brightness, no artificial hair shine.

## Guardrails (conflicts resolved in advance)

- For a locked character (e.g. Shen Wantang), identity comes only from user-approved references under the character-consistency master rules and `virtual_person_face_replica`. Creation templates make **new** characters; a created or washed face joins a reference pool only after the user's personal approval, and the user remains the final judge of any face.
- Washing never adds features the source does not have: preserve the source's marks, never invent new ones (Shen Wantang has no mole — none may appear).
- An inferred side profile is a draft, not a standard: it needs the user's approval before any production use.
- Clothing follows the same two routes as the source: from a supplied garment photo, or text-generated — and for locked characters the character file's signature outfits stay authoritative.
