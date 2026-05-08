# 📜 Script to Scene Pipeline

[← Back to README](../README.md)

> **Beyond the 15-second limit.** Take a full script (1-3 minutes), break into segments, generate each as Seedance scene, stitch in editor. The pipeline that's making AI short films possible.

---

## 🎯 TL;DR

```
1. Write/refine script (Claude/ChatGPT)
2. Break into 8-12 scenes (each ≤15s)
3. Generate character bible (locked appearance)
4. Generate each scene with character consistency
5. Stitch in CapCut/DaVinci
```

Result: 1-3 minute short films from prompts. Total cost: $30-80.

---

## 📐 The Pipeline

```mermaid
graph LR
    A[Script Concept] --> B[Claude/ChatGPT<br/>Script Refinement]
    B --> C[Scene Breakdown<br/>8-12 scenes ≤15s each]
    C --> D[Character Bible<br/>Locked appearance]
    D --> E[Per-Scene Generation<br/>GPT Image 2 + Seedance]
    E --> F[Stitching<br/>CapCut / DaVinci]
    F --> G[Final 1-3 min Short Film]

    style A fill:#0D1117,stroke:#FFB000,color:#fff
    style D fill:#A371F7,stroke:#A371F7,color:#fff
    style E fill:#FF4D4F,stroke:#FF4D4F,color:#fff
    style G fill:#FFB000,stroke:#FFB000,color:#000
```

---

## 🎬 Step-by-Step

### Step 1: Script Refinement

Use Claude or ChatGPT to take rough idea → polished script:

```
Prompt to Claude:
"I'm making a 90-second short film. Help me refine this concept:
[YOUR CONCEPT]

Constraints:
- 90 seconds total runtime
- Single protagonist
- 3-act structure
- Visual storytelling priority (less dialogue)
- Each scene must be filmable in single 15s shot

Output:
1. Logline (1 sentence)
2. Character bible (appearance, personality, signature traits)
3. Setting bible (locations, aesthetics)
4. Beat sheet (8-12 scenes with descriptions)"
```

### Step 2: Scene Breakdown

For each beat from Claude's output, define:
- **Duration** (must be ≤15s for Seedance)
- **Shot type** (wide/medium/close)
- **Action** (what happens)
- **Audio** (music, dialogue, sfx)
- **Transition out** (cut/fade/match)

Aim for **8-12 scenes** for 90 seconds. Each scene 7-12 seconds typical.

### Step 3: Character Bible Lock

This is critical. Generate ONE definitive character reference image:

```
GPT Image 2 prompt:
"Character reference sheet for short film protagonist.

Specifications:
- [DETAILED APPEARANCE — face, build, hair, eyes, distinguishing features]
- [WARDROBE — exact items, colors, accessories]
- 3-view orthographic — front, profile, 3/4 view
- Neutral expression, neutral pose
- Plain white background
- Studio lighting, even illumination

This will be the identity reference used across all scenes.
LOCK these features — every detail must be consistent."
```

Save this. EVERY scene generation will reference this image.

### Step 4: Per-Scene Generation

For each scene, the workflow:

**4a. Generate scene-specific image** (GPT Image 2):
```
"Single image, cinematic 16:9.

Reference character bible: [character description, exact match]

Scene: [SCENE DESCRIPTION]
Setting: [SPECIFIC LOCATION]
Lighting: [DETAILS]
Mood: [TONE]

Same character, same wardrobe as bible reference."
```

**4b. Generate motion video** (Seedance 2.0):
```
@Image1 = scene's still image (from 4a)
@Image2 = character bible reference (for identity reinforcement)

Generate motion for this scene:
[ACTION DESCRIPTION]
[CAMERA MOVEMENT]
[DURATION]

Character identity LOCKED to @Image2 — face, body, wardrobe identical.
Scene aesthetic from @Image1 — environment, lighting, mood.

24fps, 16:9 cinematic.
```

**4c. Repeat for each scene** (8-12 times for 90s film).

### Step 5: Stitching

Open CapCut / DaVinci Resolve / Premiere Pro:
1. Import all scene videos in order
2. Add transitions (cut for action, fade for time-passes, match cut for clever)
3. Add unified score (single music track ties scenes emotionally)
4. Add titles (opening, lower-thirds, credits)
5. Color grade for unified look (slight tweaks scene-to-scene)
6. Sound design pass (unify audio levels, add ambient bridges)
7. Export 4K MP4

