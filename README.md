# JD.Caid

Portfolio website for a videographer/photographer.

## Quick start

```bash
npm install
npm run dev
```

Then open http://localhost:4321

## Project structure

```
├── src/
│   ├── pages/          # Routes (each .astro file = one page)
│   ├── layouts/        # Page templates (header, footer, etc.)
│   └── components/     # Reusable UI pieces
├── public/             # Static files (images, fonts)
├── docs/
│   ├── adr/            # Architecture Decision Records
│   ├── agents/         # AI agent configuration
│   └── archive/        # Old planning docs (reference only)
├── AGENTS.md           # Instructions for AI agents
└── GLOSSARY.md         # Domain terminology
```

## Commands

| Command         | Action                                      |
|-----------------|---------------------------------------------|
| `npm run dev`   | Start dev server at localhost:4321          |
| `npm run build` | Build production site to `./dist/`          |
| `npm run preview` | Preview production build locally          |
