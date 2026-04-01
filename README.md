# Velocity GTM — AI-Native Go-To-Market Agency Starter Kit

> **An open-source blueprint for launching an AI-powered go-to-market agency targeting B2B SaaS startups.**

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Status: Template](https://img.shields.io/badge/Status-Template-orange.svg)

---

## ⚠️ Important Disclaimer

**This is a template project, not an active business.** It was built as a demonstration of how to research, plan, and launch a go-to-market agency from scratch using AI-assisted workflows.

Here's what's real and what's not:

| Component | Status | Details |
|-----------|--------|---------|
| **Competitive Research** | ✅ Real | 15 GTM agencies profiled with real data from their websites, Clutch, G2, and industry sources (March 2026) |
| **Market Sizing** | ✅ Real | Industry figures sourced from Yahoo Finance, PepperInsight, GTM Strategist, and other publications |
| **Pricing Benchmarks** | ✅ Real | Competitor pricing ranges verified from public sources |
| **Industry Trends** | ✅ Real | AI adoption stats, ABM trends, and market shifts from cited reports |
| **"Velocity GTM" Brand** | 🟡 Mock | Example name, logo, and identity — replace with your own |
| **Website Metrics** | 🔴 Mock | Hero stats (312%, $2.84M pipeline, 67% CAC reduction) are fabricated placeholders |
| **Client Testimonials** | 🔴 Mock | "Trusted by 20+ SaaS startups" and all social proof are fictional |
| **Financial Projections** | 🟡 Modeled | Based on real competitor benchmarks but not validated against actual operations |
| **About Section Stats** | 🔴 Mock | Team size, pipeline figures, and launch count are all placeholder |

**The research is real. The company is a template.** Fork it, replace the mock data with your own, and build something real.

---

## What's Inside

```
velocity-gtm-repo/
├── README.md                              # You're here
├── LICENSE                                # MIT License
├── CUSTOMIZATION.md                       # Step-by-step guide to make it yours
├── website/
│   └── index.html                         # Full single-page agency website (HTML/CSS/JS)
├── strategy/
│   └── business-strategy.md               # 900-line business strategy document
├── research/
│   └── competitive-analysis.csv           # 15-agency competitive research dataset
└── docs/
    └── architecture.md                    # Technical decisions and design rationale
```

### 🌐 Website (`website/`)

A production-grade, single-page agency website built with:

- **No frameworks** — pure HTML, CSS, and JavaScript
- **Dark/light mode** with system preference detection
- **Responsive** — mobile-first, tested at 375px and 1440px
- **Typography** — Clash Display (headlines) + Satoshi (body) from Fontshare
- **Animations** — scroll reveals, animated counters, particle effects, floating data cards
- **Sections** — Hero, Services (4 pillars), Process (3 steps), Results, Pricing (3 tiers), About, CTA, Footer
- **Custom SVG logo** with velocity/speed motif
- **Semantic HTML5** with accessibility features (skip links, ARIA labels, focus states)

To preview locally:
```bash
cd website
python -m http.server 8000
# Open http://localhost:8000
```

Or just open `website/index.html` directly in your browser.

### 📊 Strategy (`strategy/`)

A comprehensive business strategy document covering:

1. **Market Opportunity** — TAM/SAM/SOM sizing, structural tailwinds, underserved segments
2. **Competitive Landscape** — 10-agency comparison table with pricing, services, AI capability, and weaknesses
3. **Positioning & Differentiation** — Why "AI-native GTM" is defensible and how to own the category
4. **Service Offerings** — Four pillars with specific deliverables, timelines, and pricing
5. **Pricing Strategy** — Three tiers (Launch/Scale/Enterprise) with unit economics
6. **Go-To-Market Plan** — How to get the first 5 clients, content strategy, partnerships
7. **Operations & Team** — Lean founding structure, key hires, tech stack
8. **Financial Projections** — Year 1-3 revenue models, break-even analysis
9. **Risk Assessment** — Market, operational, and competitive risks with mitigation strategies

### 🔍 Research (`research/`)

Raw competitive analysis data in CSV format profiling 15 agencies:

- Kalungi, Refine Labs, Directive Consulting, Heinz Marketing, Ironpaper
- Lean Labs, SmartBug Media, New Breed Revenue, Bay Leaf Digital, Closed Loop
- Winning by Design, Pavilion (Revenue Collective), TOPO (Gartner), Demandbase/Iron Horse
- SaaS Marketing Inc

Each row includes: core services, pricing model, target clients, differentiators, notable clients/case studies, weaknesses/gaps, and source URLs.

---

## Quick Start

### Option 1: Fork and Customize

1. Fork this repo
2. Read `CUSTOMIZATION.md` for a step-by-step guide
3. Replace "Velocity GTM" with your agency name
4. Update mock metrics with your real data (or remove them)
5. Deploy to Vercel, Netlify, Cloudflare Pages, or any static host

### Option 2: Use as Research Reference

The `strategy/` and `research/` directories are valuable even if you don't use the website. The competitive analysis and market sizing can inform your own GTM agency planning.

### Option 3: Build on Top

The website is framework-free vanilla HTML/CSS/JS. You can:
- Convert it to a Next.js/Astro/Nuxt project
- Add a CMS for blog content
- Integrate Calendly or Cal.com for the booking CTA
- Connect a form backend (Formspree, Basin, etc.)
- Add analytics (Plausible, PostHog, Mixpanel)

---

## Deploying the Website

### Vercel
```bash
cd website
npx vercel --prod
```

### Netlify
```bash
cd website
npx netlify deploy --prod --dir=.
```

### Cloudflare Pages
```bash
cd website
npx wrangler pages deploy . --project-name=your-agency
```

### GitHub Pages
Enable GitHub Pages in your repo settings, point it to the `website/` directory.

---

## Who This Is For

- **Aspiring agency founders** who want a head start on market research and positioning
- **SaaS consultants** exploring the GTM agency model
- **Developers** who want a high-quality agency website template
- **Anyone studying** the B2B SaaS GTM agency competitive landscape

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Website | Vanilla HTML5, CSS3, JavaScript (ES6+) |
| Fonts | Clash Display + Satoshi (Fontshare CDN) |
| Hosting | Any static host (Vercel, Netlify, Cloudflare, S3, GitHub Pages) |
| Strategy Doc | Markdown |
| Research Data | CSV |

No build step. No dependencies. No node_modules. Just files.

---

## Contributing

This is a community template. Contributions are welcome:

- **Add more agencies** to the competitive research
- **Improve the website** design, accessibility, or performance
- **Expand the strategy** with additional frameworks or playbooks
- **Create variants** for different niches (vertical SaaS, PLG-focused, enterprise-only)
- **Add integrations** (CMS, analytics, form backends, booking tools)

Please open an issue first to discuss significant changes.

---

## License

MIT — do whatever you want with it. See [LICENSE](LICENSE) for details.

---

## Credits

Built with [Perplexity Computer](https://perplexity.ai) using AI-assisted research, strategy development, and web development. Competitive research conducted in March 2026 using publicly available sources.

---

*If you build something with this, I'd love to see it. Open an issue or tag me.*
