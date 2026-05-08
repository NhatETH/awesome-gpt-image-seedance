# 📋 JSON-Structured Prompts — Agency-Grade Outputs

[← Back to README](../README.md)

> **The technique top creators use for $15,000-quality outputs.** Structure complex prompts as JSON with named sections — brand identity systems, character posters, multi-component designs. The model parses JSON better than prose.

---

## 🎯 TL;DR

```json
{
  "prompt": {
    "title": "Brand Identity System Poster",
    "format": { "orientation": "vertical", "aspect_ratio": "4:5" },
    "sections": {
      "01_brand_header": { ... },
      "02_color_system": { ... },
      "03_typography_system": { ... },
      "04_visual_language": { ... }
    },
    "quality_standard": "Must look like it costs $15,000 to produce"
  }
}
```

This is what unlocks **Behance-front-page** quality from GPT Image 2.

---

## 🧠 Why JSON Beats Prose

GPT Image 2 was trained on massive amounts of structured data including JSON specifications, design briefs, and technical documents. When you provide:

- **Prose prompt** → AI parses, infers structure, makes decisions about hierarchy
- **JSON prompt** → AI receives explicit structure, treats each section as a separate task

For complex multi-component outputs (brand systems, character posters, infographics, design systems), JSON dramatically outperforms prose because:

1. **Hierarchy is explicit** — model knows section 1 vs section 5
2. **No ambiguity** — `"primary_color": "#FF6B6B"` is clearer than "the main color should be coral"
3. **Composability** — sections can reference each other (`"derived_from": "section_01"`)
4. **Constraint enforcement** — `"prime_directive"` becomes hard rule, not suggestion

---

## 📐 The Master Template

```json
{
  "prompt": {
    "title": "[Output type]",
    "trigger": "[What's being asked / context]",
    
    "prime_directive": {
      "rule": "[The non-negotiable rule]",
      "enforcement": "[What happens if violated]"
    },
    
    "format": {
      "orientation": "vertical | horizontal | square",
      "aspect_ratio": "4:5 | 9:16 | 1:1 | 16:9",
      "layout": "[layout description]",
      "composition": "[composition rules]"
    },
    
    "sections": {
      "01_[name]": {
        "label": "[Display label]",
        "content": "[What goes here]",
        "style": "[How it should look]"
      },
      "02_[name]": { ... },
      "03_[name]": { ... }
    },
    
    "quality_standard": "[Quality bar — be specific!]",
    
    "scale_target": "[What this should look like — agency name, magazine, brand]"
  }
}
```

---

## 🎬 The 4 Pattern Library

### Pattern 1: Brand Identity System Poster

```json
{
  "prompt": {
    "title": "Agency-Grade Brand Identity System Poster",
    "trigger": "Upload a logo. Construct a complete brand identity system poster — the kind that closes client deals.",
    
    "prime_directive": {
      "rule": "Every element — color, tone, shape, texture, personality — must be extracted from the uploaded logo.",
      "enforcement": "Nothing generic. Nothing templated. Build entire visual universe from logo DNA."
    },
    
    "format": {
      "orientation": "vertical",
      "aspect_ratio": "4:5",
      "layout": "multi-column grid",
      "composition": "layered, dense, intentional — zero wasted space"
    },
    
    "sections": {
      "01_brand_header": {
        "content": "Logo locked-up, brand name in custom typography, tagline",
        "style": "Hero placement, large scale"
      },
      "02_color_system": {
        "content": "Primary palette (3-5 colors) with HEX values",
        "style": "Swatches with names, percentages of usage"
      },
      "03_typography_system": {
        "content": "Display font + body font specimens",
        "style": "Show full alphabet, weight variations, hierarchy"
      },
      "04_visual_language": {
        "content": "Photography style, illustration style, art direction",
        "style": "Mood board grid showing aesthetic"
      },
      "05_brand_applications": {
        "content": "Business card, packaging, social post, billboard mockups",
        "style": "Realistic mockups in real-world contexts"
      },
      "06_design_system": {
        "content": "Grid system, spacing rules, button styles",
        "style": "Technical specification view"
      },
      "07_iconography": {
        "content": "12-icon set in brand style",
        "style": "Consistent stroke weight, geometric system"
      }
    },
    
    "scale_target": "Pentagram, Collins, Wolff Olins quality",
    "quality_standard": "Must look like it costs $15,000 to produce. Behance front page worthy."
  }
}
```

### Pattern 2: Character Poster (Multi-Subject)

