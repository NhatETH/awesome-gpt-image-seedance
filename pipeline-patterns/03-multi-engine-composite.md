# 🎨 Multi-Engine Composite

[← Back to README](../README.md)

> **The studio-grade workflow.** No single AI image model is best at everything. Combine GPT Image 2 (layout), Nano Banana 2 (faces), FLUX 1.1 Pro (textures), Recraft V3 (typography). Each does what it's best at.

---

## 🎯 TL;DR

```
Layer 1: GPT Image 2     → Composition, layout, text rendering
Layer 2: Nano Banana 2   → Face/identity refinement
Layer 3: FLUX 1.1 Pro    → Material/texture detail
Layer 4: Recraft V3      → Typography, branded elements
Layer 5: Seedance 2.0    → Animation
```

Each model does its best work. Composite the strongest layers. Output: production-grade.

---

## 🧠 Why Single-Model Fails at Premium Quality

**GPT Image 2 strengths:** Composition, text rendering, world knowledge, complex scenes.
**GPT Image 2 weaknesses:** Asian face consistency (drift), hands, fine textures.

**Nano Banana 2 strengths:** Asian/diverse face fidelity, character consistency.
**Nano Banana 2 weaknesses:** Complex compositions, text in image.

**FLUX 1.1 Pro strengths:** Skin texture, hands, materials, photorealism.
**FLUX 1.1 Pro weaknesses:** Text rendering, complex layouts.

**Recraft V3 strengths:** Typography, vector-perfect text, brand assets.
**Recraft V3 weaknesses:** Photorealistic faces.

If you use ONE model, you accept ALL its weaknesses. Multi-engine = best of all.

---

## 🎬 The Composite Workflow

### Step 1: GPT Image 2 — Layout & Composition

Generate the scene with composition, lighting, environment:

```
"Cinematic 16:9 portrait composition. 
Subject placed using rule of thirds, looking off-camera left.
Setting: cafe interior, golden hour window light from camera-right.
Subject is a 30-year-old [generic description].
Wardrobe: [details].
Mood: contemplative."
```

This gives you: **the picture's bones**.

### Step 2: Nano Banana 2 — Face Refinement

Take the result, send to Nano Banana 2 with face-specific prompt:

```
"Refine the face in this image to match this reference:
[Upload character reference photo]

Maintain composition, lighting, wardrobe, environment exactly.
ONLY refine the face — features, skin, expression — to match reference.
Photorealistic skin, natural features."
```

This gives you: **identity locked**.

### Step 3: FLUX 1.1 Pro — Material/Texture Detail

Send refined image to FLUX with material focus:

```
"Enhance material textures in this image:
- Skin: realistic pores, subsurface scattering
- Fabric: thread-level detail in clothing
- Surfaces: appropriate texture for materials shown
- Lighting interactions: realistic light scattering

Maintain composition, face, layout exactly.
ONLY enhance texture and material realism."
```

This gives you: **photorealistic finish**.

### Step 4: Recraft V3 — Typography (if needed)

For images with text/branding, Recraft handles typography Cleanly:

```
"Add this typographic element to the image:
- Text: '[YOUR TEXT]'
- Position: [WHERE]
- Style: [DESCRIPTION]
- Must be sharp, legible, professionally typeset"
```

### Step 5: Seedance 2.0 — Animation

Take the multi-engine refined image as reference, animate:

```
@Image1 = the multi-engine composited final image.

Generate cinematic motion:
[Action description]
[Camera movement]
[Duration]

LOCK identity from @Image1 — face, wardrobe, materials all preserved.
24fps, 16:9 cinematic, anamorphic character.
```

---

## 💰 Cost Breakdown (single hero shot)

| Step | Tool | Cost | Time |
|------|------|------|------|
| Layout | GPT Image 2 | $0.50 | 30s |
| Face refine | Nano Banana 2 | $0.40 | 30s |
| Texture | FLUX 1.1 Pro | $0.40 | 45s |
| Typography (optional) | Recraft V3 | $0.30 | 30s |
| Animation | Seedance 2.0 | $2.50 | 5min |
| **Total** | — | **$4.10** | **~7 min** |

For premium content. Standard single-engine would be $0.50 image + $2.50 video = $3.00 — but with quality compromises that limit production use.

---

## 🚨 Common Failures & Fixes

### Failure 1: "Each step alters previous step's strengths"

**Cause:** Each model "improves" what previous model did well.

