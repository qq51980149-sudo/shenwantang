# 写实手册 · 纯文本提示词摘录（未测试）

来源：awesome-ai-visual-realism-prompts 的 prompts/ 目录三份模板文件。本文件只摘录其中的提示词模板本体（纯文本），方法论正文不收；其方法原则已另行提炼进 `提示词技能/video_prompt_craft.md`。整类未测试，未经实际生成与审核，不得直接用于定稿生产。

---

## 一、Photorealism Templates（静帧/通用，5 层结构）

### Template 1 — Portrait (single subject)

```
A [age, gender, description] standing in [environment], [single specific
action — looking, reading, holding something].

Skin: subsurface scattering with visible pores at 1:1, soft [warm/cool]
bloom under the key light, fine vellus hair catching backlight.
Eyes: catchlight from [light source], realistic iris pattern, subtle
asymmetry between left and right.
Posture: weight on [left/right] leg, slight shoulder lean, hands in
natural rest position.
Performance: subtle Duchenne smile / contemplative micro-expression /
soft breath visible at nostrils.

Lighting in the style of [Deakins / Lubezki / Doyle]:
single hard / soft key light from [direction, angle], [warm/cool]
color temperature, [negative fill / soft bounce] on shadow side,
motivated by [window / sunset / lamp].

Framing: medium close-up, subject occupies center 60% vertical of
frame, eye line at upper third, strong negative space [camera-left /
camera-right].

Shot on 85mm at f/2.0, shallow depth of field, background blurred
to atmospheric color. Slow push-in over 4 seconds, locked smooth gimbal.

NEGATIVE: plastic skin, doll eyes, t-pose, deformed hands, frozen face,
painted background, harsh studio fluorescent
```

### Template 2 — Product / commercial close-up

```
[Product type] on [surface], [single product-only or product + hand].

Product: [material — glass/metal/plastic], realistic specular highlight
showing [light source reflection], [fingerprint/scratch detail if hero],
subtle ambient occlusion shadow under base.
Liquid (if applicable): Fresnel reflection on surface, [caustic light
pattern visible on background if pool/glass], surface tension at meniscus,
droplets with proper specular highlights.
Surface: [marble/wood/concrete texture detail], soft contact shadow
matching object weight, subtle color bounce from [object color] onto
[surface color].

Lighting: clean studio setup, key light from camera-[left/right] at
[angle]°, softbox feel, gentle fill from opposite side, subtle rim
from behind for separation.

Framing: tight close-up, product occupies center, slight low angle
(5-10° below eye level) for hero feel, clean negative space around.

Shot on [85mm / 100mm macro] at f/[4-5.6], crisp focus on product
hero detail, shallow depth on background. Camera: smooth orbit around
the product 180° over 5 seconds.

NEGATIVE: floating product, missing shadow, painted texture, plastic
sheen on metal, blurry hero detail, washed-out highlights
```

### Template 3 — Lifestyle / candid scene

```
A [number] [people description] [doing single action] in [environment],
[time of day], [season].

Subjects: natural posture and weight distribution, realistic skin with
SSS and pores, eyes with catchlights, hands with proper anatomy.
Clothing: [fabric types with weave detail], natural drape following
movement, wrinkles where stress points are.
Environment: [3-5 environmental details — tree leaves catching wind,
water reflection, dust motes in light beam].
Interaction: realistic contact between subjects/objects, ambient
occlusion shadows, color bounce between adjacent surfaces.

Lighting in the style of Lubezki:
natural [golden hour / overcast / open shade] light only, no
artificial fill, [backlight / soft toplight] dominant, warm amber
palette, lens flares from the sun camera-[direction].

Framing: wide environmental shot, subjects occupy lower third center,
strong negative space above with sky / treeline, foreground element
[grass / water / leaves] adding depth.

Shot on 35mm at f/2.8, deep enough focus for environment, shallow
enough to separate subjects. Hand-held organic feel, gentle following
movement, 6-second duration.

NEGATIVE: studio lighting, t-pose, fake-looking outdoor, deformed
hands, plastic skin, flat ambient, missing shadows
```

