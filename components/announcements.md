# 21st.dev Component Skill: Announcements

> **Priority:** HIGH
> **Category:** 21st.dev Design System Archive
> **Total Variants on 21st.dev:** 10+
> **Training Data:** 0 production-grade component prompts analyzed
> **Purpose:** Generate award-winning, production-ready Announcements components with unique designs every time.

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

1. Create the component file in `/components/ui/announcement.tsx`
2. Install required dependencies: `class-variance-authority`
3. Ensure `cn()` utility exists at `@/lib/utils`
4. Use `cva()` for variant management when the component has multiple visual states
5. Wrap with `React.forwardRef` for composability with form libraries
6. Add `displayName` for DevTools debugging
7. Export both the component and any variant helper (e.g., `announcementVariants`)

## 7. Anti-Patterns

- **[ANTI-PATTERN]** Using inline styles instead of Tailwind utility classes
- **[ANTI-PATTERN]** Hardcoding colors — always use CSS custom properties or Tailwind theme tokens
- **[ANTI-PATTERN]** Missing keyboard navigation — all interactive Announcements must be keyboard-accessible
- **[ANTI-PATTERN]** No `focus-visible` ring — always provide visible focus indicators
- **[ANTI-PATTERN]** Omitting `aria-*` attributes on interactive elements
- **[ANTI-PATTERN]** Using `px` units for responsive dimensions — prefer `rem`, `%`, or Tailwind spacing

## 8. Design Philosophy

When generating Announcements components:

1. **Never repeat a design** — with 10+ archetypes available, each generation should be unique
2. **Layer composition** — combine background effects, surface treatments, and interaction layers
3. **Micro-interactions** — hover states, focus rings, active scales, entrance animations
4. **Dark mode first** — design for dark backgrounds, add light mode as enhancement
5. **Production-ready** — TypeScript strict, accessible, responsive, performant

---

## 9. 🧬 Generative DNA — Randomization Matrix

> **How to use:** When generating a Announcements component, pick ONE option from EACH axis below to create a unique combination. Never use the same combination twice.

### 📐 Layout Axis
1. Top-of-page sticky banner
2. Floating pill badge centered
3. Side rail notification strip
4. Modal spotlight with backdrop
5. Inline card between content sections

### 🎨 Surface Axis
1. Gradient mesh background (brand colors)
2. Frosted glass with animated border
3. Solid dark with accent text highlights
4. Confetti-particle background overlay
5. Outlined card with shimmer sweep

### ⚡ Motion Axis
1. Slide-down reveal with bounce
2. Typewriter text reveal for headline
3. Confetti particle burst on mount
4. Pulse-glow highlight on CTA button
5. Parallax scroll-away on user scroll

### 🎭 Mood Axis
1. Celebration — confetti, warm colors, exclamation
2. Urgent — red/orange, pulsing, bold text
3. Subtle — minimal, muted, easy to dismiss
4. Product launch — gradient, 3D mockup peek, hype
5. Community — warm, avatar clusters, social proof

### 🧩 Composition Axis
1. Dismissible top banner (remembers state)
2. Overlay blocking page until acknowledged
3. Inline section break announcement
4. Floating badge that expands on click
5. Full-bleed hero-style takeover

## 10. 🎲 Spawn Recipes — Ready-to-Build Blueprints

> Each recipe is a complete design brief. Pick one as a starting point, then apply Chaos Modifiers (Section 11) to make it unique.

### Recipe 1: Launch Banner
sticky top bar with animated gradient background (brand colors sweeping left-to-right). Bold headline with sparkle emoji. CTA button with magnetic hover effect. Dismiss X with fade-out + collapse animation. 40px height.

### Recipe 2: Confetti Spotlight
centered modal card with confetti canvas particles bursting from center on mount. Glass card with celebration message, large emoji, and action button. Backdrop dims to 60%. Card springs in with scale.

### Recipe 3: Subtle Pill
small rounded-full pill floating at top-center with 'NEW' badge. Slides down on mount. Expands to reveal full announcement on click. Gradient border animation. Dismisses by flying upward.

### Recipe 4: Side Rail
thin vertical strip on the right edge of viewport. Rotated text reading upward. Expands to card on hover. Colored accent background. Click navigates to announcement detail.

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

