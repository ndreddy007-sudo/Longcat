# CLAUDE.md

This file provides guidance for AI assistants working with this codebase.

## Project Overview

LongCat-Video is a showcase website for a unified foundational video generation model developed by Meituan. It demonstrates capabilities across text-to-video, image-to-video, long video generation, and interactive multi-prompt video generation. The site uses an Apple-inspired design language with glass morphism styling.

**Homepage:** https://github.com/meituan-longcat/LongCat-Video

## Tech Stack

- **Language:** TypeScript (~5.6.3) with strict mode
- **Framework:** React 18.3 with `same-runtime` custom JSX runtime
- **Build Tool:** Vite 6.3
- **Styling:** Tailwind CSS 3.4 + inline React CSSProperties objects
- **Package Manager:** Bun (1.0.10 in CI) / npm compatible
- **Linter:** Biome 1.9.4 (primary), ESLint 9 (secondary)
- **Formatter:** Biome (primary), Prettier 3.5 (secondary, with Tailwind plugin)

## Commands

```bash
# Development server (binds to 0.0.0.0)
bun run dev        # or: npm run dev

# Production build (runs tsc type-check then vite build)
bun run build      # or: npm run build

# Lint (type-check + biome lint with auto-fix)
bun run lint       # or: bunx tsc --noEmit && bunx biome lint --write

# Format (biome format with auto-fix)
bun run format     # or: bunx biome format --write

# Preview production build locally
bun run preview    # or: npm run preview
```

## Project Structure

```
src/
├── main.tsx                  # Entry point (imports same-runtime, renders App)
├── App.tsx                   # Root component: defines shared styles, assembles sections
├── index.css                 # Global styles with Tailwind directives
├── vite-env.d.ts             # Vite type declarations
├── components/               # Reusable UI components
│   ├── header.tsx            # Navigation bar with smooth scroll
│   ├── video_card.tsx        # Single video card with controls
│   ├── video_card_mp.tsx     # Multi-prompt video card variant
│   └── text_collapse_expand.tsx  # Expandable/collapsible text
├── sections/                 # Full-page section components
│   ├── HeroSection.tsx       # Hero with background video and CTAs
│   ├── HSRecurVideoGallerySection.tsx   # Text-to-Video gallery
│   ├── HSRecurVideoGallerySection2.tsx  # Image-to-Video gallery
│   ├── HSRecurVideoGallerySection3.tsx  # Long video gallery
│   ├── HSRecurVideoGallerySection4.tsx  # Interactive video gallery
│   ├── HSRecurVideoGallerySection5.tsx  # Method comparison gallery
│   ├── HorizontalVideoGallerySection.tsx
│   ├── VideoGallerySection.tsx
│   ├── MPVideoGallerySection.tsx
│   ├── OverviewSection.tsx
│   ├── CapabilitiesSection.tsx
│   ├── FeaturesSection.tsx
│   ├── PlatformsSection.tsx
│   ├── ComparisonSection.tsx
│   ├── FAQSection.tsx
│   ├── DemoSection.tsx
│   └── Footer.tsx
└── data/
    └── videometa.tsx         # VideoMeta interface + all video metadata arrays
```

```
public/
├── assets/
│   ├── icos/                 # SVG icons (longcat_logo.svg, hf-logo.svg)
│   ├── images/               # Method demonstration PNGs
│   └── videos/               # Video assets (~1.2GB)
│       ├── teaser-30.mp4     # Hero background video
│       ├── t2v/              # Text-to-Video samples
│       ├── i2v/              # Image-to-Video samples
│       ├── long/             # Long video samples
│       └── interaction/      # Interactive video samples
├── _redirects                # Netlify SPA redirect config
```

## Architecture & Patterns

### Component Organization

- **App.tsx** is the root orchestrator: defines shared style objects (`liquidGlassCard`, `containerStyle`, `sectionStyle`, etc.) and passes them as props to sections
- **Sections** are full-page components that receive style objects and video metadata via props
- **Components** are small, reusable UI elements used within sections
- **Data** contains typed video metadata arrays consumed by gallery sections

