# 21st.dev Component Skill: File Uploads

> **Priority:** HIGH
> **Category:** 21st.dev Design System Archive
> **Total Variants on 21st.dev:** 7+
> **Training Data:** 0 production-grade component prompts analyzed
> **Purpose:** Generate award-winning, production-ready File Uploads components with unique designs every time.

---

## 1. Core Techniques (Observed in Real Components)

- Standard React component patterns
- Tailwind CSS styling
- TypeScript interfaces

## 2. Dependencies & Libraries

- `class-variance-authority` — Variant management
- `clsx` + `tailwind-merge` — via `cn()` utility
- `@radix-ui/*` — Accessible primitives

## 3. Real Component Archetypes

These are actual component implementations found in the 21st.dev registry:


## 6. Integration Workflow

1. Create the component file in `/components/ui/file-upload.tsx`
2. Install required dependencies: `class-variance-authority`
3. Ensure `cn()` utility exists at `@/lib/utils`
4. Use `cva()` for variant management when the component has multiple visual states
5. Wrap with `React.forwardRef` for composability with form libraries
6. Add `displayName` for DevTools debugging
7. Export both the component and any variant helper (e.g., `file-uploadVariants`)

## 7. Anti-Patterns

- **[ANTI-PATTERN]** Using inline styles instead of Tailwind utility classes
- **[ANTI-PATTERN]** Hardcoding colors — always use CSS custom properties or Tailwind theme tokens
- **[ANTI-PATTERN]** Missing keyboard navigation — all interactive File Uploads must be keyboard-accessible
- **[ANTI-PATTERN]** No `focus-visible` ring — always provide visible focus indicators
- **[ANTI-PATTERN]** Omitting `aria-*` attributes on interactive elements
- **[ANTI-PATTERN]** Using `px` units for responsive dimensions — prefer `rem`, `%`, or Tailwind spacing

## 8. Design Philosophy

When generating File Uploads components:

1. **Never repeat a design** — with 7+ archetypes available, each generation should be unique
2. **Layer composition** — combine background effects, surface treatments, and interaction layers
3. **Micro-interactions** — hover states, focus rings, active scales, entrance animations
4. **Dark mode first** — design for dark backgrounds, add light mode as enhancement
5. **Production-ready** — TypeScript strict, accessible, responsive, performant

---

## 9. 🧬 Generative DNA — Randomization Matrix

> **How to use:** When generating a File Uploads component, pick ONE option from EACH axis below to create a unique combination. Never use the same combination twice.

### 📐 Layout Axis
1. Full drop zone (dashed border area)
2. Compact button trigger
3. Gallery grid of uploaded files
4. Progress list of uploading files
5. Combined drop zone + file list

### 🎨 Surface Axis
1. Dashed border zone with marching-ants hover
2. Glass card with file preview thumbnails
3. Outlined list items with progress bars
4. Dark zone with neon-glow hover accent
5. Minimal with icon + text only

### ⚡ Motion Axis
1. Dashed border animates to solid brand-color on drag-over
2. File thumbnails spring-scale in on upload complete
3. Progress bar fills with gradient animation
4. Drop zone pulses on drag-enter
5. Upload success: checkmark draws via SVG stroke

### 🎭 Mood Axis
1. Functional — clean, clear states, progress-focused
2. Creative — image previews, gallery layout, beautiful
3. Professional — file type icons, metadata table, strict
4. Playful — cloud upload animation, fun illustrations
5. Minimal — text link 'click to upload', no chrome

### 🧩 Composition Axis
1. Form file input field
2. Profile avatar uploader (circular crop)
3. Document manager uploader
4. Image gallery builder
5. Chat message attachment

## 10. 🎲 Spawn Recipes — Ready-to-Build Blueprints

> Each recipe is a complete design brief. Pick one as a starting point, then apply Chaos Modifiers (Section 11) to make it unique.

### Recipe 1: Neon Drop Zone
large dashed-border area (200px height). Default: muted dashed border, upload cloud icon, instruction text. Drag-over: border turns brand-color solid with glow, background tints, zone scales 1.02. Drop triggers file processing. Uploaded files appear as glass cards in a grid below with thumbnail preview.

### Recipe 2: Avatar Cropper
circular drop zone with 'click or drag' instruction. After drop: image fills circle with crop handles. Drag to reposition. Scroll to zoom. Confirm button. Processing shows circular progress ring. Complete: avatar image with success checkmark flash.

### Recipe 3: Progress Stack
compact upload button at top. Uploading files stack below as list items. Each item: file icon, name, size, progress bar with gradient fill, cancel X button. Complete items show green checkmark. Failed items show red X with retry. Items spring-animate in/out.

### Recipe 4: Gallery Builder
grid of uploaded images as cards. Drop zone is the last grid cell (dashed border). New uploads spring-scale in at drop zone position then flow into grid. Each card: thumbnail, filename, size, delete button (hover reveal). Drag to reorder cards.

## 11. 🌀 Chaos Modifiers — Stackable Enhancement Layers

> Pick 1-3 modifiers to layer on top of any recipe or DNA combination. These add unique character without changing the core design.

1. **Particle trail on hover** — tiny dots follow cursor across the surface
2. **Scan-line overlay** — 1px horizontal lines at 5% opacity, animate downward
3. **Noise grain texture** — SVG feTurbulence at 3% opacity baked into background
4. **RGB chromatic split** — 2px offset red/blue channels on entrance animation
5. **Glow pulse** — subtle box-shadow breathes between 0.2 and 0.4 opacity on a 3s loop
6. **Border gradient animation** — conic-gradient rotates 360° around the border continuously
7. **Holographic sheen** — linear-gradient at 75° sweeps across on hover, pearl-to-transparent
8. **Magnetic cursor warp** — element subtly tilts toward cursor within 200px attract radius
9. **Glitch micro-stutter** — 50ms transform jitter on entrance, then settle
10. **Frosted edge bleed** — backdrop-blur fades from 12px to 0px at edges
11. **Shadow elevation shift** — box-shadow Y-offset animates from 4px to 12px on hover
12. **Dot matrix underlay** — repeating-radial-gradient dots at 2% opacity behind content
13. **Typewriter reveal** — text characters appear one-by-one with a blinking cursor
14. **Heat distortion** — subtle CSS perspective skew that wobbles on scroll
15. **Neon flicker** — opacity pulses between 0.85 and 1.0 rapidly twice on entrance

