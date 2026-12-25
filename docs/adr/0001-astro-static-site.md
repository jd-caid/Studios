# ADR-0001: Use Astro as static site generator

**Status**: Accepted  
**Date**: 2025-01-14

## Context

Need to choose a framework for a videographer portfolio website. Requirements:
- Content-focused (videos, photos, text)
- Bilingual (German/English)
- Fast loading (mobile-first audience from Instagram/YouTube)
- Simple to maintain
- Free or cheap hosting

Developer has experience with Angular and Vue.

## Decision

Use **Astro** as the static site generator.

## Rationale

- **Simpler than Angular/Vue**: HTML-first components, no reactivity system to learn
- **Static output**: Generates plain HTML files, no JavaScript runtime needed
- **Fast by default**: Zero JS shipped unless explicitly added
- **Built-in i18n**: First-class support for multilingual sites
- **Free hosting**: Works on Netlify, Vercel, Cloudflare Pages (all free tier)
- **Familiar patterns**: Component syntax similar enough to Vue SFCs

## Alternatives considered

- **Plain HTML/CSS**: Too repetitive for multi-page site with shared layout
- **Next.js**: Overkill for a static portfolio, heavier build
- **Vue/Nuxt**: More complexity than needed for mostly-static content
- **Angular**: Far too heavy for this use case

## Consequences

- Need to learn Astro's `.astro` file format (minimal learning curve)
- Videos remain embedded from YouTube/Vimeo (Astro doesn't change this)
- Can add interactive islands later if needed (contact form, etc.)
