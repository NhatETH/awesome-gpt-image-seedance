# 🎯 Motion Transfer — Animate Any Character with Any Motion

[← Back to README](../README.md)

> **The killer feature for sports, dance, and action content.** Upload a reference motion video — Seedance 2.0 transfers the exact physics, timing, and choreography to your character.

---

## 🎯 TL;DR

Want your character doing a perfect basketball crossover? A specific dance move? A sword fight sequence? Don't try to describe it in 200 words. Upload a 5-second reference video and let the AI transfer the motion.

```
"@Image1 is the main character. 
Imitate the action from @Video1 — copy timing, physics, body language.
Setting: outdoor street court, golden hour, urban backdrop."
```

That's it. Motion transferred.

---

## 🧠 Why This Works

Seedance 2.0 separates **identity** (who) from **motion** (how) at the model level. When you provide:
- An image reference → it locks identity
- A video reference → it extracts motion vectors, timing, physics

The model then **rebuilds the scene** with your character performing the reference's motion. It's not video-to-video editing. It's full reconstruction with motion borrowed.

This is why the output looks natural — the AI isn't pasting your face onto someone else's body. It's generating a new performance that matches the motion blueprint.

---

## 📋 What Transfers (and What Doesn't)

### ✅ Transfers Well

- **Camera movement** — pans, zooms, dollies, orbits, handheld feel
- **Body motion** — dance moves, athletic actions, gestures
- **Timing** — pace of movement, peaks, freezes
- **Physics** — weight, momentum, impact moments
- **Spatial logic** — where things move within frame

### ❌ Doesn't Transfer

- **Facial expressions** — those come from your character image
- **Outfit / wardrobe** — locked to your character ref
- **Setting / background** — described in your prompt or referenced separately
- **Audio** — needs separate `@Audio1` reference

---

## 🎬 The 4 Motion Transfer Patterns

### Pattern 1: **Sports Action**

Best for: basketball, soccer, skateboarding, athletics, martial arts.

```
@Image1 is the main athlete — 175cm slim athletic build, 
specific jersey/uniform, locked appearance.

Reference @Video1 — copy the exact basketball crossover dribble sequence.
Match the dribbling probes, crossover direction change, and step-back finish.

Setting: outdoor street court at golden hour, 
urban graffiti walls in background, soft warm rim light.

Camera: handheld follow shot, slight low-angle, dynamic.
24fps, 16:9, 8 seconds total, cinematic feel.

@Image1 (75% identity weight). @Video1 (motion only, do not change subject's face).
```

**Why this works:** Sports motion has very specific physics (ball weight, momentum on direction change, foot planting). AI struggles to generate this from text alone. Reference video gives it the exact biomechanical pattern.

### Pattern 2: **Dance Choreography**

Best for: K-pop choreography, contemporary dance, traditional dance.

```
@Image1 is the dancer — maintain exact appearance and outfit.

Reference @Video1's full choreography sequence — copy timing, energy, 
arm movements, footwork, and body isolations exactly.

Setting: minimalist studio space, cyclorama backdrop, 
soft three-point lighting, no distracting elements.

Reference @Audio1 for music timing — 
match motion beats to audio peaks at 0:02, 0:05, 0:08.

Camera: locked wide shot showing full body, 
slight subtle drift to add cinematic feel.
9:16 vertical, 12 seconds, 24fps.
```

**Why this works:** Dance is rhythm + body coordination. Audio reference locks rhythm. Video reference locks body coordination. Image reference keeps identity. All three together = production-quality dance video.

### Pattern 3: **Action Sequence**

Best for: fight scenes, stunts, dramatic action.

```
@Image1 is the main performer — locked identity, costume, weapon.
@Image2 is the opponent — locked identity, costume.

Reference @Video1's choreographed fight sequence — 
copy attack timing, defensive movements, impact moments.
Maintain spatial relationship between fighters from the reference.

Setting: dimly lit warehouse interior, single overhead practical light, 
deep shadows, dust particles in air.

Camera: handheld with controlled shake, dynamic angle changes 
following the action arc.

Cinematic 2.39:1, 12 seconds, 24fps.
Both characters maintain identity. Only motion transfers from @Video1.
```

**Why this works:** Fight choreography requires precise timing and spatial relationships. Text descriptions get muddled. Reference video gives exact blocking.

### Pattern 4: **Subtle Performance**

Best for: facial micro-expressions, subtle gestures, emotional beats.

```
@Image1 is the actor — maintain exact appearance.

Reference @Video1's performance — copy the subtle eye movements, 
slight smile transitions, and breathing rhythm exactly.

Setting: warm interior, single window light from camera-right, 
soft falloff into shadow.

Camera: extreme close-up on face, locked frame, 
shallow depth of field with eyes in focus.

Cinematic 2.39:1, 8 seconds, 24fps.
This is a quiet emotional moment — pace must be deliberate, restrained.
```

**Why this works:** Subtle performance is the hardest thing to describe in text. "Slight smile that grows" can mean 1000 things. Reference video defines exactly what "slight" means.

