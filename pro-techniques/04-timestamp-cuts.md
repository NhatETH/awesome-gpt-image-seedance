# 🎬 Timestamp Editorial Cuts — `[00:00-00:05]` Syntax

[← Back to README](../README.md)

> **The single highest-leverage technique for multi-shot Seedance output.** Use timestamp brackets to force editorial cuts at precise moments — turning one generation into a multi-shot edited sequence.

---

## 🎯 TL;DR

```
[00:00-00:03] Wide establishing shot — character walks into cafe
[00:03-00:07] Medium 2-shot — sits down across from friend  
[00:07-00:12] Close-up — laughs at something said
[00:12-00:15] Wide pull-out — leaves together
```

Seedance reads these brackets as **hard editorial cuts**, not descriptive labels. The result: one generation produces 4 distinct shots edited together.

This is the technique top creators use for narrative content. Most tutorials don't mention it.

---

## 🧠 Why This Changes Everything

Without timestamps, Seedance generates one continuous shot. To get multi-shot output, you'd need:
- Generate shot 1 (5 min, $2.50)
- Generate shot 2 (5 min, $2.50)
- Generate shot 3 (5 min, $2.50)
- Generate shot 4 (5 min, $2.50)
- Edit together in CapCut (30 min)
- **Total: 50 min, $10**

With timestamps:
- Generate one prompt with timestamp brackets (5 min, $3)
- **Total: 5 min, $3**

**60% time savings, 70% cost savings, character consistency automatic.**

---

## 📐 The Syntax

### Basic Format
```
[MM:SS-MM:SS] Shot description
```

### Examples
```
[00:00-00:05] First shot description
[00:05-00:10] Second shot description
[00:10-00:15] Third shot description
```

### Alternative Formats (also work)
```
(0-3s) ...
[0:03-0:07] ...
[3s-7s] ...
```

But `[00:00-00:05]` (zero-padded MM:SS) is the most reliable.

---

## 🎬 The 5 Pattern Library

### Pattern 1: **Drama Scene (4 shots in 12 seconds)**

```
@Image1 is the main character. Maintain identity throughout all shots.

[00:00-00:03] WIDE ESTABLISHING. Character enters dimly lit room, 
hesitant body language. Camera at door, character walks toward camera.

[00:03-00:06] MEDIUM SHOT. Character sits at desk, opens letter slowly. 
Camera at desk level, slight handheld feel.

[00:06-00:09] EXTREME CLOSE-UP. Eyes scanning the letter, 
emotion building — tear forms in corner of eye.

[00:09-00:12] WIDE PULL-OUT. Character collapses head into hands, 
camera retreats to doorway, isolating them in frame.

Cinematic 16:9, 24fps, anamorphic lens character, 
warm tungsten interior lighting throughout.
Character identity LOCKED across all 4 shots.
```

**Why this works:** Four distinct shot types (wide → medium → ECU → wide) create classic dramatic build. Timestamps force the cuts.

### Pattern 2: **Music Video (Beat-Synced 8 cuts)**

```
@Image1 as performer. Reference @Audio1 for music timing.

[00:00-00:02] HERO POSE wide shot, performer centered, neon lighting.
[00:02-00:03] DETAIL of hand reaching toward camera (fast cut).
[00:03-00:05] MEDIUM choreography sequence beat 1.
[00:05-00:06] CLOSE-UP face, lipsync-like expression.
[00:06-00:08] WIDE full-body dance moves, multiple angles implied.
[00:08-00:09] DETAIL of feet doing footwork.
[00:09-00:11] MEDIUM dynamic pose change with hair flip.
[00:11-00:12] HERO FINAL POSE matching opening pose.

9:16 vertical, 24fps, neon underground club aesthetic.
Cuts must be sharp on each timestamp boundary — match music beat.
```

**Why this works:** Music videos need rhythmic cuts. Timestamps at musical beat boundaries create the rhythm.

### Pattern 3: **Tutorial / Process (5 logical steps)**

```
[00:00-00:03] STEP 1 — wide shot of empty workspace, hands enter frame with materials.
[00:03-00:06] STEP 2 — overhead close-up of materials being arranged.
[00:06-00:09] STEP 3 — medium shot of process happening, hands working.
[00:09-00:12] STEP 4 — close-up detail of result emerging.
[00:12-00:15] STEP 5 — wide pull-back showing finished result presented.

Locked overhead/45° camera angles for steps 1-4. Wide pull-back for step 5.
Bright clean lighting, kitchen/workshop aesthetic.
```

**Why this works:** Process content benefits from logical step segmentation. Timestamps map to teaching beats.

