# Image Generation Prompts — 苍南夹缬印染技艺 PPT

## AI-Generated Images

### Image 1: jiaoxie_process.png
**ID**: jiaoxie_process_001  
**Type**: Educational process diagram  
**Purpose**: Show the 4-step jiaoxie dyeing workflow on P03  
**Dimensions**: ~1000×400px (aspect 2.5:1)  

**Prompt**:
> Four sequential panels showing traditional jiaoxie (tie-dye) process: 
> - Panel 1: Hands folding and bundling white cotton fabric with red rope and wooden clamps, laid on wooden surface
> - Panel 2: Hands submerging the bundled fabric into a deep indigo vat with yellow-green reduced indigo liquid, showing water ripples
> - Panel 3: Fabric being lifted out of vat, color transitioning from greenish-yellow to deep blue as it oxidizes in air, droplets falling
> - Panel 4: Rope removed, revealing deep indigo fabric with white/light geometric patterns (stripes, diamonds)
> 
> All panels on clean white background. Vector illustration style with flat colors, clean lines, no shadows or gradients. Educational, step-by-step clarity.

**Rendering**: vector-illustration | **Palette**: cool-corporate

---

### Image 2: indigo_vat_comparison.png
**ID**: indigo_vat_comparison_002  
**Type**: Comparison illustration  
**Purpose**: Visual contrast between natural and synthetic indigo sources on P05  
**Dimensions**: ~1100×500px (aspect 2.2:1)

**Prompt**:
> Side-by-side comparison illustration:
> 
> **LEFT SIDE** - Traditional indigo source:
> - Indigo plant leaves (蓼蓝) with green foliage
> - Wooden fermentation vat with earthy brown tones
> - Hands harvesting
> - Warm sunlit outdoor setting
> - Artisanal handmade aesthetic
> 
> **RIGHT SIDE** - Synthetic indigo source:
> - Clean modern laboratory with glass beakers and bottles of indigo powder/liquid
> - Scientific equipment
> - White lab table
> - Cool neutral tones
> - Contemporary industrial aesthetic
> 
> Center vertical divider line. No text labels. Vector illustration style, flat colors, minimal detail but clear distinction between traditional craft and modern chemistry.

**Rendering**: vector-illustration | **Palette**: cool-corporate

---

### Image 3: chemical_structure.png
**ID**: chemical_structure_003  
**Type**: Scientific diagram  
**Purpose**: Illustrate oxidized vs. reduced indigo molecular states on P04  
**Dimensions**: ~600×400px (aspect 1.5:1)

**Prompt**:
> Scientific molecular structure diagram of Indigo (C₁₆H₁₀N₂O₂):
> Show TWO states side-by-side:
> 
> **LEFT** - Oxidized indigo:
> - Deep blue color
> - Clear molecular structure with rings and bonds
> - Labeled 'Indigo (Oxidized)' beneath
> - Insoluble form
> 
> **RIGHT** - Reduced indigo (Leuco-indigo):
> - Greenish-yellow color
> - Same molecular structure but with slight visual difference in bonding representation
> - Labeled 'Indigo (Reduced)' beneath
> - Soluble form
> 
> Arrow between showing reduction/oxidation process. Clean, minimal style, educational, professional chemistry diagram aesthetic. White background. No 3D effects, flat design.

**Rendering**: vector-illustration | **Palette**: cool-corporate

---

## Web-Sourced Images

### Image 4: cover_indigo.jpg
**Purpose**: Cover page hero image — atmospheric indigo vat backdrop  
**Dimensions**: 1280×720px (canvas aspect)  
**Search terms**: 
- "deep indigo vat traditional dyeing professional photography"
- "indigo fermentation vat high-resolution"
- "traditional indigo dyeing workshop natural light"

**Reference intent**: Deep indigo vat with natural lighting, calm center for text overlay, professional editorial photography, high-resolution

---

### Image 5: historical_Tang_textile.jpg
**Purpose**: Historical reference on P08 — Tang Dynasty jiaoxie pattern sample  
**Dimensions**: ~800×600px  
**Search terms**:
- "Tang Dynasty indigo textile jiaoxie pattern"
- "Historical indigo fabric museum photograph"
- "Traditional Chinese tie-dye geometric pattern"

**Reference intent**: Historical indigo-dyed textile with geometric patterns (stripes, diamonds, repeated motifs), museum-quality photograph, professional archive image, natural lighting

---

### Image 6: modern_application.jpg
**Purpose**: Contemporary application on P08 — modern indigo apparel/home goods  
**Dimensions**: ~1280×500px (ultra-wide)  
**Search terms**:
- "Modern indigo dyed clothing contemporary design"
- "Indigo textile home goods lifestyle photography"
- "Contemporary jiaoxie pattern fashion"

**Reference intent**: Modern indigo-dyed apparel (clothing, bag, pillow) or home textile with jiaoxie patterns, lifestyle photography, natural environment, professional editorial photography

---

## Generation Status

| # | Filename | Type | Status | Notes |
|---|----------|------|--------|-------|
| 1 | cover_indigo.jpg | web | Pending | Search for professional indigo vat photo |
| 2 | jiaoxie_process.png | ai | Ready | Vector illustration, 4-step process flow |
| 3 | indigo_vat_comparison.png | ai | Ready | Traditional vs. synthetic comparison |
| 4 | historical_Tang_textile.jpg | web | Pending | Archive/museum photograph |
| 5 | modern_application.jpg | web | Pending | Lifestyle photography |
| 6 | chemical_structure.png | ai | Ready | Molecular structure diagram |

---

## Next Steps

1. **AI Generation**: Run `image_gen.py --manifest projects/cangnanupdyed_2026/images/image_prompts.json` to generate images 2, 3, 6
2. **Web Search**: Manually search and download images 1, 4, 5 using the provided search terms and reference intents
3. **Image Analysis**: Run `analyze_images.py projects/cangnanupdyed_2026/images` to scan all images for dimensions, ratio, and quality
4. **Executor Phase**: Proceed to SVG generation with all images ready in `images/` directory
