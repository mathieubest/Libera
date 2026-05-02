# Liiberia Effects Showcase: V1 Design Spec

## Overview

**Goal:** Build a portfolio-quality website showcasing 30-50 frontend effects/components with live interactive parameter controls, educational documentation, and preparation for V2 npm library.

**Approach:** Monorepo structure separating reusable effect components from the Next.js showcase website. Each effect lives as a self-contained module with configuration, documentation, and code. The showcase renders effects dynamically with real-time parameter controls and syntax-highlighted code display.

**Tech Stack:** 
- Monorepo: pnpm workspaces
- Effects Library: React + TypeScript
- Showcase Site: Next.js (App Router) + React Router for navigation
- Effects Libraries: Framer Motion, GSAP, Three.js, and others (added iteratively)
- Hosting: Vercel

---

## Project Scope

### V1 (Current)
- Showcase website with gallery view (browsable by category)
- 30-50 effects displayed with live examples
- Interactive parameter controls (sliders + color picker) for tweaking effects in real-time
- Full source code display with syntax highlighting
- Documentation per effect (description, how it works, techniques used)
- Tags system (library used: Framer Motion, GSAP, Three.js; category: Hover, Animation, etc.)
- Portfolio-ready presentation
- Hosted on Vercel

### V2 (Deferred)
- In-browser code editor for each effect
- npm library package for effects-library
- Possible framework-agnostic versions

---

## Repository Structure

```
liiberia/
├── packages/
│   ├── effects-library/
│   │   ├── src/
│   │   │   ├── effects/
│   │   │   │   ├── 3d-hover-card/
│   │   │   │   │   ├── index.tsx (React component)
│   │   │   │   │   ├── effect.config.ts (parameter definitions)
│   │   │   │   │   └── README.md (how it works, techniques)
│   │   │   │   ├── shimmer-shine/
│   │   │   │   ├── animated-sidebar/
│   │   │   │   └── [more effects]/
│   │   │   ├── hooks/
│   │   │   │   └── useParamControl.ts (shared param management)
│   │   │   └── types.ts (EffectConfig, Parameter types)
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   └── effects-showcase/
│       ├── src/
│       │   ├── app/
│       │   │   ├── page.tsx (category gallery home)
│       │   │   ├── effects/
│       │   │   │   └── [slug]/
│       │   │   │       └── page.tsx (individual effect detail page)
│       │   │   └── layout.tsx (header, navigation)
│       │   ├── components/
│       │   │   ├── Hero.tsx (landing page hero section)
│       │   │   ├── EffectViewer.tsx (renders effect with live params)
│       │   │   ├── ParameterControls.tsx (sliders, color picker)
│       │   │   ├── CodeDisplay.tsx (syntax-highlighted code)
│       │   │   ├── CategoryGallery.tsx (browse effects by category)
│       │   │   └── EffectCard.tsx (gallery card preview)
│       │   ├── lib/
│       │   │   └── effects-metadata.ts (all effect metadata: title, tags, category, description, code snippet)
│       │   └── styles/ (or use Tailwind)
│       ├── public/
│       ├── package.json
│       └── next.config.js
│
├── pnpm-workspace.yaml
├── package.json (root, shared scripts and dev dependencies)
└── docs/
    └── superpowers/
        └── specs/
```

---

## Effect Component Structure

Each effect in `effects-library/src/effects/[effect-name]/` follows this pattern:

### `index.tsx` - React Component
```typescript
import { EffectConfig, EffectParams } from '../../types';

export interface EffectProps {
  params: EffectParams;
}

export const ThreeDHoverCard: React.FC<EffectProps> = ({ params }) => {
  // Component receives current parameter values
  // Re-renders when params change
  return (
    <motion.div
      animate={{
        rotateX: params.rotateX || 0,
        rotateY: params.rotateY || 0,
      }}
      transition={{
        damping: params.damping,
        stiffness: params.stiffness,
      }}
    >
      {/* Effect renders here */}
    </motion.div>
  );
};
```

### `effect.config.ts` - Parameter Definition
```typescript
export const config: EffectConfig = {
  name: '3D Hover Card',
  description: 'A card that rotates in 3D space on mouse hover',
  category: 'Hover',
  tags: ['Framer Motion', 'Interactive'],
  difficulty: 'beginner',
  
  params: [
    {
      name: 'speed',
      type: 'slider',
      min: 0.1,
      max: 2,
      default: 1,
      label: 'Animation Speed'
    },
    {
      name: 'damping',
      type: 'slider',
      min: 1,
      max: 50,
      default: 20,
      label: 'Damping (spring physics)'
    },
    {
      name: 'stiffness',
      type: 'slider',
      min: 1,
      max: 200,
      default: 100,
      label: 'Stiffness (spring physics)'
    },
  ],
  
  colors: {
    primary: '#ffffff', // default
    accent: '#000000',
  },
  
  codeSnippet: `// Actual component code for display`
};
```

### `README.md` - Documentation
```markdown
# 3D Hover Card