### Pattern 4: **Narrative (Story Arc in 12 seconds)**

```
@Image1 as protagonist. Maintain identity.

[00:00-00:03] ACT 1 SETUP — protagonist in normal world (cafe scene).
[00:03-00:06] INCITING INCIDENT — phone rings, expression changes.
[00:06-00:09] ACT 2 RISING ACTION — running through city streets, urgency.
[00:09-00:12] ACT 3 RESOLUTION — arrives at door, hand reaches for handle, freezes on knock moment.

Story arc must be visible across cuts. Each timestamp = beat shift.
Cinematic 16:9, anamorphic, golden hour outdoor with cool interior contrast.
```

**Why this works:** Three-act structure compressed into 12 seconds. Each timestamp = act boundary.

### Pattern 5: **Product TVC (Brand Story Arc)**

```
[00:00-00:02] PROBLEM — abstract visualization of need (frustration, friction).
[00:02-00:05] SOLUTION INTRO — product appears, hero shot moment.
[00:05-00:08] DEMONSTRATION — product in use, beauty pass on materials.
[00:08-00:11] LIFESTYLE INTEGRATION — happy user, normal life enhanced.
[00:11-00:14] BRAND CLOSE — logo/product final hero shot, tagline space.
[00:14-00:15] FADE TO BRAND.

Premium TVC aesthetic — Wong Kar-wai meets Apple keynote.
Anamorphic 2.39:1, 24fps, refined warm color palette.
Brand identity unified across all 5 acts.
```

**Why this works:** Standard TVC structure (problem → solution → demo → lifestyle → brand). Timestamps map to ad beats.

---

## ⚙️ The Pro Patterns

### Pattern A: **Asymmetric Pacing**

Not all shots should be equal length. Map durations to importance:

```
[00:00-00:01] FAST SETUP — 1 second establishing
[00:01-00:08] SUSTAINED MAIN — 7 seconds for important action
[00:08-00:09] PUNCTUATION — 1 second sharp cut
[00:09-00:15] BREATHING ROOM — 6 seconds to land emotion
```

Short setups + long sustained shots + short punctuation = cinematic pacing.

### Pattern B: **Slow-Motion Embedding**

Specify slow-motion within timestamps:

```
[00:00-00:03] Normal speed — character running toward camera
[00:03-00:05] SLOW MOTION (0.5x) — leap into the air, climax
[00:05-00:08] Normal speed — landing and continuing
```

The model interprets "SLOW MOTION" within bracket as time dilation in that segment.

### Pattern C: **Match Cuts (advanced)**

Specify visual match across cut boundaries:

```
[00:00-00:04] Hand reaches toward apple on counter, picks up.
[00:04-00:08] MATCH CUT — same hand position, but now different setting/era. 
Continuation of motion across cut.
```

Match cuts create surprising temporal/spatial jumps. Pro storytelling tool.

### Pattern D: **Audio Bridge**

Audio continues across cuts even when visuals change:

```
@Audio1 as continuous score throughout entire video.

[00:00-00:04] Visual: morning routine
[00:04-00:08] Visual: commute (audio continues)
[00:08-00:12] Visual: arriving at destination (audio continues)
[00:12-00:15] Visual: final beat (audio crescendo)

Music ties all cuts emotionally.
```

### Pattern E: **Camera Continuity Across Cuts**

Lock camera character across cut boundaries:

```
All shots use anamorphic lens character (subtle horizontal flares, 
2.39:1 framing, slight bokeh).

[00:00-00:04] WIDE anamorphic.
[00:04-00:08] MEDIUM anamorphic.
[00:08-00:12] CLOSE anamorphic.

Lens character remains consistent — feels like one DP shot all of them.
```

---

## 🚨 Common Failures

### Failure 1: "Cuts don't happen at timestamp boundaries"

**Cause:** Timestamp syntax incorrect or model didn't recognize.

**Fix:** Use exact `[00:00-00:05]` format. Avoid spaces inside brackets. Verify each timestamp is on its own line.

### Failure 2: "Character changes between cuts"

**Cause:** Identity not locked strongly enough.

**Fix:**
```
At top of prompt:
"@Image1 is the main character. 
Identity LOCKED — same face, same outfit, same body proportions 
across ALL shots. No drift between timestamps."
```

### Failure 3: "Cuts feel jarring / discontinuous"

**Cause:** Insufficient logical connection between shots.

**Fix:** Use logical bridges:
- Eyeline match (character looks → next shot shows what they see)
- Action continuity (action begun in shot 1 completes in shot 2)
- Audio bridge (sound continues across cut)

