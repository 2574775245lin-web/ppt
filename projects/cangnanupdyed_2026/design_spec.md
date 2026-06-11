# 苍南夹缬印染技艺 — Design Specification

> **Design Narrative** — Context, audience, style, content scope. Read by Strategist and Executor for strategic direction.
>
> **Execution Contract** — See `spec_lock.md` for machine-readable color / typography / icons / images.

---

## I. Project Information

| Item | Value |
|------|-------|
| **Project Name** | 苍南夹缬印染技艺 |
| **Canvas Format** | PPT 16:9 (1280×720px) |
| **Page Count** | 9 pages |
| **Design Style** | Academic + Cultural Heritage |
| **Target Audience** | Classmates, teachers, heritage enthusiasts |
| **Use Case** | 7-minute class presentation on traditional dyeing art |
| **Created Date** | 2026年6月 |
| **Presenters** | 林睿、周润东、刘彦志、张祖铭、熊博文 |

---

## II. Canvas Specification

| Property | Value |
|----------|-------|
| **Format** | PPT 16:9 |
| **Dimensions** | 1280 × 720 px |
| **viewBox** | `0 0 1280 720` |
| **Margins** | Left/right 60px, top/bottom 50px |
| **Content Area** | 1160 × 620 px (safe working zone) |

---

## III. Visual Theme

### Theme Style

- **Style**: Academic + Cultural Heritage — merges scholarly depth with traditional Chinese aesthetics
- **Theme**: Light background with deep indigo accents (reflecting natural indigo dye)
- **Tone**: Professional, refined, contemplative; honoring craft tradition while presenting scientific principles

### Color Scheme

| Role | HEX | Purpose |
|------|-----|---------|
| **Background** | `#FFFFFF` | Clean white canvas (traditional paper aesthetic) |
| **Primary** | `#1B3A6B` | Deep indigo (core dye color symbolism) |
| **Secondary accent** | `#D4AF37` | Gold/bronze (traditional ornamentation, textile patterns) |
| **Accent** | `#5B8DC4` | Mid-tone indigo (secondary emphasis, contrast lines) |
| **Body text** | `#1A1A1A` | Near-black for readability |
| **Secondary text** | `#555555` | Medium gray for captions |
| **Border/divider** | `#E0E0E0` | Light gray for section dividers |
| **Success (process step)** | `#2E7D32` | Forest green (optional: to highlight key dyeing stages) |

### AI Image Strategy

- **Image Rendering**: `vector-illustration` (modern flat vectors paired with traditional craft documentation style)
- **Image Palette**: `cool-corporate` (professional indigo-centric palette: cool blues + neutral backgrounds + gold accent)

---

## IV. Typography System

### Font Plan

**Typography Direction**: Modern CJK sans paired with elegant Latin serif — blends contemporary clarity with traditional gravitas

| Role | Chinese | English | Fallback |
|------|---------|---------|----------|
| **Title** | KaiTi (楷体) or FangSong | Georgia | serif |
| **Body** | Microsoft YaHei | Arial | sans-serif |
| **Emphasis** | SimSun (宋体) | Georgia | serif |
| **Code** | — | Consolas | monospace |

**Per-role font stacks** (CSS `font-family` strings):

- Title: `KaiTi, Georgia, "Microsoft YaHei", serif`
- Body: `"Microsoft YaHei", Arial, sans-serif`
- Emphasis: `SimSun, Georgia, serif`
- Code: `Consolas, "Courier New", monospace`

### Font Size Hierarchy

**Baseline**: Body = 20px (dense but readable; ~5-6 text lines per dense slide)

| Purpose | Ratio to body | Pixel value @ 20px base | Weight |
|---------|---------------|------------------------|--------|
| Cover title (hero) | 3-3.5x | 60-70px | Bold |
| Chapter/section | 2.5x | 50px | Bold |
| Page title | 1.8-2x | 36-40px | Bold |
| Subtitle | 1.3-1.5x | 26-30px | SemiBold |
| **Body content** | **1x** | **20px** | Regular |
| Annotation/caption | 0.8x | 16px | Regular |
| Page number/footnote | 0.6x | 12px | Regular |

**Formula Policy**: `text-only` — no complex mathematics in this deck; chemical formulas (e.g., C₁₆H₁₀N₂O₂) written as Unicode subscript text.

---

## V. Layout Principles

### Page Structure

- **Header area** (0–80px from top): page title, optional decorative line
- **Content area** (80–670px): main message, text blocks, images, diagrams
- **Footer area** (670–720px): page number, optional presenter note