---

## 🚨 Common Failures

### Failure 1: "Character morphs into reference person"

**Cause:** Motion reference is too dominant.

**Fix:**
```
Add explicit identity protection:
"@Image1 (85% weight) — character face and body MUST remain identical 
throughout. Do not blend with reference video subject's appearance.
@Video1 (15% weight) provides motion blueprint ONLY."
```

### Failure 2: "Motion looks robotic / unnatural"

**Cause:** Reference video has too many cuts or is too short for the motion.

**Fix:** 
- Use 5-second continuous reference clips
- Avoid choppy edits
- Make sure motion completes within reference duration

### Failure 3: "Action peak doesn't land"

**Cause:** Output duration ≠ reference duration.

**Fix:**
```
Match durations:
- Reference video: 5 seconds containing one complete action
- Output: 5 seconds OR explicit timestamps:

"[00:00-00:02] Setup phase — match @Video1 frames 0-2s
[00:02-00:04] Action peak — match @Video1 frames 2-4s
[00:04-00:05] Recovery — match @Video1 frames 4-5s"
```

### Failure 4: "Motion happens in wrong direction"

**Cause:** AI flipped the action axis.

**Fix:** 
```
Specify direction explicitly:
"Subject moves left-to-right (matching @Video1 direction). 
Do not mirror or flip the action."
```

### Failure 5: "Background doesn't make sense for the motion"

**Cause:** Setting prompt conflicts with motion reference's spatial logic.

**Fix:** Choose settings that physically accommodate the motion. A basketball crossover doesn't make sense in a grocery aisle.

---

## 💡 Pro Tips

### Tip 1: Use Slow-Mo Reference for Crisp Action

Reference videos shot or edited at slow-motion give cleaner motion vectors. The AI extracts more detail. Final output can be at normal speed — the AI rebuilds appropriate timing.

### Tip 2: Stack References for Complex Action

For very specific sports/action:
- `@Video1` for the camera movement
- `@Video2` for the body action

```
"Camera movement from @Video1. Body action from @Video2. 
Combine into single shot."
```

This is the pro setup competitor tutorials don't cover.

### Tip 3: Animate Posters / Static Art

Motion transfer works for animation posters too:

```
"@Image1 is a character poster. 
Reference @Video1 — same character pose breathes/idles slightly with realistic micro-motion.
Subtle: chest rise/fall, eye blinks, hair drift in still air."
```

Result: poster comes alive without losing the static composition feel.

### Tip 4: Sports Photography → Sports Video

Famous sports photography can be turned into action videos:

```
"@Image1 is the iconic moment. 
Reference @Video1's similar action — extend the moment into 5 seconds 
showing approach, peak (matching @Image1), and follow-through."
```

This is THE technique for sports content creators.

---

## 🎯 Real-World Use Cases

### Use Case 1: Athlete Highlight Reels
Upload athlete face/jersey image. Upload reference highlight motion. Generate "what-if" highlights from photos.

### Use Case 2: Dance Cover Videos
Generate dance covers without filming — character image + reference choreography = cover video.

### Use Case 3: Brand Ambassador Content
Brand ambassadors performing complex actions without expensive shoots — single photo + reference action = brand content.

### Use Case 4: Memorial / Historical Recreation
Bring historical figures to life with respectful motion (e.g., historical leader giving speech, with reference video providing posture/gesture).

### Use Case 5: Fitness / Training Content
Trainer character performing exercise — reference video locks form, character ref locks branding/identity.

---

## 📐 The Reference Quality Checklist

Before uploading reference videos, verify:

- [ ] **Single continuous shot** (no cuts within 5s)
- [ ] **Clear primary motion** (not multiple things happening)
- [ ] **Stable enough to read** (not extreme handheld shake unless that's intended)
- [ ] **Adequate lighting** (model can see motion clearly)
- [ ] **Subject fills frame appropriately** (motion is the focus)
- [ ] **Duration matches output target** (or use timestamp mapping)

If any unchecked → re-edit reference before uploading.

---

## 🎓 Practice Sequence

### Beginner: Single Motion Transfer
Take one character image + one simple motion video (walking, waving). Generate. See if motion transfers.

### Intermediate: Sports Motion
Character image + basketball/soccer reference. Add setting prompt. Iterate to lock identity while keeping motion.

### Advanced: Multi-Reference Action
Character + camera reference + motion reference + audio. Combine all four. This is production tier.

### Expert: Choreographed Sequence
12-reference maximum setup. Multiple characters, multi-shot timing, sync points. Festival-quality output.

---

## 🔗 Related Techniques

- [@Reference Tagging System](01-reference-tagging.md) — Foundation
- [First/Last Frame Interpolation](03-first-last-frame.md) — Combine with motion transfer for transformations
- [Audio-Driven Rhythm](05-audio-driven-rhythm.md) — Sync motion to audio
- [Physics Language](06-physics-language.md) — Specify motion details

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
