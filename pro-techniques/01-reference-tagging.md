# 🏷️ @Reference Tagging — The Director's Console

[← Back to README](../README.md)

> **The single most powerful Seedance 2.0 feature that 90% of creators still aren't using correctly.** Direct AI video generation like a film director with a shot list — assign specific roles to each reference file using `@` tags.

---

## 🎯 TL;DR

Stop typing prompts and praying. Upload up to **12 reference files** (9 images + 3 videos + 3 audio) and use `@` tags to tell Seedance exactly what role each plays.

```
"@Image1 as the main character. Reference @Video1's camera tracking. 
Background music from @Audio1. Cinematic 16:9, golden hour."
```

That's it. The model now knows: who, how to move, what to sound like.

---

## 🧠 Why This Changes Everything

Old way (text-only prompting):
- Describe character in 50 words → AI guesses appearance
- Describe motion in 30 words → AI improvises
- Hope for the best → 60% success rate

New way (`@` tagging):
- Upload character ref image → AI **locks** identity
- Upload motion ref video → AI **transfers** physics
- Upload audio track → AI **syncs** pacing
- → 90%+ success rate, 5x faster iteration

This isn't an incremental improvement. It's a **categorical shift** in how AI video gets made.

---

## 📐 The Tag Syntax

| Tag | What It Does | File Types Supported |
|-----|--------------|----------------------|
| `@Image1` to `@Image9` | Image references (max 9) | PNG, JPG, WEBP |
| `@Video1` to `@Video3` | Video references (max 3, 5s each = 15s total) | MP4, MOV, WEBM |
| `@Audio1` to `@Audio3` | Audio references (max 3) | MP3, WAV, M4A |

**Total: up to 12 reference files in a single generation.**

---

## 🎬 The 5 Reference Roles

Each reference file you upload should serve **one specific role**. Don't make AI guess — tell it.

### 1. **Character / Subject Reference** — `@Image1`
What the model uses for: face, body type, clothing, identity.

```
"@Image1 is the main character. Maintain exact facial features, 
hair, and outfit throughout. The character walks into a sunlit cafe."
```

**Best practice:** Use a clean front-facing headshot or 3/4 view. Avoid busy backgrounds, group photos, or extreme angles.

### 2. **Motion / Camera Reference** — `@Video1`
What the model uses for: camera movement, choreography, action timing, pacing.

```
"Reference @Video1's camera tracking and dolly movement. 
Apply this cinematography to a sci-fi corridor chase."
```

**Best practice:** Use clean 5-second clips with clear single motion (not multiple cuts). The model copies the *cinematography*, not the content.

### 3. **Style / Mood Reference** — `@Image2` or `@Image3`
What the model uses for: color palette, lighting, atmosphere, visual texture.

```
"Color grading, texture, and visual tone reference @Image2. 
Don't replicate composition — only mood."
```

**Best practice:** ONE style reference is enough. Stacking multiple muddies the output.

### 4. **Environment / Setting Reference** — `@Image3` or higher
What the model uses for: location specifics, props, background details.

```
"Setting matches @Image3 — same warehouse interior, 
same lighting fixtures, same props. Subject performs the action there."
```

### 5. **Audio / Rhythm Reference** — `@Audio1`
What the model uses for: pacing, emotional beats, scene rhythm, lip-sync timing.

```
"Background music from @Audio1. 
Sync motion peaks to audio drum hits at 0:03 and 0:08."
```

**Best practice:** Audio reference duration should match desired output duration (e.g., 10s audio for 10s video).

---

## ⚙️ The 3 Generation Modes

Seedance 2.0 has three modes that interact with `@` tags differently:

### Mode 1: **First/Last Frame Mode**
Pin specific images as opening/closing frames. Model generates the in-between.

```
"@Image1 as the first frame. @Image2 as the last frame.
Smooth transition over 5 seconds — character morphs from casual outfit 
in @Image1 to formal suit in @Image2."
```

**Use when:** Transformation videos, before/after, smooth morphs, controlled transitions.