### Styling Approach

Styles are primarily defined as React `CSSProperties` objects in `App.tsx` and passed through props. This avoids duplication and ensures design consistency. Tailwind is used for utility classes in `index.css` and component markup. Some sections use inline `<style>` tags for keyframe animations.

Key style objects defined in App.tsx:
- `liquidGlassCard` / `liquidGlassCardHover` — glass morphism card styling
- `containerStyle` — max-width centered container
- `sectionStyle` — consistent section padding/margins
- `buttonStyle` — golden gradient buttons
- `navigationStyle` — sticky nav with backdrop blur

### State Management

Minimal state — only React `useState`:
- `openFaq` in App.tsx for FAQ toggling
- `currentGroupIndex` in gallery sections for navigation
- `isExpanded` in TextCollapseExpand for text overflow

No global state library (Redux, Zustand, Context). All communication is via props.

### Data Flow

Video metadata is defined in `src/data/videometa.tsx` as typed arrays (`VideoMeta[]`). These arrays are imported in `App.tsx` and assembled into `galleryGroups` objects, then passed to gallery section components. Some videos reference external CDN URLs, others reference local files in `public/assets/videos/`.

## Key Configuration

### TypeScript (`tsconfig.json`)
- Strict mode enabled
- Target: ES2020
- JSX: `react-jsx` with `jsxImportSource: "same-runtime/dist"`
- Module resolution: `bundler` (Vite-optimized)
- `noEmit: true` — type-check only, Vite handles transpilation

### Vite (`vite.config.ts`)
- Base path: `/LongCat-Video/` (for GitHub Pages)
- `same-runtime` JSX runtimes excluded from pre-bundling
- Dev server auto-opens browser

### Biome (`biome.json`)
- Lints and formats `src/**/*.ts` and `src/**/*.tsx`
- Space indentation, double quotes for JS/TS
- Import organization enabled
- Accessibility rules mostly disabled (showcase site)
- `noUnusedVariables` turned off

### Tailwind (`tailwind.config.js`)
- Dark mode via `class` strategy
- Extended theme with CSS variable-based colors and animations
- Uses `tailwindcss-animate` plugin

## Deployment

- **Netlify** (primary): Auto-deploys from main. Config in `netlify.toml`. Build: `bun run build`, publish: `dist`
- **GitHub Pages** (secondary): Deploys from `gh-pages` branch via `.github/workflows/deploy.yml`. Uses Bun 1.0.10

## Conventions

### Naming
- **Components/Sections:** PascalCase filenames and exports (`HeroSection.tsx`)
- **Utility components:** snake_case filenames (`video_card.tsx`, `text_collapse_expand.tsx`)
- **Functions:** camelCase (`smoothScrollTo`, `handleTabClick`)
- **Interfaces:** PascalCase with `Props` suffix (`HeaderProps`, `VideoCardProps`)
- **Style constants:** camelCase (`liquidGlassCard`, `containerStyle`)
- **Data arrays:** camelCase with category prefixes (`videometas_t2v_motion`, `videometas_i2v_1`)

### Component Pattern
```tsx
interface SectionProps {
  sectionId: string;
  sectionStyle: React.CSSProperties;
  containerStyle: React.CSSProperties;
  liquidGlassCard: React.CSSProperties;
  liquidGlassCardHover: React.CSSProperties;
  galleryGroups: Array<{ title: string; videometas: VideoMeta[] }>;
}

const SectionComponent: React.FC<SectionProps> = ({ ...props }) => {
  // Implementation
};

export default SectionComponent;
```

### Important Notes
- The `same-runtime` package replaces the default React JSX runtime — do not switch to standard `react-jsx` without updating tsconfig and vite config
- Video prompts are primarily in Chinese
- Several sections in `App.tsx` are commented out but preserved for future use
- Files ending in `_bk.tsx` are backups — do not delete without confirmation
- No test framework is configured; quality is maintained via TypeScript strict mode and Biome linting
