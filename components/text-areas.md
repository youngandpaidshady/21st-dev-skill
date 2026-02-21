# 21st.dev Component Skill: Text Areas

> **Priority:** HIGH
> **Category:** 21st.dev Design System Archive
> **Total Variants on 21st.dev:** 22+
> **Training Data:** 0 production-grade component prompts analyzed
> **Purpose:** Generate award-winning, production-ready Text Areas components with unique designs every time.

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

1. Create the component file in `/components/ui/text-area.tsx`
2. Install required dependencies: `class-variance-authority`
3. Ensure `cn()` utility exists at `@/lib/utils`
4. Use `cva()` for variant management when the component has multiple visual states
5. Wrap with `React.forwardRef` for composability with form libraries
6. Add `displayName` for DevTools debugging
7. Export both the component and any variant helper (e.g., `text-areaVariants`)

## 7. Anti-Patterns

- **[ANTI-PATTERN]** Using inline styles instead of Tailwind utility classes
- **[ANTI-PATTERN]** Hardcoding colors — always use CSS custom properties or Tailwind theme tokens
- **[ANTI-PATTERN]** Missing keyboard navigation — all interactive Text Areas must be keyboard-accessible
- **[ANTI-PATTERN]** No `focus-visible` ring — always provide visible focus indicators
- **[ANTI-PATTERN]** Omitting `aria-*` attributes on interactive elements
- **[ANTI-PATTERN]** Using `px` units for responsive dimensions — prefer `rem`, `%`, or Tailwind spacing

## 8. Design Philosophy

When generating Text Areas components:

1. **Never repeat a design** — with 22+ archetypes available, each generation should be unique
2. **Layer composition** — combine background effects, surface treatments, and interaction layers
3. **Micro-interactions** — hover states, focus rings, active scales, entrance animations
4. **Dark mode first** — design for dark backgrounds, add light mode as enhancement
5. **Production-ready** — TypeScript strict, accessible, responsive, performant

---

## 9. 🧬 Generative DNA — Randomization Matrix

> **How to use:** When generating a Text Areas component, pick ONE option from EACH axis below to create a unique combination. Never use the same combination twice.

### 📐 Layout Axis
1. Standard multi-line textarea
2. Auto-expanding textarea
3. Textarea with character count
4. Textarea with toolbar (rich text)
5. Code editor textarea

### 🎨 Surface Axis
1. Dark with glow border on focus
2. Outlined with resize handle
3. Glass with backdrop blur
4. Underline-only (minimal style)
5. Solid fill with no visible border

### ⚡ Motion Axis
1. Focus: border glow transitions to brand-color
2. Auto-resize: height animates smoothly
3. Character count: color shifts as limit approaches
4. Toolbar: items stagger-in on focus
5. Error: border turns red + shake animation

### 🎭 Mood Axis
1. Chat — auto-resize, send button, attachment option
2. Form — label, placeholder, character limit, validation
3. Code — monospace, line numbers, syntax potential
4. Note — large, minimal, distraction-free
5. Feedback — star rating above textarea, submit below

### 🧩 Composition Axis
1. Contact form message field
2. Chat message composer
3. Comment/reply box
4. Code/markdown editor
5. Notes/journal entry field

## 10. 🎲 Spawn Recipes — Ready-to-Build Blueprints

> Each recipe is a complete design brief. Pick one as a starting point, then apply Chaos Modifiers (Section 11) to make it unique.

### Recipe 1: Auto-Grow Glass
frosted-glass textarea that auto-expands height as user types. Smooth height transition (spring). Focus: brand-color border glow. Character count in bottom-right corner, turns orange at 80% and red at 100%. Placeholder fades out on type.

### Recipe 2: Chat Composer
compact textarea (2 lines default) with send button to right. Auto-grows up to 6 lines. Attachment button left. Shift+Enter for new line, Enter to send. Focus glow. Button pulses when message is ready. Used in chat interfaces.

### Recipe 3: Code Input
monospace textarea with dark (#0d0d0d) background. Line numbers on left. Tab key inserts spaces (not focus change). Focus: subtle green border. Resize handle. Scrollbar thin and styled. Used for code/JSON input fields.

### Recipe 4: Toolbar Rich
textarea with formatting toolbar above (Bold, Italic, Link, List icons). Toolbar items have hover highlight. Toolbar fades/slides in on focus, out on blur. Textarea below with clean styling. Word count in footer bar. Form-field usage.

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