### Failure 4: "Total duration doesn't match"

**Cause:** Timestamps add up to more or less than 15 seconds.

**Fix:** Verify math. All timestamps should fit within Seedance's 15-second max:
```
[00:00-00:03] = 3 seconds
[00:03-00:08] = 5 seconds
[00:08-00:15] = 7 seconds
Total = 15 seconds ✓
```

### Failure 5: "AI ignored some timestamps"

**Cause:** Too many timestamps in too short a duration.

**Fix:** Don't try to fit more than 6-7 cuts in 15 seconds. Each shot needs minimum 1.5-2 seconds to read clearly.

---

## 💎 The Killer Combinations

### Combo 1: Timestamps + Reference Tags

```
@Image1 is the main character. @Audio1 as music.

[00:00-00:03] ESTABLISHING — character in setting, audio building.
[00:03-00:07] CHOREOGRAPHY — character performs motion from @Video1, 
audio drop at 0:05.
[00:07-00:12] HERO SEQUENCE — multi-angle dance coverage, beats sync.
[00:12-00:15] CLOSING POSE — final beat hold, audio fade.

All four references work together within timestamp structure.
```

This is the maximum-control setup. Timestamps + `@` tags = director-grade control.

### Combo 2: Timestamps + First/Last Frame

```
@Image1 as opening frame. @Image2 as closing frame.

[00:00-00:01] @Image1 state held briefly.
[00:01-00:13] Long transformation phase — 12 seconds of morph.
[00:13-00:15] @Image2 state held briefly.

Dramatic transformation with breathing room before/after.
```

Combines transformation control with temporal pacing.

### Combo 3: Timestamps + Audio Beat Sync

```
@Audio1 has clear beats at 0:02, 0:05, 0:08, 0:12.

[00:00-00:02] Setup, audio building.
[00:02-00:05] FIRST BEAT — sharp action, motion peak.
[00:05-00:08] SECOND BEAT — different angle, motion peak.
[00:08-00:12] THIRD BEAT — climactic moment.
[00:12-00:15] FINAL BEAT — resolution.

Cuts AND motion peaks both align to audio beats.
```

This is how viral music videos achieve their satisfying rhythm.

---

## 🎯 Real-World Use Cases

### Use Case 1: Drama Short Trailers
12-second trailer that establishes character → conflict → cliffhanger.

### Use Case 2: Tutorial / How-To
5-step process compressed into 15 seconds, each step visible.

### Use Case 3: Music Video Snippets
Multi-cut performance content syncing to audio peaks.

### Use Case 4: Brand Stories
TVC-style problem → solution → product → lifestyle → brand.

### Use Case 5: Travel B-Roll
Multiple location cuts showing journey, all generated in one call.

### Use Case 6: Sports Highlight Compilation
3-4 athletic moments compiled with consistent player identity.

---

## 📐 The Timestamp Quality Checklist

Before generating, verify:

- [ ] **Each timestamp on its own line** (newline after each)
- [ ] **Zero-padded format** `[00:00-00:05]` not `[0-5]`
- [ ] **Math adds up** to ≤ 15 seconds total
- [ ] **Each shot ≥ 1.5 seconds** (minimum readable duration)
- [ ] **Maximum 7 shots** in 15 seconds (rule of thumb)
- [ ] **Logical flow** between shots (eyeline, action, or audio bridge)
- [ ] **Identity locked** for any recurring character/object

If any unchecked → revise before submitting.

---

## 🎓 Practice Path

### Level 1: 3-Cut Sequence (Beginner)
3 shots in 9 seconds. Character walks → sits → reacts. Verify cuts happen at boundaries.

### Level 2: 5-Cut Drama (Intermediate)
5 shots forming mini story. Wide → medium → close → reaction → wide pull-out.

### Level 3: 6-Cut Music Video (Advanced)
With audio reference. Cuts on beats. Visual rhythm matches audio.

### Level 4: 7-Cut Brand TVC (Expert)
Problem → solution → demo → lifestyle → brand structure with anamorphic consistency.

### Level 5: Multi-Reference + Timestamps (Pro)
Combine `@` tags + first/last frame + timestamps. Full director control.

---

## 🔗 Related Techniques

- [@Reference Tagging System](01-reference-tagging.md) — Combine with timestamps for full control
- [Motion Transfer](02-motion-transfer.md) — Use motion refs within timestamp brackets
- [Audio-Driven Rhythm](05-audio-driven-rhythm.md) — Sync timestamps to audio beats
- [Physics Language](06-physics-language.md) — Detail physics within each timestamp

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