### Template 4 — Food / drink hero

```
A [dish/drink description] on [serving surface], freshly prepared,
steam/condensation/freshness visible.

Material realism: [for hot food: visible steam wisps catching light;
for cold drink: condensation droplets with Fresnel; for sauce:
viscosity and slow drip with surface tension; for greens: subtle
moisture and color saturation].
Surface details: [ceramic glaze reflection / wood grain / linen weave],
soft contact shadow under the dish, color bounce from food onto plate.
Texture cues: [grilled marks, crispy edges, soft interior, glossy
glaze] depending on dish.

Lighting: warm directional from camera-[direction] at 45°, motivated
by window or overhead practical, soft bounce fill from opposite side
keeping shadows readable. Steam catches light beam.

Framing: overhead 90° or 45° down angle. Dish at center or rule-of-thirds.
Negative space on [linen / wood] surface around for breathing room.
Optional second small element (cutlery, garnish) at 1/3 distance.

Shot on 50mm at f/4. Slow tilt down from oblique to overhead over
4 seconds, or static with subtle steam motion.

NEGATIVE: plastic-looking food, dry steam, missing condensation,
painted glaze, frozen sauce, t-pose composition, harsh shadows
```

### Template 5 — Architecture / interior

```
[Room type] in [style — minimalist Scandinavian / brutalist concrete /
warm mid-century], [time of day determining lighting].

Materials: realistic [wood grain / concrete texture / linen / stone],
subtle wear and patina, dust motes in light beams, ambient occlusion
in corners and under furniture, soft contact shadows.
Light interaction: window light spilling onto floor with realistic
falloff, secondary bounce illuminating opposite wall, slight color
shift between key and bounce.

Lighting in the style of Tarkovsky / Kubrick (interior signature):
single dominant light source from [window position], deep depth of
shadow, atmospheric haze in the light beam, motivated and natural.

Framing: one-point perspective or rule of thirds. Foreground furniture
element guides eye to background. Strong vertical lines from walls
and windows.

Shot on 24mm wide at f/5.6, deep DoF, full environment in focus.
Slow crane up or push-in revealing the full space over 6 seconds.

NEGATIVE: CGI look, fake light, plastic surfaces, missing dust /
atmospheric particles, harsh CGI shadows, oversaturated
```

适配提示：占位符须全部替换；不适用的行直接删；保持 5 层完整，顺序可调；某一层出问题只迭代那一层。

---

## 二、Cinematic Templates（视频，含运动/音频/时长）

### Template 1 — Slow narrative push-in (5s)

```
[Seedance Narrative Mode]

A [character] [action] in [environment], [emotional state].

Camera: 35mm at f/2.0, shallow depth of field, eye-level. Slow steady
push-in from medium shot to medium close-up over 5 seconds. Smooth
gimbal, no shake. Subject remains centered throughout.

Subject realism: subsurface scattering on skin, catchlight in eyes,
subtle micro-expression building toward the end of the push.
Wardrobe: [fabric] with natural drape, slight motion as they breathe.

Lighting in the style of Deakins: single warm key from camera-[direction]
at [angle]°, negative fill on opposite side, motivated by [source].
Cool ambient with warm practical contrast.

Audio: room tone ambient, [specific 2-3 foley elements — fabric rustle,
soft breath, distant traffic], no music.

NEGATIVE: handheld shake, fast motion, multiple subjects, music,
plastic skin, deformed hands.
```

### Template 2 — Tracking sports / action (5-6s)

```
[Seedance Action Mode]

A [character] [action verb — running, jumping, sprinting, diving]
through [environment].

Camera: 28mm at f/2.8, deep DoF, chest height. Lateral tracking shot
parallel to subject's movement over 5 seconds. Intentional handheld
micro-shake. Subject stays centered as background rushes past.
Parallax depth between near and far elements.

Subject realism: athletic posture, weight forward in motion, muscle
tension visible, fabric flying with momentum (drape physics),
breath visible / sweat catching light.

Lighting: dramatic contrast — sun backlight rim glowing edges,
cool blue ambient shadows. Punchy teal-orange grade.

Audio: hard footsteps on [surface], heavy breath under exertion,
fabric movement, environmental impact sounds [splash / dirt / gravel].
No music.

NEGATIVE: slow motion drift, smooth gimbal, static camera, music,
t-pose, no shake.
```

