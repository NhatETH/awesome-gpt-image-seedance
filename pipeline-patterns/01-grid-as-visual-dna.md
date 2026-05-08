# 📐 9-Panel Grid as Visual DNA

[← Back to README](../README.md)

> **The most cost-effective workflow for narrative AI video.** Generate one 9-panel storyboard image, animate the entire 15-second scene from it. Costs 1/5 of segmented multi-shot pipelines.

---

## 🎯 TL;DR

```
Step 1: GPT Image 2 generates one 3×3 grid image showing 9 narrative beats
Step 2: Seedance 2.0 takes that grid + motion prompt → generates 15s cinematic video
Result: locked character consistency, locked aesthetic, single API call cost
```

The 9-panel grid is not animated frame-by-frame. It's used as **visual DNA** — Seedance treats it as a reference for character appearance, wardrobe, lighting, and color palette, then generates an entirely new video scene with that aesthetic.

---

## 🧠 Why This Works

The biggest pain point in chained AI video workflows is **character consistency** across cuts. Frame 1 has your character. Frame 8 has someone slightly different. Frame 15 looks like a stranger.

The 9-panel grid solves this:
- All 9 panels are on the **same canvas** in a single image generation
- GPT Image 2 naturally keeps character looking identical across panels
- Seedance reads all 9 panels as ONE reference, not 9 separate references
- Output video maintains identity locked from the grid

This is why production-quality AI shorts (15s narratives) consistently use this pattern.

---

## 📐 The Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1: STORYBOARD DESIGN (ChatGPT or Claude)                  │
├─────────────────────────────────────────────────────────────────┤
│  Input: Concept (1-2 sentences)                                 │
│  Output: 9 shot descriptions, each 1-2 sentences                │
│  Time: 2 min                                                    │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2: GRID IMAGE GENERATION (GPT Image 2)                    │
├─────────────────────────────────────────────────────────────────┤
│  Input: Single prompt requesting 3×3 grid with 9 panels         │
│  Output: One 1024×1024 image containing all 9 storyboard beats  │
│  Cost: ~$0.50                                                   │
│  Time: 30 sec                                                   │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3: VIDEO GENERATION (Seedance 2.0 I2V)                    │
├─────────────────────────────────────────────────────────────────┤
│  Input: Grid image + motion prompt describing real scene action │
│  Output: 15s cinematic video, character locked from grid        │
│  Cost: ~$2.50                                                   │
│  Time: 5 min                                                    │
└─────────────────────────────────────────────────────────────────┘
                              ↓
                    Total: ~$3, 8 min
```

Compare to 9 separate generations: ~$22.50, 45 min.

---

## 🎬 Step-by-Step Walkthrough

### Step 1: Storyboard Prompt (Claude or ChatGPT)

```
Design a 9-panel storyboard for a 15-second short film.