📚 Deep dive: [First/Last Frame Interpolation](03-first-last-frame.md)

### Mode 2: **Image-to-Video Mode**
Single starting image + motion prompt. Most common mode.

```
"@Image1 as the starting frame. Camera slowly orbits around the subject 
clockwise, then pushes in to a close-up by 8 seconds. Cinematic lighting."
```

**Use when:** Standard image animation, single-shot videos, simple motion.

### Mode 3: **Universal Reference Mode** (the powerful one)
Multiple files, multiple roles. Full director-level control.

```
"Character from @Image1, performing the dance from @Video1, 
in the environment shown in @Image2, with music timing from @Audio1.
Medium shot transitioning to close-up at the chorus drop."
```

**Use when:** Complex scenes, music videos, multi-element compositions.

---

## 🚨 The 5 Pro Patterns

### Pattern 1: **Tag Order = Priority Weight**

Tags placed earlier in your prompt get more weight from the model. If subject identity is critical, put it first.

```
✅ Strong identity:
"@Image1 is the main character. Reference @Video1's camera movement..."

❌ Weak identity (motion overpowers face):
"Reference @Video1's full motion sequence. Use @Image1 as the character."
```

### Pattern 2: **Explicit Weighting Syntax**

For maximum control, declare percentage weights:

```
"@Image1 (70% weight) provides exact facial features and clothing.
Reference walking motion of @Video1 (30% weight) but do not change 
the subject's face or outfit."
```

**Why this matters:** Without weighting, motion references can "melt" your character's face when transferring action.

### Pattern 3: **Semantic Tags > Numeric Tags**

For complex multi-reference prompts, rename tags semantically:

```
❌ Confusing:
"@Image1 + @Image2 + @Image3 + @Video1 + @Audio1..."

✅ Clear:
"@lead_character + @urban_night_style + @slow_dolly_motion + @dramatic_voice..."
```

The model accepts both. Semantic tags reduce errors in long prompts.

### Pattern 4: **Avoid Contradictions**

The fastest way to get flickering, glitchy output:

```
❌ Contradiction:
"Fast motion sequence. Reference @Video1's slow-motion movement."
(text says fast, video ref says slow → logic loop → flicker)

✅ Aligned:
"Reference @Video1's slow-motion movement. Maintain that pacing throughout."
```

### Pattern 5: **Duration Sync**

If using audio or video references for timing, match their length to your output:

```
✅ 10-second output:
- @Audio1 = 10-second clip
- @Video1 motion = 10-second clip

❌ Mismatch:
- 10-second output
- @Audio1 = 30-second clip
- @Video1 = 5-second loop
(Model has to compress/stretch → unpredictable rhythm)
```

---

## 🎯 Real Working Prompts

### Example 1: Character Performs Reference Motion

**Use case:** Make any character perform a specific dance or action.

```
@Image1 is the main character — maintain exact facial features, 
outfit (white t-shirt, dark jeans), and body proportions.

Reference @Video1's choreography — copy the timing, energy, and movement 
sequence exactly. Do not modify the subject's appearance.

Setting: minimalist white studio, soft three-point lighting, 
cyclorama backdrop. Subject is centered, full body in frame.

Cinematic 16:9, 24fps, 8 seconds total. 
@Image1 (75%) provides identity. @Video1 (25%) provides motion only.
```

### Example 2: Scene Composition with Multiple References

**Use case:** Cinematic scene combining character, environment, and mood.

```
Character from @Image1 walks slowly through the location shown in @Image2.

Reference @Video1's camera tracking — handheld follow-shot from behind, 
maintaining medium-wide framing throughout.

Color grading, atmosphere, and time-of-day match @Image3 — 
golden hour, warm amber tones, soft volumetric light.

Audio: ambient room tone from @Audio1, no music.

10-second continuous shot, 16:9 cinematic, 24fps.
Identity priority: @Image1 face stays identical throughout.
```

### Example 3: Music Video with Beat Sync

**Use case:** Choreography synchronized to specific audio beats.

