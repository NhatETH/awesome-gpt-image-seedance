# ⚙️ Physics Language — Speak Like a Cinematographer

[← Back to README](../README.md)

> **The fastest way to make AI video stop looking like AI.** Replace vague descriptions with specific physics — the model calculates real motion instead of generic interpolation.

---

## 🎯 TL;DR

```
❌ "Car turns sharply at the corner"
✅ "Tires smoke with friction as car drifts 90 degrees, 
    weight shifts to outer wheels, suspension compresses on impact"
```

The second prompt produces cinema-grade output. The first produces generic AI.

---

## 🧠 Why This Works

Seedance 2.0 has a physics simulation layer. When you describe physics specifically:
- It calculates **friction, weight, momentum, deformation**
- It generates **secondary motion** (hair sways, fabric ripples, dust kicks up)
- It maintains **physical plausibility** across frames

When you describe vaguely:
- It interpolates **average motion** (no physics calculation)
- It misses **secondary motion** (hair stays static, fabric ignores wind)
- It defaults to **AI-looking output**

The difference is dramatic.

---

## 📐 The 5 Physics Categories

### 1. **Friction & Contact**

Specify how surfaces interact.

```
❌ "Person walks on sand"
✅ "Footprints depress sand on each step, grains scatter forward 
    as foot lifts, slight slip backward on push-off"

❌ "Skater lands trick"
✅ "Wheels strike ground with slight skid, deck flexes downward 
    on impact, body absorbs through bent knees"
```

### 2. **Momentum & Weight**

Tell the AI how heavy things are.

```
❌ "Boxer throws punch"
✅ "Body rotates from hips, weight transfers from back foot to front, 
    shoulder drives forward, fist accelerates with full body mass behind it"

❌ "Cup falls off table"
✅ "Cup tips, falls accelerating downward at 9.8 m/s², 
    shatters on impact with shards radiating outward"
```

### 3. **Material Behavior**

Describe how materials deform.

```
❌ "Hair blows in wind"
✅ "Hair strands separate and move in waves, longer pieces lag behind shorter ones, 
    individual strands catch light at varying angles"

❌ "Fabric flows"
✅ "Silk fabric ripples in slow waves, light catches the surface tension, 
    folds compress and release with breathing rhythm of subject"

❌ "Water splash"
✅ "Water droplets break apart on impact, surface tension creates spheres, 
    radial wave pattern propagates outward, smaller droplets airborne"
```

### 4. **Light Physics**

Specify how light interacts.

```
❌ "Subject in sunlight"
✅ "Direct sun creates hard shadows with sharp falloff, 
    rim light from camera-right backlights hair edges, 
    bounce light from white wall fills shadow side at 1/3 stop"

❌ "Neon scene"
✅ "Cyan neon from sign at 45° creates colored rim on subject's right cheek, 
    magenta accent from secondary sign creates fill on left, 
    light wraps softly through atmospheric haze"
```

### 5. **Atmospheric & Environmental**

Specify air quality, particles, weather.

```
❌ "Dusty room"
✅ "Visible dust particles drift in shafts of light from window, 
    motion of subject disturbs air creating localized swirl patterns"

❌ "Foggy morning"
✅ "Volumetric fog reduces visibility past 10 meters, 
    light beams from sun visible as god rays piercing through canopy, 
    moisture droplets visible on subject's hair and clothing"
```

---

## 🎬 The 6 Cinematography Vocabulary Sets

### Set 1: **Camera Movement Specifics**

```
❌ "Camera moves"
✅ "Camera dollies left at walking pace, 1 meter per second, 
    smooth steady-cam motion with subtle vertical breathing"

❌ "Camera follows"
✅ "Handheld follow-shot 1 meter behind subject, slight horizontal sway, 
    natural human walking rhythm — not robotic stabilization"

❌ "Camera zooms"
✅ "Slow optical zoom from 35mm to 85mm equivalent, 
    8-second duration, no compression artifacts, 
    background bokeh increases as focal length grows"
```

### Set 2: **Lens Character**

```
✅ "Anamorphic 2x squeeze — horizontal lens flares, 
    oval bokeh, slight barrel distortion at edges"

✅ "Vintage 1970s zoom lens — slight chromatic aberration, 
    soft falloff in corners, warm color cast"

✅ "Modern Cooke S4 prime — clinical sharpness, 
    neutral color rendition, smooth bokeh circles"

✅ "Macro 100mm — extreme shallow depth of field, 
    f/2.8 aperture, focus only on a 2cm depth plane"
```

### Set 3: **Frame Composition**

```
✅ "Rule of thirds — subject on left vertical line, 
    horizon on lower third, negative space on right"

✅ "Centered symmetry — subject precisely centered, 
    background elements mirror around vertical axis"

✅ "Dutch tilt — frame tilted 15° clockwise, 
    creates unease without subject knowing why"

✅ "Low angle hero shot — camera at knee height, 
    pointing up at 30°, subject dominates frame"
```

### Set 4: **Lighting Setups**