---

## 💰 Cost Breakdown (90s Short Film)

| Item | Cost | Notes |
|------|------|-------|
| Script refinement (Claude) | $0.50 | Multiple iterations |
| Character bible image | $0.50 | One generation |
| Scene images (10× $0.50) | $5.00 | One per scene |
| Scene videos (10× $2.50) | $25.00 | Seedance 2.0 |
| Editing time (your hours) | ~3-5 hrs | CapCut/DaVinci |
| **Total cash** | **$31** | Plus your time |

For comparison: traditional 90-second short film production costs $5,000-$50,000.

---

## 🚨 Common Failures & Fixes

### Failure 1: "Character looks different in some scenes"

**Cause:** Scene-specific image strayed from character bible.

**Fix:** 
- Always upload character bible as `@Image2` reference in Seedance
- Re-generate scene images that don't match
- Add explicit lock: "Identity 100% from character bible reference"

### Failure 2: "Aesthetic varies wildly between scenes"

**Cause:** Each scene generated with slightly different style direction.

**Fix:** Create style bible too (alongside character bible):
- "Cinematic style guide: [specific lens, color grade, lighting approach]"
- Reference style bible in every scene generation

### Failure 3: "Pacing feels disjointed"

**Cause:** Scene durations don't flow.

**Fix:** Plan rhythm in beat sheet:
- Establishing scenes: 8-10s
- Action peaks: 5-7s (faster)
- Emotional moments: 10-12s (slower)
- Variation creates rhythm

### Failure 4: "Audio inconsistent across scenes"

**Cause:** Seedance generated different ambient/music per scene.

**Fix:** 
- Generate scenes with `@Audio1` reference (single ambient track)
- OR generate silent + add unified score in editor
- Sound design pass in editing essential

### Failure 5: "Scenes don't connect logically"

**Cause:** Beat sheet had gaps.

**Fix:** Add transition planning:
- Eyeline match (Character looks left → cut to what they see)
- Sound bridge (audio continues across cut)
- Match cut (similar shape/composition across cut)
- J-cut / L-cut (audio overlaps cut)

---

## 💎 Pro Patterns

### Pattern 1: Stretch Single Generation Limit

Some scenes need >15s. Solution:
- Generate first 15s ending on natural pause
- Use last frame as `@Image1` for next 15s generation
- Stitch in editor with smooth transition

### Pattern 2: Multi-Character Consistency

For scenes with 2+ characters:
- Generate character bible for EACH
- Reference both in scene generation
- Use semantic tags: `@protagonist` and `@antagonist`
- "Both characters maintain identity from references"

### Pattern 3: Location Bible

Beyond character bible, lock locations:
- Generate location reference image (no character)
- Reference for any scene at that location
- Ensures architectural/spatial consistency

### Pattern 4: Lighting Continuity Tags

Define lighting setups for each location:
- "Cafe interior morning: warm window light from camera-right"
- "Cafe interior evening: cool blue from window, warm tungsten from interior"
- Reference in scene generation for time-of-day continuity

---

## 🎯 Use Cases

### Use Case 1: Indie Short Films
Festival-quality 5-10 minute shorts at $200 cost vs $20K traditional.

### Use Case 2: Brand Long-Form Content
3-minute brand stories, episodic content for social.

### Use Case 3: Music Video Albums
Visual album — multiple songs, consistent character/aesthetic.

### Use Case 4: Educational Series
Multi-episode educational content with locked presenter identity.

### Use Case 5: Animation Pre-Production
Storyboard animations for animators to refine.

---

## 🔗 Related Patterns

- [9-Panel Grid as Visual DNA](01-grid-as-visual-dna.md) — For shorter narrative
- [Multi-Engine Composite](03-multi-engine-composite.md) — Refining quality
- [@Reference Tagging](../pro-techniques/01-reference-tagging.md) — Identity locking foundation
- [Timestamp Editorial Cuts](../pro-techniques/04-timestamp-cuts.md) — Within-scene cuts

---

[← Pipeline Patterns](../README.md#-pipeline-patterns) · [Main README](../README.md)
