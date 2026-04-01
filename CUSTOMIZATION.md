# Customization Guide

Step-by-step instructions for turning this template into your own GTM agency.

---

## Step 1: Replace the Brand

### Agency Name
Search and replace across all files:

```bash
# Find all instances of "Velocity GTM"
grep -r "Velocity GTM" website/ strategy/
grep -r "VelocityGTM" website/ strategy/
grep -r "velocitygtm" website/ strategy/
```

Replace with your agency name in:
- `website/index.html` — page title, nav logo, hero, footer, meta tags
- `strategy/business-strategy.md` — throughout the document

### Logo
The current logo is an inline SVG in `website/index.html`. Search for the `<svg` tags inside the nav and footer. Replace with your own SVG, or use a text-based logo.

The favicon is also an inline SVG in the `<link rel="icon">` tag in the `<head>`. Update it to match your new logo.

### Colors
The color system is defined in CSS custom properties at the top of `website/index.html`:

```css
/* Dark theme */
[data-theme="dark"] {
  --color-primary: #00C2FF;      /* Main accent — change this first */
  --color-primary-hover: #33CEFF;
  --color-primary-glow: rgba(0, 194, 255, 0.15);
  --color-warm: #FF6B35;          /* Secondary accent */
  ...
}

/* Light theme */
[data-theme="light"] {
  --color-primary: #0090C0;
  ...
}
```

To change the accent color:
1. Pick your primary color
2. Create a hover state (slightly lighter)
3. Create glow/subtle variants (same hue, low opacity)
4. Update both dark and light theme blocks
5. Ensure WCAG AA contrast (4.5:1 for body text, 3:1 for large text)

### Fonts
Fonts are loaded from Fontshare CDN. To change:

1. Browse [Fontshare](https://www.fontshare.com/) or [Google Fonts](https://fonts.google.com/)
2. Update the `<link>` tag in `<head>`
3. Update the CSS variables:
```css
--font-display: 'Your Display Font', sans-serif;
--font-body: 'Your Body Font', sans-serif;
```

---

## Step 2: Replace Mock Data

### Website Metrics (Critical)
These are the fabricated numbers you must replace or remove:

| Location | Current Mock Value | What To Do |
|----------|-------------------|------------|
| Hero data card | "312%" growth rate | Replace with real metric or remove card |
| Hero data card | "$2,840,000" pipeline | Replace with real metric or remove card |
| Hero data card | "67%" lower CAC | Replace with real metric or remove card |
| Hero data card | "+47% MoM" badge | Replace with real metric or remove card |
| Trust indicators | "20+ SaaS startups" | Replace with real count or change to "Now accepting founding clients" |
| Results section | "4.7x" pipeline increase | Replace with real data or use industry benchmarks with citation |
| Results section | "67%" lower CAC | Replace or remove |
| Results section | "90 Days" to pipeline | Replace or remove |
| Results section | "30+" launches | Replace or remove |
| About section | "2024" founded | Replace with your actual year |
| About section | "12" team members | Replace with actual count |
| About section | "$84M+" pipeline | Remove until you have real data |
| About section | "30+" launches | Remove until you have real data |

### Pre-Launch Alternative Copy
If you don't have metrics yet, replace the Results section with:

- **Methodology showcase** — explain your process with more detail
- **Industry benchmarks** — "Companies using AI-powered GTM see 4-7x higher conversion rates" (cite Landbase research)
- **Founding story** — why you're building this, your background
- **Beta offer** — "Founding clients get 30% off for life"

### Contact Information
Replace in the CTA section and footer:
- `hello@velocitygtm.com` → your email
- Social links (LinkedIn, X) → your profiles
- "Menlo Park, CA" → your location

---

## Step 3: Customize Services

The four service pillars in `website/index.html` are:

1. GTM Strategy & Market Intelligence
2. Sales Enablement & Pipeline Architecture
3. Content & Demand Generation
4. AI GTM Automation

Each is a `<div class="service-card">` element. You can:
- Rename them
- Change the descriptions and bullet points
- Add or remove service cards
- Change which card gets the `service-card--featured` class (full-width spotlight)

---

## Step 4: Customize Pricing

The three pricing tiers are in the Pricing section. For each tier, update:
- Tier name (Launch / Scale / Enterprise)
- Price range
- Target description ("For early-stage SaaS...")
- Feature bullet points
- CTA button text

If you're not ready to show pricing publicly, replace the entire section with a "Let's talk" CTA that links to a discovery call booking page.

---

## Step 5: Update the Strategy Document

The strategy in `strategy/business-strategy.md` is written for Velocity GTM specifically. To adapt it:

1. **Keep the market research** — the market sizing, trends, and competitive data are real and useful
2. **Update the positioning** — rewrite Section 4 for your specific angle
3. **Adjust the pricing model** — Section 6 may need to change based on your cost structure
4. **Revise financial projections** — Section 9 assumptions may not match your situation
5. **Personalize the founder advantage** — rewrite for your specific background

---

## Step 6: Update the Research

The competitive analysis in `research/competitive-analysis.csv` was conducted in March 2026. Agencies change their pricing, services, and positioning regularly. To keep it current:

1. Revisit each agency's website quarterly
2. Check Clutch, G2, and industry review sites
3. Add new entrants to the market
4. Remove agencies that have pivoted away from GTM

---

## Step 7: Deploy

The website is a single HTML file with no dependencies. Deploy anywhere:

- **Vercel** — `npx vercel website/ --prod`
- **Netlify** — drag and drop the `website/` folder
- **Cloudflare Pages** — connect your GitHub repo
- **GitHub Pages** — enable in repo settings
- **Any web server** — just serve the HTML file

### Custom Domain
After deploying, point your domain's DNS to your host. All major hosts (Vercel, Netlify, Cloudflare) have guides for custom domain setup.

---

## Common Customizations

### Add a Blog
The website is static HTML. For a blog, consider:
- **Astro** — converts this to a content-driven static site
- **11ty** — minimal static site generator
- **Ghost** — hosted CMS with a separate blog subdomain

### Add Booking
Replace the "Book a Strategy Call" CTA link with:
- [Cal.com](https://cal.com) — open-source scheduling
- [Calendly](https://calendly.com) — popular scheduling tool
- [SavvyCal](https://savvycal.com) — designed for sales teams

### Add Analytics
Add before the closing `</head>` tag:
- [Plausible](https://plausible.io) — privacy-friendly, lightweight
- [PostHog](https://posthog.com) — product analytics + session replay
- [Fathom](https://usefathom.com) — simple, privacy-first

### Add a Form Backend
Replace the email input form with:
- [Formspree](https://formspree.io) — simple form endpoint
- [Basin](https://usebasin.com) — form backend with spam filtering
- [Getform](https://getform.io) — form backend with integrations
