# 🎵 Audio-Driven Rhythm — Audio as Director

[← Back to README](../README.md)

> **Upload an audio track. Seedance choreographs the entire video to match its rhythm, beats, and emotional arc.** This is the most underused feature in the entire toolset.

---

## 🎯 TL;DR

```
"Reference @Audio1 as the music track.
Sync motion peaks to audio drum hits.
Cuts must happen on each downbeat at 0:02, 0:05, 0:08, 0:12.
Mood shifts when the audio changes intensity."
```

The audio is now your editor. Motion, cuts, emotion — all driven by the track.

---

## 🧠 Why This Works

Seedance 2.0 has a **dual-branch architecture** — visual and audio process simultaneously. When you upload audio:
- The model extracts beat positions, tempo, mood shifts
- It uses these as **timing anchors** for visual generation
- Motion peaks naturally align with audio peaks
- Cuts can be specified to land on beats

This is why music videos generated with audio reference feel rhythmically tight — the AI is literally choreographing to the song.

---

## 📋 What Audio Reference Controls

### ✅ Controls Well

- **Pacing** — overall video tempo matches audio tempo
- **Cut timing** — cuts land on specified beats
- **Motion peaks** — body/camera movement peaks at audio peaks
- **Mood progression** — visual energy follows audio energy curve
- **Lip-sync** (if dialogue audio) — phoneme-level accuracy across 8 languages

### ❌ Doesn't Control

- **Visual content** — that's still your prompt + image references
- **Camera movement style** — needs separate `@Video1` reference
- **Color/lighting mood** — described separately in prompt

Audio drives **WHEN** things happen, not **WHAT** happens.

---

## 🎬 The 4 Audio Patterns

### Pattern 1: **Beat-Synced Choreography**

For dance, action, music videos.

```
@Image1 as performer. @Audio1 as music track.

KEY BEATS in @Audio1:
- 0:00 — silence/intro
- 0:02 — first kick drum
- 0:04 — snare entry
- 0:06 — hi-hat doubles up
- 0:08 — BEAT DROP (most intense)
- 0:12 — return to verse rhythm

Sync performer motion to these beats:
- 0:00-0:02: subtle setup pose
- 0:02: sharp head turn (kick)
- 0:04: shoulder lock pop (snare)
- 0:06: faster footwork (hi-hat)
- 0:08: full body explosion of movement (DROP)
- 0:12: settle into rhythmic groove

12 seconds, 9:16 vertical, 24fps.
```

### Pattern 2: **Emotional Arc Mapping**

For narrative, mood pieces, cinematic content.

```
@Audio1 has emotional arc:
- 0:00-0:04: contemplative intro (soft strings)
- 0:04-0:08: building tension (strings + percussion)
- 0:08-0:12: dramatic peak (full orchestra)
- 0:12-0:15: resolution (gentle decay)

Visual energy must match this arc:
- 0:00-0:04: character contemplative, slow movement, restrained framing
- 0:04-0:08: pace increases, tighter shots, more dynamic
- 0:08-0:12: dramatic action, multiple cuts, visual climax
- 0:12-0:15: aftermath, slow pull-back, emotional rest

Cinematic 16:9, 24fps, 15 seconds total.
```

### Pattern 3: **Lip-Sync Dialogue**

For talking heads, character speaking, vocal performance.

```
@Image1 as the speaker. @Audio1 contains dialogue: 
"This changes everything we thought we knew."

Lip-sync IMPORTANT — phoneme-level accuracy.
Speaker mouth movements must match audio pronunciation exactly.

Subtle expression beats:
- "This changes" — slight emphasis, eyebrow raise
- "everything" — direct gaze intensification
- "we thought we knew" — slight head tilt, contemplative

Camera: medium close-up, locked, anamorphic 2.39:1.
Soft window light from camera-left.
8 seconds, 24fps.
```

### Pattern 4: **Ambient Atmosphere**

For B-roll, mood pieces, environmental video.

```
@Audio1 as ambient soundscape (rain + distant thunder + wind).

Visual rhythm matches ambient pacing:
- No sharp cuts — smooth continuous motion
- Camera movements as slow as ambient breathing
- Visual elements respond to audio:
  - Rain audio → visible rain in frame
  - Thunder rumble → distant lightning flash visible
  - Wind sounds → trees and fabric move accordingly

Locked wide cinematic shot, 16:9, 12 seconds.
Mood: contemplative, vast, peaceful melancholy.
```

---

## ⚙️ Pro Techniques

### Technique 1: **Audio Stems for Layered Control**

Use multiple audio refs for different layers:

```
@Audio1 = Drums (beat layer)
@Audio2 = Melody (emotion layer)
@Audio3 = Ambient (atmosphere layer)

Cuts sync to @Audio1 beats.
Motion intensity follows @Audio2 melody peaks.
Color/mood evolves with @Audio3 atmosphere.
```

This is professional-grade audio-visual integration.

### Technique 2: **Pre-Beat Anticipation**

Add visual anticipation before audio peaks:

