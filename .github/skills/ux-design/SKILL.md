---
name: ux-design-2026
description: Modern UX/UI design guidance for portfolio and creative websites (2026). Dark cinematic aesthetic, video-first, mobile-first, accessibility-compliant. Use when designing screens, reviewing layouts, choosing typography, or building components.
---

# UX Design 2026 — Portfolio & Creative Sites

Guidance for building modern portfolio websites with a dark, cinematic, content-first aesthetic. Based on current best practices and adapted for videographer/creative portfolios.

## Philosophy

- **Content over chrome.** The work is the star. UI should frame it, not compete with it.
- **Calm over clever.** Motion and effects serve understanding, not decoration.
- **Dark by default.** Dark backgrounds make video and photo content pop.
- **Mobile-first.** Most traffic comes from Instagram/social links on phones.

## Design Direction: Dark Cinematic

This project uses a dark, immersive aesthetic inspired by Cinevo and Cameroll templates.

### Color System

```css
:root {
  --color-bg: #0a0a0a;        /* Near-black background */
  --color-surface: #141414;    /* Slightly lifted surfaces */
  --color-text: #ffffff;       /* Primary text */
  --color-muted: #888888;      /* Secondary text */
  --color-accent: #ff4d00;     /* Call-to-action (orange) */
}
```