```
@Image1 is the main performer — maintain exact look throughout.

Setting: neon-lit underground club, fog, laser lights cutting through smoke.
Color palette references @Image2 (deep magenta + electric blue).

Audio: @Audio1 as music track. 
SYNC IMPORTANT — performer's movement peaks must hit:
- Drum kick at 0:02 = pose freeze
- Snare hit at 0:04 = sharp head turn
- Beat drop at 0:08 = full-body movement

Camera: dynamic — wide → medium → close-up cuts every 2 seconds.
9:16 vertical for TikTok, 12 seconds, 24fps.
```

---

## 🛠️ Common Failures & Fixes

### Failure 1: "Character face changes mid-video"

**Cause:** Motion reference is overpowering identity reference.

**Fix:**
```
Add explicit identity locking:
"@Image1 (80% weight) — character face MUST remain identical 
throughout the entire video. Do not deform, morph, or shift facial features."
```

### Failure 2: "Camera doesn't follow the reference"

**Cause:** Reference video has multiple cuts or unstable motion.

**Fix:** Use a 5-second clip with single continuous camera movement. Re-edit reference if needed.

### Failure 3: "Audio sync is off"

**Cause:** Audio reference duration ≠ output duration.

**Fix:** Trim audio to exact output length before uploading. Use timestamps for critical sync points.

### Failure 4: "Style references blur the subject"

**Cause:** Too many style references competing.

**Fix:** Use only ONE style reference. Multiple style refs = confused output.

### Failure 5: "Reference tag not recognized"

**Cause:** Typo in tag syntax (e.g., `@image1` lowercase, `@Image-1` with dash).

**Fix:** Exact syntax — `@Image1` (capital I, no dash, sequential number).

---

## 💎 Advanced: The 12-Reference Maximum Setup

For most ambitious productions, use the full reference budget:

```
References uploaded:
- @Image1: Character A face/identity
- @Image2: Character B face/identity (multi-character scene)
- @Image3: Wardrobe/costume reference for both
- @Image4: Environment/location
- @Image5: Style/color palette anchor
- @Image6: Specific prop detail
- @Image7-9: (reserved for variation)
- @Video1: Camera movement reference
- @Video2: Action/choreography reference
- @Video3: (reserved for transition reference)
- @Audio1: Music track
- @Audio2: Dialogue/voice reference
- @Audio3: Ambient sound reference

Prompt structure:
"@Image1 (Character A, 60%) and @Image2 (Character B, 60%) 
in setting from @Image4. Both wear costumes matching @Image3.
Style/color palette references @Image5.

Camera movement from @Video1 (handheld follow). 
Character B performs motion from @Video2 in the climax beat.

Music: @Audio1 throughout. Ambient sound: @Audio2 layered.

[00:00-00:04] Wide establishing — both characters enter frame
[00:04-00:08] Medium 2-shot — dialogue beat
[00:08-00:12] Climax — Character B action (matches @Video2)
[00:12-00:15] Aftermath — wide pull-out

Cinematic 16:9, 24fps, 15 seconds, 2K.
Identity locked across all frames."
```

This is **director-level control** in a single API call. No other AI video tool offers this.

---

## 🎓 Practice Exercises

To master `@` tagging, try these in order:

1. **Beginner:** Upload one character image. Use `@Image1` to animate it walking.
2. **Intermediate:** Add motion reference video. Make character perform that motion.
3. **Advanced:** Combine character + motion + style + audio (4 references, multi-modal).
4. **Expert:** Use 12-reference maximum setup with semantic tags and explicit weights.

Each level is roughly 10x more controllable than the last.

---

## 🔗 Related Techniques

- [Motion Transfer](02-motion-transfer.md) — Deep dive on transferring motion from videos
- [First/Last Frame Interpolation](03-first-last-frame.md) — Specific use of `@Image1 first frame`
- [Audio-Driven Rhythm](05-audio-driven-rhythm.md) — Mastering `@Audio1` for pacing
- [Timestamp Editorial Cuts](04-timestamp-cuts.md) — Combine with `@` tags for multi-shot

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