```
@Audio1 has drop at exactly 0:08.

Visual logic:
- 0:06-0:07: subtle build-up cue (slight tension visible)
- 0:07-0:08: anticipation moment (held breath)
- 0:08: PEAK lands — full visual + audio sync
- 0:08-0:09: release/aftermath
```

This creates the "satisfying drop" feeling viewers love.

### Technique 3: **Silence as Punctuation**

Use audio silence intentionally:

```
@Audio1 has brief silence at 0:05-0:06 (between verse and chorus).

During silence:
- Visual freezes mid-action
- Time appears to stop
- Camera holds locked

When audio returns at 0:06:
- Sharp cut to new angle
- Motion explodes back
- Dramatic re-engagement
```

Silence is one of the most powerful editing tools. Audio reference makes it intentional.

### Technique 4: **Reverse Audio Engineering**

Choose audio FIRST, design video around its structure:

```
Process:
1. Find audio track that matches your concept
2. Identify its beats, peaks, mood shifts (mark timestamps)
3. Map visual beats to audio beats
4. Generate with audio as anchor

This is opposite of usual workflow (visual first, add music later).
Result: feels like music was made FOR the video.
```

Top creators do this. Most don't.

---

## 🎵 Audio Reference Quality Tips

### ✅ Good Audio References

- **Clean recording** — no excessive reverb or noise
- **Clear rhythmic structure** — identifiable beats
- **Single dominant element** — not 12 layers competing
- **Duration matches output** — 10s output = 10s audio reference
- **MP3/WAV format** — standard codec compatibility

### ❌ Bad Audio References

- **Live recording with crowd noise** — confuses model
- **Over-compressed audio** — peaks not detectable
- **Wrong duration** — model has to stretch/compress
- **Multiple genres mashed up** — model picks wrong rhythm
- **Heavy reverb/effects** — masks rhythmic structure

---

## 🚨 Common Failures

### Failure 1: "Motion doesn't sync to beats"

**Cause:** Beats not specified explicitly in prompt.

**Fix:** Mark beat timestamps:
```
"@Audio1 has prominent beats at 0:02, 0:05, 0:08, 0:12.
Motion peaks must land EXACTLY at these timestamps."
```

### Failure 2: "Lip-sync is off"

**Cause:** Audio quality issue or wrong language detection.

**Fix:** 
- Use clean dialogue audio (no music underlay)
- Specify language explicitly: "Audio is English/Vietnamese/etc."
- Keep dialogue short (one sentence max for 8s output)

### Failure 3: "Audio mood doesn't transfer"

**Cause:** Conflicting tonal direction in prompt.

**Fix:** Don't fight the audio. If audio is melancholy, don't prompt "energetic upbeat" — match it.

### Failure 4: "Cuts happen at wrong moments"

**Cause:** Combined with [Timestamp Cuts](04-timestamp-cuts.md) but timestamps don't align with audio beats.

**Fix:** First map audio beats, then set timestamps to match those exact moments.

---

## 💎 Killer Combinations

### Combo 1: Audio + Timestamp Cuts

```
@Audio1 beats at 0:02, 0:05, 0:08, 0:12.

[00:00-00:02] Pre-beat setup
[00:02-00:05] Beat 1 hits — first action
[00:05-00:08] Beat 2 hits — second action
[00:08-00:12] Beat 3 hits — climax
[00:12-00:15] Beat 4 hits — resolution

Cuts AND motion AND audio all aligned.
```

### Combo 2: Audio + Motion Transfer

```
@Image1 as performer. 
@Video1 as choreography reference.
@Audio1 as music.

Motion comes from @Video1.
Timing comes from @Audio1.
Identity comes from @Image1.

Three-layer integration.
```

### Combo 3: Audio + First/Last Frame

```
@Image1 as opening pose. @Image2 as closing pose.
@Audio1 as music with drop at 0:04.

Transition: 
- 0:00-0:04: hold opening pose, audio building
- 0:04: DROP — sudden transformation
- 0:04-0:08: morph to closing pose
- 0:08: final pose held
```

---

## 🎯 Real-World Applications

### Application 1: TikTok Dance Covers
Audio of trending song + character image = dance cover synced to track.

### Application 2: Brand Anthem Videos
Custom music + brand visuals all synced to musical peaks.

### Application 3: Cinematic Mood Pieces
Soundtrack first, visuals built to match emotional arc.

### Application 4: Talking Head Content
Dialogue audio + presenter image = lip-synced content without filming.

### Application 5: ASMR Content
Tactile sounds (squelch, crinkle, tap) drive visual timing of ASMR macro shots.

---

## 🔗 Related Techniques

- [@Reference Tagging System](01-reference-tagging.md) — Foundation
- [Motion Transfer](02-motion-transfer.md) — Combine for synced choreography
- [Timestamp Editorial Cuts](04-timestamp-cuts.md) — Map timestamps to audio beats
- [First/Last Frame](03-first-last-frame.md) — Transformation timed to audio drops

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