```json
{
  "prompt": {
    "title": "Anime Character Poster — 3-Character Crossover",
    "trigger": "Three legendary characters in one epic frame, modern streetwear twist",
    
    "prime_directive": "Every detail extracted from canon design, mixed with modern energy",
    
    "format": {
      "aspect_ratio": "4:5 vertical",
      "composition": "dynamic, layered depth, energy-driven"
    },
    
    "sections": {
      "subject_left": {
        "character": "[Character 1 name + canon design]",
        "pose": "[Specific pose]",
        "outfit": "[Modern twist on canon outfit]"
      },
      "subject_center": {
        "character": "[Character 2 name + canon design]",
        "pose": "[Hero pose]",
        "outfit": "[Modern twist]"
      },
      "subject_right": {
        "character": "[Character 3 name + canon design]",
        "pose": "[Action pose]",
        "outfit": "[Modern twist]"
      },
      "style": {
        "rendering": "High-detail anime style, vibrant colors, sharp linework",
        "lighting": "Cinematic, dramatic angle, energy aura"
      },
      "effects": {
        "particles": "Energy aura, flying debris, dust",
        "atmosphere": "Heat distortion, light streaks"
      }
    },
    
    "quality_standard": "Movie poster quality, Marvel/Crunchyroll-tier"
  }
}
```

### Pattern 3: Editorial Magazine Spread

```json
{
  "prompt": {
    "title": "Editorial Magazine Spread Page",
    "format": {
      "aspect_ratio": "4:5",
      "layout": "two-column editorial grid"
    },
    
    "sections": {
      "header": {
        "magazine_name": "[Magazine name]",
        "issue_info": "Issue [N] · [Month Year]",
        "section_label": "[Feature / Profile / Essay]"
      },
      "headline": {
        "content": "[Main headline — sharp, evocative]",
        "subheadline": "[Supporting line]",
        "typography": "Display serif, condensed weight"
      },
      "hero_image": {
        "subject": "[What's in the photo]",
        "style": "Editorial portrait — Annie Leibovitz aesthetic",
        "aspect": "Full-bleed left side"
      },
      "body_copy": {
        "structure": "Pull quote + 2-3 paragraphs of body text + caption",
        "typography": "Sans-serif body, serif pull quotes"
      },
      "page_furniture": {
        "page_number": "Bottom corner",
        "running_header": "Magazine name top corner"
      }
    },
    
    "quality_standard": "Vogue, Wallpaper*, The New Yorker quality"
  }
}
```

### Pattern 4: Product Spec Sheet / Tech Card

```json
{
  "prompt": {
    "title": "Premium Product Spec Sheet",
    "format": {
      "aspect_ratio": "1:1",
      "layout": "split — image left, specs right"
    },
    
    "sections": {
      "product_hero": {
        "subject": "[Product]",
        "angle": "3/4 view, slight isometric",
        "lighting": "Studio softbox, gradient backdrop",
        "rendering": "Photorealistic with material accuracy"
      },
      "title_block": {
        "product_name": "[NAME]",
        "tagline": "[Marketing tagline]",
        "category": "[Category badge]"
      },
      "spec_grid": {
        "structure": "4-row × 2-column specs",
        "fields": [
          "Dimensions",
          "Weight", 
          "Material",
          "Power",
          "Connectivity",
          "Warranty",
          "Origin",
          "Price"
        ]
      },
      "feature_callouts": {
        "structure": "3-5 numbered call-outs with leader lines to product",
        "style": "Technical drawing aesthetic"
      },
      "footer": {
        "brand_logo": "Bottom corner",
        "qr_code": "For more info"
      }
    },
    
    "quality_standard": "Apple keynote slide quality"
  }
}
```

---

## ⚙️ Pro Techniques

### Technique 1: Weight Syntax for Critical Elements

When a specific element MUST be emphasized, use weight syntax:

```
(photorealistic:1.4)
(brand_identity:1.3)
(no_cartoon:1.5)
(crystal_sharp_typography:1.4)
```

The number after the colon is the weight (default = 1.0). Higher weight = stronger emphasis. Useful for:

- **Style locking**: `(photorealistic:1.4)` to prevent illustrated drift
- **Anti-tags**: `(no_illustration:1.5) (no_cartoon:1.5) (no_3D_render:1.3)`
- **Critical features**: `(legible_typography:1.4)` for text-heavy outputs

Combine with JSON:

```json
{
  "prompt": {
    "title": "Realistic Travel Vlog Frame",
    "weight_modifiers": "(photorealistic:1.4) (shot_on_iPhone:1.3) (no_illustration:1.5)",
    "sections": { ... }
  }
}
```