### Template 3 — Product reveal hero (6s)

```
[Seedance Studio Mode]

A [product] sitting on [surface], soft directional studio light.

Camera: 85mm at f/4, slight low angle (5° below eye level), smooth
gimbal orbit around the product 180° over 6 seconds. Slow constant
speed, no shake. Product remains hero in frame throughout.

Material realism: [glass: Fresnel reflection, refraction through
contents / metal: anisotropic specular, mirror reflection of light /
ceramic: subtle glaze with light bloom]. Soft contact shadow under
base. Color bounce from product onto surface.

Lighting: clean studio key from camera-[direction] at 45° above,
softbox feel. Gentle fill from opposite side. Subtle rim light
camera-back for separation. Bright clean grade.

Audio: subtle product handling foley (cap touch, glass tap, fabric
brush), minimal ambient, no music.

NEGATIVE: handheld, fast motion, lens flare, color cast, busy
background, plastic-looking material, missing reflections.
```

### Template 4 — Atmospheric establishing (8s)

```
[Seedance Atmospheric Mode]

[Environment description — mountain valley at dawn / coastal cliffs
at dusk / dense forest after rain / urban skyline at night], no
human subject.

Camera: 24mm wide at f/8, deep DoF. Very slow crane up OR slow drift
forward over 8 seconds. Reveals the broader landscape.

Environmental realism: realistic atmospheric perspective (distant
objects haze blue), volumetric light if applicable (light beams
through trees, mist over water, dust in sunlight), realistic weather
[wind moving foliage / water flow / mist drifting].

Lighting: naturalistic, time-of-day appropriate. [Dawn: cool blue
shadows warming into orange highlights / Dusk: warm key, cool
ambient / Night: practical sources dominate, deep shadow elsewhere].

Audio: full environmental soundscape — wind, water, distant birds
or insects, occasional weather sound. No music.

NEGATIVE: artificial CGI look, fake lighting, missing atmospheric
haze, frozen vegetation, music, character appearance.
```

### Template 5 — Performance / dance / music (5-6s)

```
[Seedance Performance Mode]

A [performer] [action — dancing, playing instrument, singing] on
[stage / set], [single dominant lighting setup].

Camera: 85mm at f/2.0, eye level or slight low angle. Smooth steadicam
orbit around performer 90-180° over 6 seconds. Subject centered, stage
context rotating behind.

Subject realism: performance posture and dynamic motion, muscle tension
and release, costume movement following body (fabric drape physics),
sweat / catchlight on skin, micro-expressions of focus/joy.

Lighting: stage lighting respected. Single spotlight from above at
[angle]°, deep shadow elsewhere. Heavy diffusion, blooming highlights,
halation around the light source. High saturation color from gels.

Audio: performance-specific sounds — instrument [if applicable],
foot contact on stage, fabric movement, breath, distant audience
ambient. No backing music track.

NEGATIVE: static camera, full bright lighting, harsh shadows missing,
multiple lighting sources confusing, music track, frozen face.
```

### Template 6 — Walk to camera commercial (5s)

```
[Seedance Narrative Mode]

A [character] walks slowly toward camera in [environment],
[ending emotion — confident smile, curious gaze, recognition].

Camera: 50mm at f/2.0, eye level, slow push-in toward subject over
5 seconds. OR locked-off subject walking toward stationary camera
that catches them at the end.

Action beats:
0-1s: subject begins 6m from camera, first step.
1-3s: walking pace, arms swing naturally, eye line down or sideways.
3-4s: eye line lifts toward camera.
4-5s: arrives at medium close-up, subtle smile breaks, holds for
the final beat.

Subject realism: natural walk cycle with weight transfer, fabric drape
moving with each step, subsurface scattering on face, catchlights
in eyes, Duchenne smile activation in last beat.

Lighting: [golden hour backlight rim / soft overcast key / cinematic
key + negative fill] depending on mood.

Audio: footsteps on [surface], fabric movement, breath, ambient
environment sounds.

NEGATIVE: fast walk, mechanical movement, no eye contact, frozen
smile, t-pose at end, missing rim light.
```