### Layout Pattern Library

This deck primarily uses:

1. **Single column centered** — Cover, chapter openers, key conclusions
2. **Asymmetric split (3:7)** — Image + thick descriptive text (process diagrams with labels)
3. **Top-bottom split** — Wide reference images with captions (e.g., indigo vat, historical photos)
4. **Three-column parallel** — Comparison tables (natural vs. synthetic indigo)
5. **Full-bleed + floating text** — Breathing pages (transitions between sections)

### Spacing Specification

| Element | Recommended | Current Project |
|---------|------------|-----------------|
| Safe margin from edge | 40-60px | 60px |
| Content block gap | 24-40px | 32px |
| Icon-text gap | 8-16px | 12px |
| Line-height (body) | 1.4-1.6× body | 1.5× (30px line spacing) |

---

## VI. Icon Usage Specification

### Source

- **Built-in icon library**: `templates/icons/tabler-filled/` — smooth, rounded, approachable icons suitable for cultural/educational context

### Recommended Icon List

| Purpose | Icon Path | Pages |
|---------|-----------|-------|
| Process step / arrow | `tabler-filled/arrow-right` | P03, P04, P05 |
| Historical timeline | `tabler-filled/timeline` | P02 |
| Color/dye-related | `tabler-filled/palette` | P04 |
| Weaving/textile | `tabler-filled/fabric` | P01 (optional cover graphic) |
| Comparison/balance | `tabler-filled/scale` | P06 |
| Book/knowledge | `tabler-filled/book-2` | P09 (conclusion) |

---

## VII. Visualization Reference List

**Catalog read**: 71 templates reviewed.

| Page | Template | Path | Summary (verbatim) | Usage |
|------|----------|------|-------------------|-------|
| P06 | comparison_table | `templates/charts/comparison_table.svg` | "Side-by-side comparison of two concepts, processes, or items. Ideal for before/after, pros/cons, or feature parity." | Natural vs. Synthetic Indigo dye comparison table |

**Runners-up considered**:

- `two_column_comparison` — rejected for P06: table format better captures detailed attribute rows (origin, cost, eco-impact) than side-column design
- `process_flow` — rejected for P03–P05: linear timeline better suits sequential dyeing steps; process_flow implies decision branching
- `feature_list` — rejected for P01–P02: historical narrative calls for timeline or chronological layout, not feature bullets

---

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Layout Pattern | Acquire Via | Status | Reference | text_policy | page_role |
|----------|-----------|-------|---------|------|----------------|------------|--------|-----------|------------|-----------|
| cover_indigo.jpg | 1280×720 | 1.78 | Cover background — atmospheric indigo vat, calm center for text | Background | #1 full-bleed + #29 centered title | `web` | Pending | Deep indigo vat with natural lighting, professional editorial photography, high-resolution | none | hero_page |
| jiaoxie_process.png | 1000×400 | 2.5 | Step-by-step dyeing process diagram — rope bundle, indigo bath, oxidation stages | Diagram | #3 top-bottom split (image full-width, caption below) | `ai` | Pending | Four sequential panels showing jiaoxie process: fabric folding + rope bundling → indigo submersion → oxidation in air → pattern revealed after rope removal; clean white background; labels inside each panel | embedded | local |
| indigo_vat_comparison.png | 1100×500 | 2.2 | Side-by-side: natural indigo vs. synthetic indigo source materials | Illustration | #2 symmetric split (5:5) | `ai` | Pending | Left: traditional indigo plant leaves (蓼蓝) and fermentation vats with warm earthy tones; Right: synthetic indigo chemical structure visualization with modern lab aesthetic; no text labels (SVG overlays) | none | local |
| historical_Tang_textile.jpg | 800×600 | 1.33 | Historical fabric sample from Tang Dynasty (reference); shows traditional jiaoxie pattern | Photography | #44 background + overlay | `web` | Pending | Historical indigo-dyed textile with geometric patterns, professional museum photograph, natural lighting | none | local |
| modern_application.jpg | 1280×500 | 2.56 | Modern creative application of jiaoxie technique in contemporary fashion/home goods | Photography | #1 full-bleed background | `web` | Pending | Modern indigo dyed apparel or home textile (pillow, clothing, bag) with jiaoxie patterns, lifestyle photography, natural environment | none | hero_page |
| chemical_structure.png | 600×400 | 1.5 | Indigo molecular structure (C₁₆H₁₀N₂O₂) with reduction/oxidation states visualized | Diagram | #4 centered in content area | `ai` | Pending | Scientific molecular structure diagram showing indigo in oxidized (blue) and reduced (yellow-green) states; clean, minimal; educational style; no text labels | none | local |

