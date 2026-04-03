---
name: trezor-slidev
description: Create Slidev presentations using Trezor's branding, design system, and assets. Use this skill whenever the user wants to create a new presentation, add slides, or modify presentation styling for Trezor/SatoshiLabs content. Also use when the user mentions slidev, slides, deck, or presentation in the context of Trezor work.
---

# Trezor Slidev Presentations

## Project Setup

### 1. Copy Brand Assets
This skill bundles all Trezor brand assets in `assets/`. When creating a new presentation, copy them into the project:
```bash
# From the skill directory (where this SKILL.md lives)
SKILL_DIR="$(dirname "$0")"  # or the resolved skill path

# Copy brand-assets to project
cp -R "$SKILL_DIR/assets/brand-assets" "<project>/brand-assets"

# Copy curated illustrations to public for shorter paths
mkdir -p "<project>/public/illo"
cp -R "$SKILL_DIR/assets/illo/"* "<project>/public/illo/"
```

The `assets/` directory contains:
- `brand/` — Logos, device renders, Icons (Fill + Outline), Illustrations (General, Human Touch, Coins, Arrows, Products)
- `illo/` — Curated subset of illustrations with short filenames for use in slides

### 2. Dependencies (package.json)
```json
{
  "dependencies": {
    "@slidev/cli": "^52.14.1",
    "@slidev/theme-default": "^0.25.0"
  },
  "devDependencies": {
    "playwright-chromium": "^1.58.2"
  },
  "scripts": {
    "dev": "slidev",
    "build": "slidev build",
    "export": "slidev export"
  }
}
```

### 3. Frontmatter (top of slides.md)
```yaml
---
theme: default
title: "Presentation Title"
info: |
  ## Presentation Title
  Event Name — Trezor
author: Author Name
keywords: trezor,keyword1,keyword2
exportFilename: export-filename
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
---
```

### 4. Global Theme (style.css)
```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&display=swap');

:root {
  --slidev-theme-primary: #60e198;
  --color-bg: #062d16;
  --color-green: #60e198;
  --color-card: #1a1a1a;
  --color-card-border: rgba(255, 255, 255, 0.08);
}

* { font-family: 'Inter', system-ui, -apple-system, sans-serif !important; }
.slidev-layout { background: var(--color-bg); color: #f0f0f0; }
.slidev-page { background: var(--color-bg) !important; }
h1 { color: #fff !important; font-weight: 900 !important; font-size: 2.4rem !important; text-transform: uppercase; letter-spacing: -0.02em; line-height: 1.1 !important; }
h2 { color: var(--color-green); font-weight: 800; letter-spacing: -0.01em; }
h3 { color: #fff; font-weight: 700; }
code { background: rgba(96, 225, 152, 0.12) !important; color: var(--color-green) !important; font-weight: 600; border-radius: 4px; padding: 0.1em 0.4em; }
a { color: var(--color-green) !important; }
strong { color: #fff; font-weight: 800; }
li { font-size: 1.05rem; line-height: 1.6; }
li::marker { color: var(--color-green); }
.shiki { background: #0a0a0a !important; border-radius: 12px; }
.card { background: var(--color-card); border-radius: 12px; }
```

### 5. Persistent Logo (global-top.vue)
Shows the Trezor logo on all slides except first and last:
```vue
<template>
  <div v-if="show" class="global-logo">
    <img src="/brand-assets/trezor-main-logo-white-rgb.svg" />
  </div>
</template>
<script setup>
import { computed } from 'vue'
import { useNav } from '@slidev/client'
const { currentSlideNo, total } = useNav()
const show = computed(() => currentSlideNo.value > 1 && currentSlideNo.value < total.value)
</script>
<style>
.global-logo { position: absolute; top: 2rem; right: 2.5rem; z-index: 100; }
.global-logo img { width: 90px; opacity: 0.5; }
</style>
```

## Design System

### Colors
| Token | Value | Usage |
|-------|-------|-------|
| Accent green | `#60e198` | Highlights, links, badges, icons, CTAs |
| Background | `#062d16` | Slide background (dark forest green) |
| Card bg | `#1a1a1a` | Cards, panels, code containers |
| Code bg | `#0a0a0a` | Code blocks, terminal windows |
| Text primary | `#fff` | Headlines, strong text |
| Text body | `#f0f0f0` | Body text |
| Text muted | `rgba(255,255,255,0.5)` | Descriptions, secondary text |
| Text faint | `rgba(255,255,255,0.3-0.4)` | Labels, metadata |
| Green overlay | `rgba(96, 225, 152, 0.1)` | Highlighted cards, callouts |
| Green overlay strong | `rgba(96, 225, 152, 0.15)` | Active/selected elements |

### Typography
- **Font:** Inter (weights 400, 600, 700, 800, 900)
- **Headlines (h1):** Uppercase, weight 900, tight letter-spacing (-0.02em)
- **Slide titles:** Use `<br/>` for line breaks in `# Heading` markdown
- **Labels/metadata:** Uppercase, weight 700-900, letter-spacing 0.04-0.1em, small font (0.6-0.85rem)
- **Body text:** 0.85-1.05rem, weight 400-600
- **Code/monospace:** `'SF Mono', 'Fira Code', monospace`

### Spacing & Layout
- **Border radius:** 12px for cards/panels, 4px for inline code, 18px for chat bubbles
- **Gaps:** Small 0.3-0.6rem, Medium 0.8-1.2rem, Large 2-2.5rem
- **Slide padding:** 2-3rem from edges
- **Flex layouts** preferred — use `display: flex` with `gap` for spacing

### Icon Coloring
SVG icons from the brand assets are black by default. Use this CSS filter to make them green:
```css
filter: invert(82%) sepia(28%) saturate(618%) hue-rotate(93deg) brightness(97%) contrast(91%);
```
For simple white icons: `filter: invert(1);`

Typical icon sizes: 26-36px depending on context.

## Slide Conventions

### Structure
- Slides separated by `---` in slides.md
- Each slide has its own `<style>` block for layout-specific CSS
- Speaker notes go in `<!-- ... -->` HTML comments after the slide's style block

### Animations
- `v-click` on individual elements for progressive reveal
- `<v-clicks>` wrapper for sequential reveals of children
- `v-click="N"` with matching N values to synchronize multiple elements on same click

### Common CSS Patterns

**Callout box:**
```css
.callout {
  background: rgba(96, 225, 152, 0.1);
  border-radius: 12px;
  padding: 1rem 1.5rem;
  font-size: 0.95rem;
}
```

**Card with icon:**
```css
.card-item {
  display: flex;
  align-items: flex-start;
  gap: 0.8rem;
  background: #1a1a1a;
  border-radius: 12px;
  padding: 0.8rem 1rem;
}
```

**Green badge/pill:**
```css
.badge {
  background: #60e198;
  color: #062d16;
  font-weight: 900;
  font-size: 0.8rem;
  padding: 0.4rem 0.8rem;
  border-radius: 8px;
}
```

## Assets

This skill bundles all brand assets in the `assets/` directory. After copying them into a project (see Setup step 1), they're referenced in slides as:
- `/brand-assets/trezor-main-logo-white-rgb.svg` — Logos and renders
- `/brand-assets/Icons/Fill/Shield.svg` — Icons
- `/illo/Trezor_Illustration_General_01.svg` — Illustrations (from public/illo/)

For the complete asset catalog with file paths and naming conventions, read `references/assets.md`.
For copy-pasteable HTML+CSS slide layout templates, read `references/layouts.md`.
