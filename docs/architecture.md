# Architecture & Design Decisions

Technical decisions behind this project and why they were made.

---

## Website Architecture

### Why Vanilla HTML/CSS/JS

No React. No Next.js. No build step. Reasons:

1. **Zero dependencies** — nothing to update, no security vulnerabilities, no breaking changes
2. **Instant deploy** — upload to any static host, done
3. **Maximum forkability** — anyone can edit an HTML file, not everyone knows React
4. **Performance** — single file, no JS bundle, loads in under 1 second
5. **Longevity** — HTML/CSS/JS won't be deprecated. Framework-dependent code will eventually break

If you need a framework (for a blog, dynamic content, or a SaaS dashboard), the HTML is clean enough to convert to any framework. The CSS custom properties map 1:1 to Tailwind tokens if you prefer that route.

### Design System

The website uses a CSS custom property-based design system:

- **Type scale** — fluid `clamp()` values from 12px to 80px
- **Spacing** — 4px base unit system (4, 8, 12, 16, 20, 24, 32, 48, 64, 80, 96, 128)
- **Colors** — semantic roles (bg, surface, text, primary, warm) with dark/light variants
- **Radius** — consistent border-radius tokens
- **Shadows** — three levels (sm, md, lg) tuned for dark backgrounds

### Typography

- **Clash Display** (Fontshare) — geometric display face with strong character. Used for all headings. Loaded at weights 400-700.
- **Satoshi** (Fontshare) — clean geometric sans with good readability at small sizes. Used for body text, UI elements, and navigation. Loaded at weights 300-700.

Both are loaded from Fontshare's CDN with `display=swap` for performance.

### Dark-First Design

The site defaults to dark mode (`data-theme="dark"` on `<html>`) because:
1. The target audience (SaaS founders, technical leaders) tends to prefer dark interfaces
2. The electric blue accent (#00C2FF) has more visual impact on dark backgrounds
3. Data visualization elements (the hero cards) read better on dark surfaces
4. It differentiates from the majority of agency sites that are white/light

Light mode is fully supported via the toggle button.

### Animation Strategy

- **Scroll reveals** — `IntersectionObserver` adds `.visible` class to `.reveal` elements. CSS handles the transition (opacity + translateY). No animation libraries.
- **Animated counters** — JavaScript counts up numbers when the Results section enters the viewport. Eased timing for natural feel.
- **Floating particles** — CSS-only particle effect in the hero using pseudo-elements and keyframe animations. Lightweight, no canvas.
- **Data cards** — CSS float animation on the hero data visualization cards. Subtle, continuous movement that suggests live data.

All animations respect `prefers-reduced-motion: reduce`.

---

## Strategy Document

### Research Methodology

The competitive analysis was conducted using:

1. **Web search** across multiple engines for each agency
2. **Direct site visits** to read pricing pages, service pages, about pages, and case studies
3. **Review aggregation** from Clutch.co, G2.com, and industry-specific review sites
4. **Industry reports** from GTM Strategist, Gartner, SignalFire, and B2B marketing publications

All cited figures include source URLs. The research was conducted in March 2026 — pricing and positioning may have changed since.

### Financial Model Assumptions

The Year 1-3 projections assume:
- Solo founder with 2-3 contractors
- No office (remote-first)
- Existing entity (no incorporation costs)
- Bay Area cost of living built into founder draw
- Client acquisition primarily through content + outbound (low paid acquisition spend)
- 85-90% gross margins (services business, minimal COGS beyond tools)
- Net margins of 40-60% at scale

These are modeled, not validated. Adjust based on your actual cost structure.

---

## File Format Choices

- **HTML (website)** — single file for maximum portability. No build step means anyone can edit and deploy.
- **Markdown (strategy)** — universal, renders on GitHub, convertible to PDF/DOCX/HTML. The `.pplx.md` extension enables rich rendering in Perplexity but any markdown viewer works.
- **CSV (research)** — opens in Excel, Google Sheets, or any data tool. Easy to sort, filter, and extend.
