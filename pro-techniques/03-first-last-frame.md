# 🖼️ First/Last Frame Interpolation

[← Back to README](../README.md)

> **The cleanest way to make transformation videos.** Pin a starting image and ending image — Seedance generates the smooth in-between automatically.

---

## 🎯 TL;DR

```
"@Image1 as the first frame.
@Image2 as the last frame.
Smooth 5-second transition between them."
```

That's the entire technique. AI handles the morphing logic.

Perfect for: transformations, before/after, time progression, controlled morphs.

---

## 🧠 Why This Works

Most "transformation" videos in AI fail because the model has to imagine *both* states AND the transition. That's three tasks at once → drift, glitches, identity loss.

First/Last Frame mode flips it:
1. You provide **both endpoints** (no imagination needed for those)
2. AI only has to solve the **transition** (one task)
3. Identity is preserved at both ends → consistent middle

This is why the technique works so reliably for transformation content.

---

## 📋 What This Mode Is Best For

### ✅ Killer Use Cases

- **Henshin transformations** — outfit/identity change (your normal self → warrior version)
- **Before/After reveals** — renovation, makeover, restoration
- **Aging / time progression** — young → old, modern → vintage
- **Style morphs** — realistic → animated, photo → painting
- **Object transformations** — caterpillar → butterfly, ice → flame
- **Architectural reveals** — empty lot → finished building

### ❌ Not Great For

- **Multi-step narratives** — only handles A → B, not A → B → C → D
- **Complex motion within transition** — not the right tool for a fight scene
- **Variable timing** — assumes linear morph from start to end

For multi-step or complex motion, use [Timestamp Editorial Cuts](04-timestamp-cuts.md) instead.

---

## 🎬 The 5 Pattern Library

### Pattern 1: **Henshin Transformation**

The viral format — your everyday self transforming into warrior/anime version.

```
@Image1 as the first frame — modern casual outfit, contemporary setting, 
neutral lighting.

@Image2 as the last frame — same person but in samurai armor, 
feudal Japan setting, dramatic golden hour.

Transformation logic:
- 0-1s: subject standing in modern setting
- 1-3s: particle effects swirl, environment shifts to feudal Japan, 
  outfit morphs from casual to samurai
- 3-5s: full samurai pose in feudal setting

THE FACE STAYS LOCKED throughout — same identity, only outfit and setting change.
Cinematic 9:16 vertical, 5 seconds, 24fps, anime intro aesthetic.
```

**Why it works:** Two clear endpoints with clear identity in both. AI handles the magical particle morph.

### Pattern 2: **Before/After Reveal**

Clean transformation showing improvement or change.

```
@Image1 as the first frame — empty unrenovated apartment, harsh fluorescent light, 
bare walls, dust on floor.

@Image2 as the last frame — same apartment fully renovated and styled, 
warm interior lighting, furniture in place, plants, art on walls.

Transition: 8-second smooth morph showing transformation. 
Time-lapse feel — paint applies itself, furniture appears, 
light becomes warmer, plants grow.

Camera: locked wide shot, identical framing in both endpoints.
8 seconds, 16:9, 24fps.
```

**Why it works:** Same camera position in both endpoints means the transition shows pure content change, not camera movement.

### Pattern 3: **Time Progression**

Showing aging, evolution, or temporal change.

```
@Image1 as the first frame — character at age 25, modern setting, contemporary fashion.

@Image2 as the last frame — same character at age 65, same physical location, 
dressed for older age, gray hair, weathered features.

Transition: 6-second progression showing realistic aging.
- Hair gradually grays
- Subtle wrinkles appear at corners of eyes and mouth
- Posture shifts slightly
- Background world ages too — slight wear on environment

Camera: locked medium shot, identical framing.
THE PERSON IS THE SAME PERSON — bone structure, eye color, 
distinguishing features all consistent.
6 seconds, 16:9, 24fps, contemplative pacing.
```

**Why it works:** Identity persistence across age requires both endpoints to anchor the same person.

### Pattern 4: **Style Morph**

Realistic photo morphing into different artistic style.

```
@Image1 as the first frame — photorealistic portrait of subject.

@Image2 as the last frame — same portrait reimagined as Studio Ghibli watercolor 
illustration. Same composition, same character pose, same lighting direction — 
only style changes.

Transition: 4-second smooth morph. 
- Realistic skin → watercolor texture
- Sharp details → painterly softening
- Photographic light → illustrated light
- Background → Ghibli landscape

The face/composition stays IDENTICAL. Only rendering style transforms.
4 seconds, 16:9, 24fps.
```

**Why it works:** Same composition in both endpoints means morphing is purely stylistic, not structural.

### Pattern 5: **Architectural / Environmental Reveal**

Showing space transforming over time.

```
@Image1 as the first frame — empty grass field at sunrise, 
no buildings, peaceful nature.

@Image2 as the last frame — modern architectural masterpiece on the same field, 
same sunrise lighting.

Transition: 10-second time-lapse style.
- Foundation appears
- Walls rise
- Roof completes
- Glass installs
- Final lighting matches @Image2 exactly

Camera: identical wide angle in both endpoints. Locked.
10 seconds, 16:9 cinematic, 24fps.
```