**Rules:**
- Text on dark: use pure white (#fff) or near-white for body, muted gray for secondary
- Accent sparingly: buttons, hover states, active indicators only
- No gray-on-gray: ensure 4.5:1 contrast minimum

### Typography

**Display:** Anton, Bebas Neue, or Oswald — bold, condensed, uppercase for headlines
**Body:** Inter, DM Sans, or system fonts — clean, readable at small sizes

```css
h1 { font-size: clamp(48px, 12vw, 120px); }  /* Responsive headlines */
body { font-size: 16px; line-height: 1.5; }   /* Readable body */
```

**Rules:**
- Headlines: uppercase, tight letter-spacing (0.02em), line-height 1–1.1
- Body: sentence case, comfortable line-height (1.5–1.6)
- Hierarchy through size, not weight: one font family is enough

### Layout

**Hero:** Full viewport height, video or image background with gradient overlay
**Grid:** 4px or 8px base unit for all spacing
**Sections:** Generous vertical padding (80–120px desktop, 48–64px mobile)

```
Mobile:  1 column, 20px padding
Tablet:  2 columns, 24px padding  
Desktop: 2-4 columns, max-width 1200-1400px
```

**Rules:**
- Let content breathe: white space is not wasted space
- Full-bleed images and video when showcasing work
- Sticky header with minimal height, transparent or blur on scroll

## Core Rules

### Visual

| Rule | Value |
|------|-------|
| Body text | ≥16px |
| Line height | 1.4–1.6 for body, 1–1.1 for headlines |
| Line length | 50–75 characters max |
| Text contrast | 4.5:1 minimum (white on #0a0a0a = 21:1 ✓) |
| Spacing scale | 4px base: 4, 8, 12, 16, 24, 32, 48, 64, 80, 120 |

### Interaction

| Rule | Value |
|------|-------|
| Feedback | < 100ms feels instant |
| Transitions | 150–300ms, ease-out or cubic-bezier |
| Large motion | ≤ 500ms |
| Touch targets | ≥ 44×44px on mobile |
| Hover states | Subtle: opacity, scale(1.02), or underline |

### Accessibility

| Rule | Implementation |
|------|---------------|
| Keyboard nav | All interactive elements focusable, visible focus ring |
| Focus ring | 2px solid with offset, contrasting color |
| Alt text | Meaningful for content images, empty for decorative |
| Reduced motion | Respect `prefers-reduced-motion` |
| Color alone | Never the only indicator (add icon, text, or pattern) |

## Component Patterns

### Hero Section

```
┌─────────────────────────────────────┐
│  [Video/Image Background]           │
│  ┌─────────────────────────────┐    │
│  │  Gradient Overlay           │    │
│  │  ┌───────────────────┐      │    │
│  │  │  HEADLINE         │      │    │
│  │  │  Tagline          │      │    │
│  │  └───────────────────┘      │    │
│  │                             │    │
│  │  [Scroll indicator]         │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

- Full viewport (100vh)
- Video: autoplay, muted, loop, no controls
- Overlay gradient: transparent top → 90% black bottom
- Content centered, z-index above overlay
- Scroll hint at bottom: animated line or chevron

### Work/Portfolio Grid

```
┌──────────┬──────────┐
│  Skate   │  Musik   │
│          │          │
├──────────┼──────────┤
│  Snow    │  Vlog    │
│          │          │
└──────────┴──────────┘
```

- Aspect ratio: 16:9 or 4:3 for video thumbnails
- Hover: scale(1.02-1.05), reveal title/arrow
- Gap: 2px for edge-to-edge, 12-20px for spaced
- Background: thumbnail or solid color placeholder

### Contact Form

```
┌─────────────────────────────────┐
│  LET'S WORK                     │  ← Bold headline
│                                 │
│  Name ________________________  │  ← Label above or placeholder
│  Email _______________________  │
│  Message _____________________  │
│  ____________________________   │
│                                 │
│  [SUBMIT]                       │  ← High contrast button
└─────────────────────────────────┘
```

- Labels: above field or as placeholder (not both)
- Border: subtle bottom border, highlight on focus
- Button: inverted colors (white bg on dark), hover → accent
- Validation: inline, next to field, not just at top

### Navigation

```
┌─────────────────────────────────────────┐
│ LOGO              Work  About  [Contact]│
└─────────────────────────────────────────┘
```

- Fixed/sticky, transparent or blur-on-scroll
- Logo: left aligned, links to home
- Links: minimal (3-5 max), right aligned
- CTA: bordered or filled button style
- Mobile: hamburger menu or bottom bar

## Anti-Patterns to Avoid

**Generated-UI tells:**
- ❌ Purple/indigo gradients as default
- ❌ Glassmorphism on everything
- ❌ Emoji as icons
- ❌ Cards nested in cards
- ❌ Every section centered with identical padding
- ❌ Gray-on-gray "minimal" text
- ❌ Hover-only affordances (no touch/keyboard)

**Portfolio-specific:**
- ❌ Autoplay video with sound
- ❌ Lightbox that traps keyboard focus
- ❌ No way to pause/stop video
- ❌ Work samples with no context (title, date, role)
- ❌ Contact form with no confirmation
- ❌ Social links that open in same tab

## Video Embedding

### YouTube (free, SEO benefit)

```html
<iframe 
  src="https://www.youtube.com/embed/VIDEO_ID?autoplay=1&mute=1&loop=1&playlist=VIDEO_ID&controls=0"
  allow="autoplay; encrypted-media"
  loading="lazy"
></iframe>
```

### Cloudflare Stream (premium, no branding)

```html
<iframe
  src="https://customer-CODE.cloudflarestream.com/VIDEO_ID/iframe?autoplay=true&muted=true&loop=true&controls=false"
  allow="autoplay; fullscreen"
></iframe>
```

**Rules:**
- Background video: always muted, autoplay, loop
- Portfolio video: show controls, provide play/pause
- Lazy load below-fold videos
- Provide poster image for slow connections

## Responsive Breakpoints

```css
/* Mobile first */
@media (min-width: 640px)  { /* Tablet */ }
@media (min-width: 768px)  { /* Tablet landscape */ }
@media (min-width: 1024px) { /* Desktop */ }
@media (min-width: 1280px) { /* Large desktop */ }
```

**Mobile adjustments:**
- Stack columns vertically
- Increase touch targets to 48px
- Reduce headline sizes (but keep bold)
- Hide decorative elements
- Full-width buttons

## Review Checklist

Before shipping, verify:

- [ ] Renders correctly at 320px width
- [ ] All interactive elements keyboard-accessible
- [ ] Focus states visible
- [ ] Video has muted autoplay (or poster + play button)
- [ ] Contact form validates and shows confirmation
- [ ] Legal pages exist (Impressum, Datenschutz for Swiss law)
- [ ] Social links open in new tab
- [ ] No horizontal scroll at any breakpoint
- [ ] Text readable at 200% zoom
- [ ] Dark mode is the default (matches content)

## Sources

- [Laws of UX](https://lawsofux.com/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [NN/g](https://www.nngroup.com/)
- [Refactoring UI](https://www.refactoringui.com/)
- Cinevo, Cameroll, Jett (Framer templates)
- [szilu/ux-designer-skill](https://github.com/szilu/ux-designer-skill)
- [ui-ux-pro-max](https://github.com/TPN-Labs/ClaudeSkills/tree/main/skills/ui-ux-pro-max)