**Fix:** Be explicit about what to NOT change:
```
"ONLY modify [SPECIFIC ASPECT]. Maintain everything else from input image exactly."
```

### Failure 2: "Identity drifts across composites"

**Cause:** Each refinement step can shift face slightly.

**Fix:** 
- Use same reference photo at every step
- Use semantic locks: "Reference photo for identity remains the source of truth"
- Generate face FIRST, composite into other elements rather than refining face last

### Failure 3: "Cost runaway"

**Cause:** Trying multi-engine on every shot.

**Fix:** Reserve multi-engine for HERO shots:
- Hero/key shots: Multi-engine ($4-8 each)
- B-roll / supporting: Single-engine ($1-3 each)
- 80/20 rule: 20% of shots get 80% of polish budget

### Failure 4: "Visible artifacts at composite boundaries"

**Cause:** Each model has slightly different rendering.

**Fix:** 
- Run final pass through one model for unification
- Use compositing tools (Photoshop) for boundary blending
- Or accept: some artifacts at extreme zoom, invisible in normal viewing

### Failure 5: "Workflow too complex / time-consuming"

**Cause:** Doing every step on every shot.

**Fix:** Build a workflow tree:
- Quick shots: GPT Image 2 → Seedance only (2 steps)
- Standard shots: GPT Image 2 → Nano Banana → Seedance (3 steps)
- Hero shots: Full multi-engine (5 steps)

---

## 💎 Pro Patterns

### Pattern 1: Asian Face Workflow

For Asian (or any non-Western) face accuracy:
1. **Skip GPT Image 2 face generation** — known weakness
2. Generate composition WITHOUT face (or with placeholder)
3. Nano Banana 2 fills in face matching reference
4. FLUX texture pass (optional)
5. Result: dramatically better face fidelity

### Pattern 2: Text-Heavy Brand Content

For posters, packaging, UI mockups:
1. GPT Image 2 generates composition + main text
2. Recraft V3 perfects typography
3. FLUX adds material realism (paper, plastic, screen)
4. Composite

### Pattern 3: Action / Sports Realism

For believable athletic content:
1. GPT Image 2 generates pose/composition
2. FLUX 1.1 Pro adds athletic texture (sweat, fabric stretch, motion blur)
3. Nano Banana 2 face fidelity (athlete's specific look)
4. Seedance with motion reference video

### Pattern 4: Product Hero Shots

For e-commerce / advertising:
1. GPT Image 2: layout + lighting setup
2. FLUX 1.1 Pro: material accuracy (glass, metal, fabric)
3. Recraft V3: brand typography on packaging
4. Seedance: subtle motion (rotation, light play)

### Pattern 5: Cinematic Portrait

For "magazine cover" quality:
1. GPT Image 2: pose + environment
2. Nano Banana 2: face perfection
3. FLUX 1.1 Pro: skin/hair/fabric texture
4. Color grade pass in Photoshop/Lightroom
5. Seedance: subtle "living portrait" animation

---

## 🎯 When to Use Multi-Engine

### ✅ Use For
- Hero shots / key moments
- Brand / advertising content (premium expected)
- Festival / portfolio submissions
- Client deliverables at high tier
- Magazine / editorial content

### ❌ Skip For
- Quick social posts
- Iteration / drafts
- B-roll / supporting shots
- Internal mockups
- Cost-sensitive projects

---

## 🛠️ Tools Required

| Tool | Access |
|------|--------|
| GPT Image 2 | ChatGPT Plus ($20/mo) or API |
| Nano Banana 2 | Google AI Studio or API |
| FLUX 1.1 Pro | fal.ai, Replicate, or direct API |
| Recraft V3 | recraft.ai (free tier + paid) |
| Seedance 2.0 | Jimeng/Dreamina or API resellers |

Total monthly cost for serious creator: $40-100/month (subscriptions + API credits).

---

## 🔗 Related Patterns

- [9-Panel Grid as Visual DNA](01-grid-as-visual-dna.md) — Apply multi-engine to grid panels
- [Script to Scene](02-script-to-scene.md) — Use multi-engine for hero scene shots
- [@Reference Tagging](../pro-techniques/01-reference-tagging.md) — Foundation
- [Physics Language](../pro-techniques/06-physics-language.md) — Combine for max realism

---

[← Pipeline Patterns](../README.md#-pipeline-patterns) · [Main README](../README.md)