Concept: [YOUR CONCEPT — e.g., "A detective enters an abandoned warehouse, 
finds a clue, confronts danger"]

Output: 9 panel descriptions, each describing:
- Shot type (wide, medium, close-up, etc.)
- Camera angle
- Subject action
- Setting detail
- Lighting

Story arc structure (3×3 acts):
- Panels 1-3: Setup
- Panels 4-6: Rising action / discovery
- Panels 7-9: Climax / resolution

Keep character consistent across all 9 panels.
Specify: appearance, wardrobe, distinguishing features.
```

### Step 2: Grid Generation Prompt (GPT Image 2)

```
Create a 3×3 storyboard grid for a 15-second cinematic short film.

Layout: 9 panels arranged in 3×3 grid, equal-sized panels with 
thin black borders separating them. Aspect ratio: 1:1 overall canvas.

Style across all panels:
- Cinematic 16:9 within each panel
- Photorealistic, [SPECIFIC AESTHETIC — e.g., "Christopher Nolan-esque"]
- Cool cinematic color grade — teal shadows, amber highlights
- Anamorphic lens character — slight bokeh, horizontal flares

CHARACTER (consistent across ALL 9 panels):
- [Detailed character description — face, build, hair, distinctive features]
- [Wardrobe — exact items, colors]
- Same person, same appearance, same outfit in every panel

Panel descriptions:

Panel 1 (top-left): [Shot description]
Panel 2 (top-center): [Shot description]
Panel 3 (top-right): [Shot description]

Panel 4 (middle-left): [Shot description]
Panel 5 (middle-center): [Shot description — KEY MOMENT]
Panel 6 (middle-right): [Shot description]

Panel 7 (bottom-left): [Shot description]
Panel 8 (bottom-center): [Shot description]
Panel 9 (bottom-right): [Shot description — RESOLUTION]

Visual continuity: same character, same wardrobe, same world across all panels.
Each panel is a different shot in same narrative.
```

### Step 3: Motion Prompt (for Seedance 2.0 I2V)

```
@Image1 is the 9-panel storyboard reference.

Use @Image1 as visual DNA — character appearance, wardrobe, 
color palette, lighting, world all locked from this reference.

Generate the actual 15-second cinematic scene from this storyboard.
This is NOT animating the panels — generate a real-world scene 
with the character and aesthetic from @Image1.

Style & Mood: [Match aesthetic of @Image1]

Dynamic Description (shot-by-shot):
[00:00-00:02] [Match Panel 1 description with motion]
[00:02-00:04] [Match Panel 2 description with motion]
[00:04-00:05] [Match Panel 3 description with motion]
[00:05-00:07] [Match Panel 4 description with motion]
[00:07-00:09] [KEY MOMENT — match Panel 5 with motion]
[00:09-00:11] [Match Panel 6 description with motion]
[00:11-00:12] [Match Panel 7 description with motion]
[00:12-00:14] [Match Panel 8 description with motion]
[00:14-00:15] [RESOLUTION — match Panel 9 with motion]

Static Description: 
- 15 seconds total, 24fps, 16:9 cinematic
- Character LOCKED — identity from @Image1 throughout
- Anamorphic lens character, cinematic color grade
```

---

## 🚨 Common Failures & Fixes

### Failure 1: "Character changes across panels in grid"

**Cause:** GPT Image 2 didn't maintain identity across all 9 cells.

**Fix:** 
- Stronger character description (more specific features)
- Add to prompt: "CRITICAL: same person, same face, same wardrobe in ALL 9 panels — no variation, no aging, no costume changes."
- Use a reference image: "Character based on uploaded reference image — maintain exact appearance across panels."

### Failure 2: "Video doesn't follow grid storyline"

**Cause:** Motion prompt too generic.

**Fix:** Map timestamps explicitly to panel descriptions. Don't just say "follow the grid" — describe each second's action.

### Failure 3: "Output looks like animated panels (camera panning)"

**Cause:** AI interpreted the grid literally as the scene.

**Fix:** "Generate the REAL SCENE from the storyboard, NOT a camera panning across the storyboard image. Use storyboard as reference only."

### Failure 4: "Aesthetic shifts mid-video"

**Cause:** Insufficient lock on visual style from grid.

**Fix:** Repeat aesthetic anchors throughout motion prompt: "Cinematic anamorphic. Cinematic anamorphic. Cinematic anamorphic." Yes, repeat — it works.

### Failure 5: "Cost higher than expected"

**Cause:** Multiple iterations of grid before approval.

**Fix:** 
- Use ChatGPT to refine storyboard FIRST (free)
- Only generate grid when storyboard is approved
- Get grid right before moving to Seedance (Seedance is the expensive step)

---

## 💎 Pro Patterns

### Pattern 1: 6-Panel for Shorter Content

For 10-second content, use 2×3 (6 panels) instead. Same logic, fewer panels, cleaner pacing.

### Pattern 2: 12-Panel for Detailed Content

For 15-second cinematic with extreme variety, 3×4 (12 panels) gives more shot variety. Slightly higher GPT Image 2 cost.

### Pattern 3: Hybrid — Grid + Hero Shot

Generate 9-panel grid for structure, AND single hero shot at higher quality for the climax. Composite both into Seedance prompt.

### Pattern 4: Style-Locked Series

Generate 5+ grids using same character bible. Build episodic content with locked aesthetic across episodes.

### Pattern 5: Multi-Engine Refinement

After grid generation:
- Send key panels to Nano Banana 2 for face refinement
- Send hero shot panels to FLUX 1.1 Pro for material detail
- Composite refined panels back into grid
- THEN send to Seedance

This is studio-grade quality. ~$5-8 total cost still.

---

## 🎯 Use Cases

### Use Case 1: Brand Short Films (10-15s)
Product narrative. Character interacts with product. Story arc compressed.

### Use Case 2: Music Video Snippets
9 visual beats matching song structure (intro, verse, chorus, etc.).

### Use Case 3: Short Drama / Story
Mini-narratives with beginning, middle, end.

### Use Case 4: Educational Content
9 steps of a process. Each panel = one step. Animate the demonstration.

### Use Case 5: Game / Anime Style
9-panel character introduction with locked design aesthetic.

---

## 🔗 Related Patterns

- [Script to Scene](02-script-to-scene.md) — For longer-form content
- [Multi-Engine Composite](03-multi-engine-composite.md) — Refine grid quality
- [@Reference Tagging](../pro-techniques/01-reference-tagging.md) — Foundation
- [Timestamp Editorial Cuts](../pro-techniques/04-timestamp-cuts.md) — Map timestamps to panels

---

[← Pipeline Patterns](../README.md#-pipeline-patterns) · [Main README](../README.md)
