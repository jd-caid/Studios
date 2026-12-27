---
title: Portfolio Conventions
inclusion: always
---

# Portfolio Conventions for JD.Caid

Simple rules for a videographer/photographer portfolio that converts visitors into clients.

## Design Principles

1. **Show, don't tell** — let the work speak. Big visuals, minimal text.
2. **One CTA per screen** — every section should have one clear action.
3. **Fast loads** — compress videos, lazy-load below the fold, prefer embedded over self-hosted.
4. **Mobile-first** — most visitors come from Instagram/social links on their phones.

## Video Best Practices

- **Hero video**: max 10-15 seconds, looped, muted by default
- **Lazy load**: only play videos when in viewport (saves bandwidth, battery)
- **Fallback**: always provide a poster image or static fallback
- **Reduced motion**: respect `prefers-reduced-motion` — hide or pause videos
- **Cloudflare Stream** for hosting (free tier, good CDN, no YouTube branding)

## Accessibility Basics

- `aria-hidden="true"` on decorative background videos
- Visible focus states (`:focus-visible`) on all interactive elements
- Skip link to main content (for keyboard users)
- Sufficient color contrast (4.5:1 for text)
- Form labels or clear placeholders with proper `aria-label`

## Conversion Elements

- **Sticky CTA**: "Book" or "Contact" always reachable (header or floating)
- **Social proof**: client logos, testimonial, or "as seen in" strip
- **Clear contact path**: form, email link, or WhatsApp — pick one primary
- **Response time hint**: "Usually responds within 24h" builds trust

## Swiss Legal Requirements

- **Impressum** (imprint) page required — name, address, contact
- **Datenschutz** (privacy policy) under nDSG + GDPR
- Avoid cookie banners: use privacy-friendly analytics (Plausible, Fathom) or none
- If collecting form data, state what you do with it

## Performance Targets

- Lighthouse Performance: 90+
- First Contentful Paint: < 1.5s
- Largest Contentful Paint: < 2.5s
- Total page weight: < 3MB (excluding streamed video)

## Content Structure

```
Hero (video + logo + tagline)
  ↓
Work sections (Sports / Music / Events)
  ↓
About (face + short bio)
  ↓
Contact (form + socials)
  ↓
Footer (legal links)
```

Keep it single-page. No one wants to click through five pages to book a videographer.
