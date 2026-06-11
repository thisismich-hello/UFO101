# @ufo/ui

Design system mapped 1:1 to the [UFO101 Figma file](https://www.figma.com/design/bSLSj74lsD25tplh1VlEvS).

## Usage

```tsx
import "@ufo/ui/styles/tokens.css";
import { Button } from "@ufo/ui";

<Button variant="primary">Click me</Button>
```

## Component pattern

Every component lives in its own folder:

```
src/components/Button/
  Button.tsx           Component
  Button.module.css    Styles (use var(--token), no hard-coded values)
  Button.figma.tsx     Code Connect mapping to the Figma node
  index.ts             Re-export
```

## Tokens

`src/styles/tokens.css` mirrors Figma Variables. Run the Figma → tokens sync (Phase 3 script) to regenerate.