**Why it works:** Architectural reveals are intuitive for "build sequence" mental model. AI handles the construction logic well.

---

## 🚨 Common Failures

### Failure 1: "Face changes between first and last frame"

**Cause:** Endpoints have inconsistent character appearance.

**Fix:** Generate both endpoint images with same character bible / reference image. Use Nano Banana 2 or FLUX 1.1 Pro for consistent face identity.

```
"@Image1 (75% identity weight from face). 
@Image2 (75% identity weight from face). 
The PERSON in both images is the SAME PERSON — 
maintain bone structure, eye position, distinguishing features."
```

### Failure 2: "Transition is jarring"

**Cause:** Endpoints are too different — AI can't find smooth path.

**Fix:** 
- Make endpoints share more elements (same camera angle, same general lighting direction)
- Reduce difference magnitude (shorter morph = less stress)
- Add intermediate description in prompt to guide morph path

### Failure 3: "Wrong direction of transformation"

**Cause:** AI defaulted to most likely interpretation.

**Fix:** Specify exactly:
```
"Transition order: START at @Image1 → END at @Image2.
Do not reverse. Begin with state in @Image1, end with state in @Image2."
```

### Failure 4: "Camera moves when it shouldn't"

**Cause:** AI interpreted slight differences as camera movement.

**Fix:**
```
"LOCKED CAMERA throughout entire transition.
Same framing, same focal length, same position in both endpoints.
ONLY content within frame transforms — camera does not move."
```

### Failure 5: "Transformation happens too fast/slow"

**Cause:** Default pacing doesn't match your intent.

**Fix:** Use timestamp anchors:
```
"[00:00-00:01] Initial state matches @Image1 exactly
[00:01-00:04] Transition phase — gradual morph
[00:04-00:05] Final state matches @Image2 exactly
The transformation happens in middle 3 seconds; first and last seconds are stable."
```

---

## 💎 Pro Combinations

### Combo 1: First/Last Frame + Audio Sync

```
@Image1 as first frame. @Image2 as last frame.
Reference @Audio1 for transition timing.

Sync transformation peak to audio drop at 0:03.
Before drop: subtle morph beginning.
At drop: dramatic visual transformation peak.
After drop: settling into final state.
```

This is how viral henshin videos lock perfect audio-visual sync.

### Combo 2: First/Last Frame + Style Reference

```
@Image1 as first frame (current state).
@Image2 as last frame (target state).
@Image3 as style/atmosphere reference for the transition itself.

Color palette during morph references @Image3.
Transition feel matches mood of @Image3.
```

This adds aesthetic control over the transformation phase.

### Combo 3: First/Last Frame + Multiple Subjects

```
@Image1 as first frame — both characters in scene.
@Image2 as last frame — both characters in changed scene.

Both characters maintain identity across transition.
Each character may transform independently within shared timeline.
```

For dual-subject morphs (e.g., couple ageing together).

---

## 🎯 Real-World Applications

### Application 1: Brand Transformation Reveals
Empty store → fully styled store. Old logo → new logo evolution.

### Application 2: Real Estate Showcases
Before renovation → after renovation. Day → night reveals.

### Application 3: Personal Story Content
Past self → present self. Travel beginning → travel end.

### Application 4: Fashion / Beauty
No-makeup → full glam. Casual → editorial. Day look → evening look.

### Application 5: Educational Content
Empty diagram → completed diagram. Process start → process finish.

---

## 📐 The Endpoint Quality Checklist

Both `@Image1` and `@Image2` should:

- [ ] **Same camera angle** (unless intentional camera movement)
- [ ] **Consistent identity** (if showing same character/object)
- [ ] **Compatible lighting direction** (or smooth lighting morph documented in prompt)
- [ ] **Resolution match** (similar quality avoids artifacts)
- [ ] **Composition logic** (subject in similar position)

If endpoints differ wildly → consider whether First/Last Frame is the right tool, or if you need [Timestamp Editorial Cuts](04-timestamp-cuts.md) for multi-stage transformation.

---

## 🎓 Practice Path

### Level 1: Same Subject, Outfit Change
Same person, same setting, different outfit. Easy starter.

### Level 2: Same Subject, Style Change
Photo style → illustrated style. Simple endpoints.

### Level 3: Identity Preservation Across Age
Young → old of same person. Tests identity locking.

### Level 4: Environmental Transformation
Empty space → built space. Tests environmental morph logic.

### Level 5: Multi-Element Synchronized Morph
Multiple elements all transforming at once with audio sync. Pro tier.

---

## 🔗 Related Techniques

- [@Reference Tagging System](01-reference-tagging.md) — Foundation for `@Image` syntax
- [Motion Transfer](02-motion-transfer.md) — Combine with first/last for transformation videos
- [Timestamp Editorial Cuts](04-timestamp-cuts.md) — For multi-stage transformations
- [Audio-Driven Rhythm](05-audio-driven-rhythm.md) — Sync transition to audio peaks

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