---

## IX. Content Outline

### Part 1: 苍南夹缬的起源与历史

#### Slide 01 - Cover Page

- **Layout**: Full-screen indigo-tinted background + centered title
- **Title**: 苍南夹缬印染技艺
- **Subtitle**: 传统工艺与现代科学的对话
- **Info**: 林睿 · 周润东 · 刘彦志 · 张祖铭 · 熊博文 | 2026年
- **Visualization**: None (atmosphere hero page)
- **Core message**: This presentation bridges heritage craftsmanship and scientific principle through the lens of traditional Cangnan tie-dye.

---

#### Slide 02 - 何为夹缬？

- **Layout**: Asymmetric split (left 40% image + process diagram, right 60% text)
- **Title**: 何为夹缬？
- **Core message**: Jiaoxie is an ancient resist-dyeing technique using physical bundling to create patterns.
- **Visualization**: None
- **Content**:
  - 夹缬 (jiāxié) — literally "to gather and dye"
  - **Core principle**: Bundle and clamp fabric → resist dye penetration → reveal pattern
  - **Historical roots**: South-North Dynasty (5–6th century), peak in Tang Dynasty
  - **Poetic reference**: 白居易诗 "斜红夹缬染轻纨" (Tang poet Bo Juyi's verse)

---

#### Slide 03 - 历史发展脉络

- **Layout**: Timeline (top-bottom split: horizontal timeline graphic + descriptive text below)
- **Title**: 历史发展脉络
- **Core message**: Jiaoxie evolved from South-North times through Tang-Song flourishing, then declined, and recently re-emerged as protected heritage.
- **Visualization**: Timeline template (horizontal progression)
- **Content**:
  - **南北朝 (5–6c)**: Origin; silk-trade influence
  - **唐宋 (7–13c)**: Golden age; imperial courts + literati; rapid geographic spread
  - **元明清**: Gradual decline; mechanical printing replaces hand craft
  - **当代**: Intangible Cultural Heritage status; revival through education & tourism

---

### Part 2: 核心染色技术

#### Slide 04 - 天然靛蓝染色原理

- **Layout**: Asymmetric split (left 50% chemistry diagram + molecular structure, right 50% process steps)
- **Title**: 天然靛蓝染色原理
- **Core message**: Natural indigo dyeing relies on reduction-oxidation chemistry to convert insoluble indigo into soluble form, absorb into fiber, then re-oxidize for color permanence.
- **Visualization**: Chemistry process flow (custom)
- **Content**:
  - **主要染料**: 靛蓝 (Indigo, C₁₆H₁₀N₂O₂)
  - **来源**: 植物提取 — 蓼蓝、木蓝等
  - **还原过程**: 靛蓝 (不溶) → + 还原剂 → 隐色体 (可溶, 黄绿色) → 纤维吸收
  - **氧化固色**: 取出 → 空气接触 → 靛蓝重新氧化 → 深蓝色不溶态 → 牢固附着

---

#### Slide 05 - 合成靛蓝染色工艺

- **Layout**: Three-column parallel (comparing three key differences)
- **Title**: 合成靛蓝染色工艺
- **Core message**: Synthetic indigo follows the same chemistry as natural, but with precise industrial control and higher efficiency.
- **Visualization**: Comparison table (side-by-side process)
- **Content**:
  - **来源**: 化学合成（成分同天然：C₁₆H₁₀N₂O₂）
  - **工艺流程**: 
    - 染料溶解 → 预还原 → 浸染(50–70°C, 20–60分钟) → 空气氧化 → 皂洗
  - **特点**: 成本低、重复性强、工业化程度高

---

#### Slide 06 - 天然 vs 合成靛蓝对比

- **Layout**: Symmetric split (table layout, one column per type)
- **Title**: 天然 vs 合成靛蓝对比
- **Core message**: Both achieve the same chemical result, but differ in cost, sustainability, and sensory character.
- **Visualization**: Comparison table (template-based)
- **Content** (rendered as a comparison table):

| 维度 | 天然靛蓝 | 合成靛蓝 |
|-----|---------|---------|
| 来源 | 植物提取 | 化学合成 |
| 成本 | 较高 | 较低 |
| 色泽质感 | 深沉、温润、"活" | 饱和、均匀、"静" |
| 耐洗性 | 优异 | 优异 |
| 生态属性 | 完全环保 | 部分助剂有污染 |
| 手工工艺适配 | 最佳 | 良好 |

---

### Part 3: 印花方法 & 应用

#### Slide 07 - 直接印花 vs 防染印花

- **Layout**: Asymmetric split + process icons
- **Title**: 印花方法对比
- **Core message**: Direct printing adds color on white fabric; resist printing preserves white by blocking dye, creating high-contrast patterns ideal for jiaoxie.
- **Visualization**: None (icon-supported text)
- **Content**:
  - **直接印花**: Color floats onto white → complex multi-color patterns; requires skilled hand placement
  - **防染印花**: Block (clamp/rope) → dye bath → remove block → white pattern emerges; high contrast; repeatable
  - **夹缬属于**: **防染印花** — 使用夹板/绳索/折叠 → 布料束缚区防染 → 靛蓝还原氧化 → 深蓝+白色对称纹样

---

#### Slide 08 - 传统夹缬工艺的特点 & 现代应用

- **Layout**: Top-bottom split (top: historical fabric photos; bottom: modern creative applications)
- **Title**: 传统工艺的特点与现代应用
- **Core message**: Traditional jiaoxie produces geometric, symmetric patterns with natural gradation; today's creatives repurpose the technique for contemporary fashion and home goods.
- **Visualization**: None (hero images with captions)
- **Content**:
  - **传统特点**:
    - 对称的几何纹样（条纹、菱形、圆形、八角星）
    - 深蓝+白色/浅蓝的高对比
    - 细微晕染过渡 → 反映防染的自然特性
    - 穿着舒适、透气性强
  - **现代应用**:
    - 当代服饰设计 + 家居用品（枕套、窗帘、围巾）
    - 文创衍生品 + 艺术装置
    - 非遗工坊体验 + 文化旅游

---

### Part 4: 总结 & 展望

#### Slide 09 - 总结与保护

- **Layout**: Single column centered (key takeaways + future direction)
- **Title**: 苍南夹缬：传承与创新
- **Core message**: Jiaoxie represents a bridge between ancient craftsmanship and modern values; its preservation requires both respect for tradition and creative innovation.
- **Visualization**: None (centered text + decorative dividers)
- **Content**:
  - **历史渊源深** — 南北朝起源，唐宋鼎盛，传承至今
  - **工艺精妙** — 融还原染料原理与防染印花技巧
  - **材料生态** — 天然靛蓝可持续，符合现代环保观念
  - **审美价值** — 简洁明快的纹样，凝聚中国传统美学
  - **需保护发展** — 作为非遗，在传承与创新中找到新生机
  - **Presenter contact** (optional footer)

---

## X. Speaker Notes Requirements

- **File naming**: Notes files match SVG names — `01_cover.md`, `02_what_is.md`, ..., `09_conclusion.md`
- **Content structure**: 
  - Each note file is a concise speaker script (key talking points, not full prose)
  - Timing cues: ~45–50 seconds per dense slide, ~30–40 seconds per breathing slide
  - Transition phrases linking sections
- **Total duration**: ~7 minutes (420 seconds) for 9 slides
- **Notes style**: Professional yet conversational; emphasize key scientific concepts and cultural significance

---

## XI. Technical Constraints Reminder

### SVG Generation Rules

1. **viewBox**: `0 0 1280 720` (16:9 landscape)
2. **Text characters**: Write raw Unicode — em dash `—`, subscripts as Unicode (e.g., C₁₆H₁₀N₂O₂), no HTML entities
3. **Typography**: Use only `font-family` stacks listed in `spec_lock.md`; all colors from HEX list in `spec_lock.md`
4. **Forbidden**: `<style>`, `class`, `<foreignObject>`, `textPath`, `rgba()`, `<g opacity>`, `@font-face`, `<animate*>`, `<script>`
5. **Transparency**: Use `fill-opacity` / `stroke-opacity` on individual elements, NOT group opacity
6. **Icons**: Use placeholder syntax `<use data-icon="tabler-filled/icon-name" .../>`

### PPT Compatibility

- Group opacity (`<g opacity>`) FORBIDDEN — set on each child element individually
- Image transparency: overlay mask layer, not alpha channel
- Fonts: every stack must end with cross-platform pre-installed font (Microsoft YaHei, Arial, Georgia, etc.)