音频速查（Seedance / Veo）：每场列 3–5 个具体拟音元素——室内人像：room tone、fabric rustle、soft breath、distant traffic；户外行走：footsteps、wind、bird；产品：cap click、glass tap、fabric brush、ambient hum；运动：hard footsteps、heavy breath、fabric whip、impact；自然：wind、water、leaves、birds、insects；表演：instrument、foot on stage、fabric、audience ambient；食物：sizzling、liquid pour、glass tap、slice/scoop。

---

## 三、Prompt Anatomy Template（5–6 层骨架 + 范例）

### 骨架模板

```
[1 — SUBJECT + ACTION]
A [age/description] [person/object] is [doing what action] in [location].

[2 — PHYSICAL REALISM]
Skin: subsurface scattering, visible pores, [warm/cool] bloom.
Materials: [fabric type with weave detail], [liquid with Fresnel/caustics
if applicable].
Contact: [contact shadow at base], [color bounce from X onto Y].
Anatomy: natural posture, weight on [left/right] leg, [eye details].
Performance: [micro-expression detail, e.g., Duchenne smile, subtle
nostril breath].

[3 — LIGHTING]
[DP style reference, e.g., "in the style of Deakins"]:
Key: [direction, angle, hardness, color temperature].
Fill: [side or negative fill].
Rim / back: [direction if any].
Practical: [in-frame light sources if any].
Motivation: [why is the light there — window, sunset, lamp].

[4 — COMPOSITION]
Framing: [wide / medium / close-up].
Subject position: [center / left third / right third / lower third].
Camera height: [low / eye level / high].
Negative space: [where empty space lives].

[5 — CAMERA + LENS + MOTION]
Lens: [14/24/35/50/85/100mm], aperture f/[stop].
Movement: [push-in / pull-back / tracking / pan / locked-off / orbit].
Duration: [seconds].
Direction & speed: [slow, fast, smooth, handheld].

[6 — STYLE ANCHOR — optional]
"in the style of [DP / decade / film stock / aesthetic]"

[NEGATIVE]
plastic skin, deformed hands, floating objects, painted water,
t-pose, dead eyes, frozen expression, [add per scene]
```

### 范例 — woman by a pool

```
[1] A young woman in her late 20s walks slowly toward the camera
beside an outdoor pool at sunset.

[2] Subsurface scattering on skin, visible pores at 1:1, soft warm
bloom on her cheek. Cotton sundress with visible weave, natural drape
following body, wrinkle at the hip from walking motion. Pool water
shows Fresnel reflection, caustic light pattern on the floor behind
her. Contact: feet press into soft poolside tiles, subtle deformation.
Posture: weight transferring as she walks, slight shoulder lean.
Eyes: catchlight from sky, subtle Duchenne smile breaks at midpoint.

[3] Cinematography in the style of Emmanuel Lubezki:
natural light only, sun low on horizon camera-back, strong rim
backlight glowing her hair, lens flare. No artificial fill — let
her face fall into soft warm shadow. Warm amber palette.

[4] Subject lower third, walking from background to mid-ground.
Camera at eye level. Pool fills lower fifth as foreground.
Wide environmental composition with strong horizon line in upper third.

[5] Shot on 35mm at f/2.0. Slow steady push-in toward her over
5 seconds. Smooth gimbal, no shake. She arrives at medium close-up
as the push completes.

[6] Style: warm summer commercial aesthetic, late afternoon golden hour.

[NEGATIVE] plastic skin, deformed hands, painted water, no rim light,
flat ambient lighting, t-pose, frozen face
```

分层迭代提示：脸塑料→第 2 层；光平→第 3 层；主体丢→第 4 层；运动速度错→第 5 层。一次只改一层，不重写整稿。