### Technique 2: Anti-Tag Section

For style-sensitive outputs (especially photorealistic from photos), explicit "do NOT do" list:

```json
{
  "anti_directives": {
    "absolutely_avoid": [
      "Cartoon style",
      "Illustration / painted look",
      "3D render aesthetic",
      "Over-smooth skin",
      "Plastic-looking materials",
      "AI-style perfection"
    ]
  }
}
```

This is the single biggest fix for "AI looking" outputs.

### Technique 3: Cross-Section References

Sections can reference each other for consistency:

```json
{
  "sections": {
    "01_brand_colors": {
      "primary": "#FF6B6B",
      "secondary": "#4ECDC4"
    },
    "02_business_card": {
      "background_color": "{ref: 01_brand_colors.primary}",
      "accent_color": "{ref: 01_brand_colors.secondary}"
    },
    "03_packaging": {
      "color_palette": "{inherit: 01_brand_colors}"
    }
  }
}
```

This locks consistency across all components.

### Technique 4: Quality Standard Anchor

Every JSON prompt should end with a specific quality anchor:

```
✅ "Must look like Pentagram designed it"
✅ "Apple keynote slide quality"  
✅ "Vogue editorial spread tier"
✅ "Marvel theatrical poster quality"

❌ "High quality"
❌ "Professional"
❌ "Best quality"
```

Generic quality terms = generic output. Specific quality anchors = specific output.

---

## 🚨 Common Failures & Fixes

### Failure 1: "JSON syntax error breaks generation"

**Cause:** Invalid JSON (missing comma, unclosed brace).

**Fix:** Validate JSON in any JSON validator before pasting. Common issues:
- Missing commas between properties
- Unclosed `{` or `[`
- Mixed quotes (use only `"`)
- Trailing commas (not allowed in strict JSON)

### Failure 2: "Output ignores some sections"

**Cause:** Too many sections, model dropped some.

**Fix:** 
- Limit to 7 sections max for single-image output
- Number sections (`01_`, `02_`) so order is enforced
- Put MOST IMPORTANT sections first

### Failure 3: "Output looks generic despite JSON"

**Cause:** Generic content inside JSON sections.

**Fix:** Specificity comes from CONTENT not structure. JSON organizes — but each field still needs specific values:
```json
❌ "color": "blue"
✅ "color": "#1E3A8A — deep navy with subtle warm undertone"
```

### Failure 4: "Cross-references not working"

**Cause:** Reference syntax not standardized in AI prompting yet.

**Fix:** Use plain language descriptions of relationships:
```
"Section 02 uses the primary color defined in Section 01"
"Section 03 inherits typography from Section 02"
```

Or explicitly repeat values across sections.

### Failure 5: "Quality standard ignored"

**Cause:** Quality standard too vague.

**Fix:** Reference specific real-world examples:
- ✅ "Quality matches Pentagram identity work"
- ✅ "Look like a real Adweek campaign"
- ❌ "Premium quality"

---

## 💎 When to Use JSON-Structured Prompts

### ✅ Use For
- Brand identity systems (multiple components)
- Magazine spreads / editorial layouts
- Character posters with multiple subjects
- Product spec sheets / tech cards
- Infographics with sections
- App / website mockups with multiple screens
- Any output with **3+ distinct components**

### ❌ Skip For
- Simple portraits / single-subject images
- Quick social posts
- Single-element compositions
- Anything where prose is sufficient

JSON adds overhead. Use it when complexity demands structure.

---

## 🎯 Real-World Use Cases

### Use Case 1: Agency Pitch Decks
Generate brand identity systems for client pitches in minutes vs. days.

### Use Case 2: Solo Designer Output
Match agency-tier output as solo designer using JSON structure.

### Use Case 3: Educational Content
Multi-component infographics with locked structure across series.

### Use Case 4: Product Marketing
Spec sheets, comparison charts, feature reveals with consistent format.

### Use Case 5: Publishing
Magazine page layouts that match real editorial standards.

---

## 🔗 Related Techniques

- [@Reference Tagging System](01-reference-tagging.md) — Combine with JSON for complex multi-asset prompts
- [Physics Language](06-physics-language.md) — Use weight syntax in physics descriptions
- [Multi-Engine Composite](../pipeline-patterns/03-multi-engine-composite.md) — JSON-prompt each engine in chain

---

[← Pro Techniques](../README.md#-pro-techniques--the-competitive-edge) · [Main README](../README.md)