## How It Works
Explanation of the technique, motion principles, etc.

## Key Concepts
- Framer Motion's animate prop
- CSS 3D transforms
- Pointer events

## Techniques Used
- Spring physics (damping/stiffness)
- Conditional animation triggers
```

---

## Showcase Site: Pages & Flows

### Landing Page & Gallery (`/`)
Minimal two-section layout:

**Section 1: Hero (Viewport Height)**
- Large title: "Liiberia"
- One-line tagline: "A living encyclopedia of frontend effects"
- Subtext: Brief explanation (~2-3 sentences) of what Liiberia is (showcase of React effects, learn techniques, tweakable parameters, open source)
- Scroll indicator or subtle animation encouraging scroll down
- Minimal design, mostly whitespace

**Section 2: Category Gallery (Below Hero)**
- Lists all effects grouped by category (Hover, Animation, Text, etc.)
- Each effect shows as a card with:
  - Thumbnail/preview image
  - Effect title
  - Tags (Framer Motion, Three.js, etc.)
  - Category badge
- Clicking a card navigates to `/effects/[slug]`

### Effect Detail Page (`/effects/[slug]`)
Layout has three sections:

1. **EffectViewer** (top/left)
   - Live preview of the effect
   - Renders the component with current parameter values
   - Updates in real-time as user adjusts controls

2. **ParameterControls** (right side)
   - For each param in effect.config.ts:
     - If type === 'slider': render range slider with min/max/default
     - If type === 'color': render color picker
   - Label and current value displayed
   - Sliders update state, which re-renders EffectViewer

3. **Documentation & Code** (bottom)
   - Effect title and description
   - Tags and category
   - "How It Works" section (from README.md)
   - Syntax-highlighted code block (from effect.config.ts codeSnippet)
   - Copy-to-clipboard button

---

## Data Flow

```
User adjusts slider
  ↓
ParameterControls state updates
  ↓
EffectViewer props update
  ↓
Effect component re-renders with new params
  ↓
User sees live visual change
```

### Metadata Management

`effects-showcase/src/lib/effects-metadata.ts` imports all effects and consolidates metadata:

```typescript
import { config as threeDCardConfig } from '@liiberia/effects-library/effects/3d-hover-card/effect.config';
import { ThreeDHoverCard } from '@liiberia/effects-library/effects/3d-hover-card';

export const allEffects = [
  {
    slug: '3d-hover-card',
    component: ThreeDHoverCard,
    ...threeDCardConfig,
  },
  // ... more effects
];
```

Each effect page dynamically loads based on the slug:
```typescript
const effect = allEffects.find(e => e.slug === params.slug);
```

---

## Parameter System (Real-Time Tweaking)

**For all effects:**
- Color picker for primary/accent colors (if defined in config)
- Any slider defined in `params` array becomes an interactive control
- Sliders have min/max bounds defined in config
- Current value shown next to each slider
- Parameter names are human-readable (label field)

**Example interaction:**
1. User sees "Damping" slider (0-50)
2. Moves slider to 30
3. Component receives `params: { damping: 30 }`
4. Spring animation in effect recalculates and re-renders
5. User sees the difference in real-time

---

## Styling & Visual Design

- Clean, professional portfolio aesthetic
- Dark/light mode support (consider Tailwind CSS)
- Responsive: gallery cards stack on mobile, effect page stacks controls/viewer on mobile
- Syntax highlighting for code blocks (use Prism or similar)
- Smooth transitions and animations throughout

---

## Initial Effects (From Existing Code)

User has existing effects in other repos:
- 3D Hover Card (Framer Motion)
- Shimmer/Shine effect (Framer Motion or GSAP)
- Animated Multi-Layer Sidebar (Framer Motion)

These will be extracted, refactored into the library structure, and become the first effects in the showcase. More effects will be added iteratively (weekly/daily).

---

## Success Criteria for V1

- [ ] Monorepo set up with pnpm workspaces
- [ ] effects-library package with proper structure
- [ ] effects-showcase Next.js app with dynamic effect pages
- [ ] Landing page with minimal hero section explaining Liiberia
- [ ] 3+ initial effects extracted and working
- [ ] Gallery page displays effects by category (scrollable from landing page)
- [ ] Parameter controls (sliders + color picker) update effects in real-time
- [ ] Code display with syntax highlighting
- [ ] Deployed to Vercel
- [ ] README with instructions for adding new effects
- [ ] Portfolio-ready presentation

---

## Next Steps (V2+)

- In-browser code editor
- npm package publishing
- Framework-agnostic versions (Svelte, Vue, vanilla JS)
- More effects (50+ total)
- SEO/blog section explaining techniques
- Community contributions

---

## Notes

- This is an iterative learning project; categories and final count of effects will emerge during building
- The architecture supports easy addition of new effects (add folder, export config + component)
- V2 code editor will require no major refactoring; current structure prepares for it
