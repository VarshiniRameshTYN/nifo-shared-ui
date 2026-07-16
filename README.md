# NIFO Shared Design System Foundation (`@nifo/shared-ui`)

This repository serves as the single source of truth for the UI styling, design tokens, and CSS architecture across the entire NIFO ecosystem (Laccis, Invoice Analyzer, HR Chatbot, Jira Incidents, NIFO-Fe, etc.).

By decoupling our design system into this shared package, we ensure 100% brand consistency, eliminate duplicated CSS code, and guarantee that Shadcn UI components naturally inherit NIFO's branding out of the box.

---

## The 4-Layer CSS Architecture

The core of this design system is built upon a strict 4-layer Tailwind CSS architecture, designed to scale cleanly across multiple applications:

1. **Layer 1: Base Layer**
   Handles standard CSS resets and native HTML typography defaults (like `h1`, `h2`, `body`), ensuring a consistent starting point across all NIFO apps.
2. **Layer 2: Theme Layer (Design Tokens)**
   The core of our brand. This exports our canonical primary blue (`#0070C0`), deep brand variations, standardized alert/risk color palettes (`success`, `warning`, `danger`), and custom `radius` tokens as CSS variables.
3. **Layer 3: Components Layer**
   Houses reusable pure CSS structural components unique to NIFO. Examples include our custom scrollbars (`nifo-scrollbar`), skeleton loaders (`nifo-shimmer`), Swiper animations (`nifo-swiper-slide`), and the chat UI wrapper (`nifo-chat-container`). 
4. **Layer 4: Utilities Layer**
   Contains custom functional overrides (like `lock-scroll` and `scrollbar-hide`) that can be applied to any element.

---

## Installation & Setup

To use this shared UI foundation in your local NIFO application, follow these steps:

### 1. Install the Package
Because this is hosted on a private Git repository, install it directly via the URL:
```bash
npm install git+https://github.com/VarshiniRameshTYN/nifo-shared-ui.git
```
*(Note: If you later publish this to an internal NPM registry, this will simply become `npm install @nifo/shared-ui`).*

### 2. Configure Tailwind (Import the Preset)
You must tell your local application's Tailwind compiler to inherit all the brand colors, shadows, and animations defined in this shared repo.

Modify your application's `tailwind.config.ts`:
```typescript
import sharedConfig from '@nifo/shared-ui/tailwind.config';
import type { Config } from 'tailwindcss';

const config: Config = {
  // 1. Inherit all NIFO branding
  presets: [sharedConfig],
  
  // 2. Point to your local app's source files
  content: [
    "./src/**/*.{js,ts,jsx,tsx,mdx}", 
  ],
  
  theme: {
    extend: {
      // 3. (Optional) Only add overrides here if absolutely necessary for this specific app
    }, 
  },
};
export default config;
```

### 3. Import Global Styles (`global.css`)
Instead of rewriting CSS variables in every application, simply import the shared stylesheet at the very top of your app's main CSS file.

Modify your application's `src/app/globals.css` (or `index.css`):
```css
/* Import the NIFO 4-Layer architecture */
@import '@nifo/shared-ui/src/global.css';

/* Any local app-specific styles go below this */
```

---

## Shadcn UI Integration

This repository is perfectly optimized for **Shadcn UI**. 

Because this package maps NIFO's hex codes to standard Tailwind variables (e.g., `--primary`, `--radius`), you can generate local Shadcn components and they will automatically style themselves correctly.

1. Ensure your app has imported the preset and CSS (Steps 2 & 3 above).
2. Initialize Shadcn in your app: `npx shadcn-ui@latest init` (**Must select `CSS Variables: yes`**).
3. Add a component: `npx shadcn-ui@latest add button`.

Your new button will automatically use the NIFO Canonical Blue and correct border radius without any manual edits!
