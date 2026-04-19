---
name: landing-page
description: Build modern, responsive landing pages from scratch. Use when asked to create a landing page, website homepage, product page, business page, or single-page site. Supports any industry — restaurants, agencies, SaaS, portfolios, events, etc. Outputs a complete, deployable static site (HTML + CSS + JS) or Next.js project. Triggers on "build me a landing page", "create a website", "make a homepage", "I need a landing page for my business".
---

# Landing Page Builder

Build production-ready landing pages in one shot.

## Workflow

### 1. Gather Requirements (ask if not provided)

- **Business name** and tagline/slogan
- **Industry/type** (restaurant, agency, SaaS, construction, etc.)
- **Primary color** (or brand colors) — default to a modern palette if not specified
- **Key sections** needed (hero, about, services, testimonials, contact, pricing, FAQ, gallery, CTA)
- **Contact info** (phone, email, address, socials)
- **Logo** — ask if they have one, or use text logo
- **Images** — ask if they have photos, or use placeholder/Unsplash
- **Deploy target** — Cloudflare Pages, Netlify, Vercel, or just local files
- **Domain** — if they have one

### 2. Choose Stack

**Default: Single HTML file** (best for most landing pages)
- One `index.html` with embedded CSS and minimal JS
- Mobile-responsive, fast-loading, zero dependencies
- Easy to deploy anywhere

**Use Next.js when:**
- Multiple pages needed (about, services, blog)
- Dynamic content or CMS integration
- Client specifically requests it

### 3. Build the Page

#### Structure (single HTML)

```
project/
├── index.html      ← Complete page with inline CSS/JS
├── images/         ← Logo, hero image, photos
└── favicon.ico
```

#### Required Sections (include all unless told otherwise)

1. **Navigation** — sticky, mobile hamburger menu, smooth scroll to sections
2. **Hero** — full-width, compelling headline + subtext + CTA button
3. **About/Services** — what the business does, 3-4 feature cards with icons
4. **Social proof** — testimonials, client logos, or stats counter
5. **CTA** — clear call-to-action with button (call now, get quote, sign up)
6. **Footer** — contact info, social links, copyright, back-to-top

#### Design Rules

- **Mobile-first** — test at 375px, 768px, 1440px
- **Single font family** — Inter or system fonts (no external font loading for speed)
- **Max 2-3 colors** — primary, dark, light/white
- **Consistent spacing** — use 8px grid (padding/margin in multiples of 8)
- **Subtle animations** — fade-in on scroll (use IntersectionObserver, no libraries)
- **Fast loading** — inline critical CSS, lazy-load images, no jQuery
- **Accessible** — proper heading hierarchy, alt texts, ARIA labels, focus styles
- **SEO basics** — meta title, description, OG tags, semantic HTML

#### CSS Approach

Use modern CSS — no frameworks unless requested:
- CSS Grid + Flexbox for layout
- CSS custom properties for theming:
  ```css
  :root {
    --primary: #2563eb;
    --primary-dark: #1d4ed8;
    --text: #1f2937;
    --text-light: #6b7280;
    --bg: #ffffff;
    --bg-alt: #f9fafb;
  }
  ```
- `clamp()` for responsive typography
- Smooth transitions on hover/focus states

#### Icons

Use inline SVG icons (no icon libraries). Common ones:
- Phone, email, location, arrow, menu, close, check, star
- Copy from references/icons.md or create simple SVGs

#### Images

- Use `https://images.unsplash.com/photo-ID?w=1200&q=80` for placeholders
- Or ask user to provide images
- Always set `width`, `height`, `loading="lazy"`, and `alt`

### 4. Deploy

**Cloudflare Pages (recommended for free hosting):**
```bash
# If wrangler is installed:
npx wrangler pages deploy . --project-name=PROJECT_NAME
```

**Netlify:**
```bash
npx netlify deploy --prod --dir=.
```

**Or just zip and send** — let user deploy manually.

### 5. Deliver

- Send a screenshot or preview link
- Provide the complete source files
- Offer to iterate on colors, content, layout

## Common Landing Page Types

| Type | Key Sections | Notes |
|------|-------------|-------|
| **Local business** | Hero, services, testimonials, map, contact | Include Google Maps embed, WhatsApp link |
| **SaaS/Product** | Hero, features, pricing, FAQ, CTA | Focus on benefits, social proof |
| **Portfolio** | Hero, work gallery, about, contact | Visual-heavy, minimal text |
| **Event** | Hero, schedule, speakers, register, venue | Countdown timer, registration form |
| **Restaurant** | Hero, menu, gallery, reviews, location | Food photos critical, online ordering link |
| **Agency** | Hero, services, case studies, team, contact | Professional tone, client logos |

## Quality Checklist

Before delivering, verify:
- [ ] Looks good on mobile (375px)
- [ ] Looks good on tablet (768px)  
- [ ] Looks good on desktop (1440px)
- [ ] All links work (smooth scroll for anchor links)
- [ ] Images have alt text
- [ ] Page loads fast (no external dependencies blocking render)
- [ ] Colors have sufficient contrast (4.5:1 for text)
- [ ] CTA buttons are prominent and clickable
- [ ] Contact info is correct
- [ ] Meta tags filled in (title, description, OG)