```
✅ "Three-point lighting:
    - Key: 45° from camera-left, soft box, 1.0x intensity
    - Fill: 30° from camera-right, smaller source, 0.5x intensity
    - Rim: behind subject from camera-right, hard light, 1.5x intensity"

✅ "Single-source motivated:
    - Practical lamp visible in frame at camera-left
    - All other light derives from this source
    - Falloff visible across face from 1.0x to 0.3x"

✅ "Available light only:
    - North-facing window light, no fill
    - Natural shadow side at 1/4 stop below highlight side
    - Subtle bounce from white walls (0.1x ambient)"
```

### Set 5: **Color Temperature & Grading**

```
✅ "Warm tungsten interior 3200K + cool exterior 6500K creates contrast"

✅ "Teal-and-orange grade: shadows pushed toward teal #008B8B, 
    highlights toward warm orange #FF8C00, mids neutral"

✅ "Bleach bypass aesthetic: low saturation, high contrast, 
    crushed blacks, slightly elevated mids"

✅ "Wong Kar-wai color grade: saturated reds and greens, 
    yellow-green mid-tones, slightly green shadows"
```

### Set 6: **Motion Speed & Quality**

```
✅ "Real-time 24fps — natural motion blur on fast movement"

✅ "Slow motion 60fps then 0.4x speed — silky smooth, 
    detail visible in fast actions"

✅ "Time-lapse 30 minutes compressed to 8 seconds — 
    stuttering motion, sun visibly arcs through sky"

✅ "Subtle floating effect — 5% slower than real-time, 
    creates dreamlike quality without being obvious"
```

---

## 🎯 Side-by-Side Comparisons

### Sport Action

❌ **Vague:**
> "Basketball player makes a slam dunk"

✅ **Physics-rich:**
> "Player explodes upward from triple-threat stance, knees extend with full force, ball cocks back behind head at peak height, body fully extended at apex, slam-down delivers ball through rim at 30°, body recoils on landing absorbing impact through bent knees, mesh net snaps upward then settles"

### Romance Scene

❌ **Vague:**
> "Couple kisses in the rain"

✅ **Physics-rich:**
> "Rain falls at varying densities, droplets bouncing off pavement create radial splashes, fabric of clothing darkens and clings as water saturates fibers, hair flattens against scalp dripping individual strands, both subjects' breath visible as warm vapor against cool air, single droplet runs down cheek tracing the jaw line"

### Product Hero Shot

❌ **Vague:**
> "Perfume bottle with light"

✅ **Physics-rich:**
> "Crystal facets refract light into prismatic rainbow patterns on surrounding surface, amber liquid inside has visible meniscus and slight viscosity slow-flow, brushed gold cap shows anisotropic reflection — different brightness depending on angle, subsurface scattering visible at edges of crystal where light enters and exits at oblique angles"

---

## 🚨 Common Mistakes

### Mistake 1: **Too Many Physics Categories at Once**

Don't overload — pick 1-2 categories per prompt.

```
❌ Overloaded: "Friction + momentum + material + light + atmospheric all at once"
✅ Focused: "Friction (sand grains scatter on each step) + atmospheric (dust visible in light beams)"
```

### Mistake 2: **Contradictory Physics**

```
❌ "Slow-motion at real-time speed" — contradiction
❌ "Heavy object floating effortlessly" — contradiction
```

Match physics descriptions to your intended speed/feel.

### Mistake 3: **Physics Without Setup**

```
❌ "Light catches the crystal facets" — but no light source described
✅ "Single key light from camera-left, light catches the crystal facets at 45°"
```

Always establish setup before describing physics interaction.

### Mistake 4: **Hyper-Detail in Wide Shots**

Don't describe macro physics in wide shots:

```
❌ Wide shot: "Each grain of sand visible on the beach"
✅ Wide shot: "Beach with visible texture, sand pattern from foot traffic"
```

Match detail level to shot scale.

---

## 💎 The 80/20 Pro Tip

You don't need physics language in every shot. Use it strategically:

- **Hero shots (the iconic moments):** Maximum physics detail
- **Establishing shots:** Light + atmosphere only
- **Reaction shots:** Just lighting setup
- **Action peaks:** Full physics (friction, momentum, material)

This concentrates the "wow" where it matters and saves prompt tokens elsewhere.

---

## 🎓 Practice Path

### Level 1: Replace 3 Vague Words
Take an existing prompt. Find 3 vague descriptions. Replace with physics specifics. Generate side-by-side.

### Level 2: Single Physics Category Mastery
Pick ONE category (e.g., friction). Master it across 5 different scenes. Generate, compare, learn what AI parses well.

### Level 3: Layered Physics
Combine 2-3 categories in single prompt. See how they interact in output.

### Level 4: Physics + Camera Vocabulary
Combine physics with cinematography vocabulary. Hero shot + lens character + lighting setup.

### Level 5: Genre-Specific Physics
Different genres need different physics. Action = friction/momentum. Drama = light/atmospheric. Master genre-physics matching.

---

## 🔗 Related Techniques

- [@Reference Tagging System](01-reference-tagging.md) — Combine with physics descriptions
- [Motion Transfer](02-motion-transfer.md) — Reference videos handle motion physics automatically
- [Timestamp Editorial Cuts](04-timestamp-cuts.md) — Use physics for hero moments within cuts
- [Audio-Driven Rhythm](05-audio-driven-rhythm.md) — Time physics peaks to audio peaks

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
