# UFO101

Monorepo containing:

- **`apps/web`** — Next.js application that consumes the design system.
- **`packages/ui`** — `@ufo/ui` design system. React components mapped 1:1 to the Figma file [UFO101 — Design System](https://www.figma.com/design/bSLSj74lsD25tplh1VlEvS) via [Figma Code Connect](https://www.figma.com/code-connect-docs/).

## Setup

```bash
pnpm install
pnpm dev          # start Next.js app on http://localhost:3000
```

## Code Connect

```bash
pnpm figma:publish    # publish .figma.tsx mappings to Figma
```

Requires `FIGMA_ACCESS_TOKEN` in `.env.local`.

## Structure

```
.
├── apps/web/                Next.js 16 App Router
└── packages/ui/             @ufo/ui — design system
    └── src/
        ├── components/      One folder per component (Button, Input, ...)
        ├── styles/tokens.css   CSS variables (Figma Variables → here)
        └── index.ts
```
