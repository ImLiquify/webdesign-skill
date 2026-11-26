# The design system

## Token layers

Three layers, each referring only to the one below:

1. **Primitives:** the raw scales. `--gray-50…950`, `--blue-500`, `--space-1…16`, `--radius-sm…full`, `--font-size-1…7`.
2. **Semantic tokens:** roles. `--color-bg`, `--color-surface`, `--color-surface-raised`, `--color-border`, `--color-text`, `--color-text-muted`, `--color-accent`, `--color-on-accent`, `--color-danger`, `--color-success`, `--color-focus`.
3. **Component tokens (only when needed):** `--button-height-md`, `--input-radius`.

Components use semantic or component tokens only, never raw hex or primitives. Dark mode redefines the semantic layer; components don't change.

## Starting scales

| Scale | Values |
|---|---|
| Spacing | 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64 |
| Type (UI) | 12, 13, 14, 16, 18, 20, 24, 30, 36; line height 1.4 for UI, 1.2 for headings |
| Radius | 4 (inputs, chips), 6–8 (buttons, cards), 12 (dialogs, large panels), full (pills, avatars) |
| Control height | 32 (compact), 36 (default desktop), 40–44 (touch) |
| Shadows | sm (raised), md (popover), lg (dialog); two layers each, offset, transparent dark |
| Motion | `--ease-out`, `--ease-in-out`, durations 120/180/250ms |

Density follows the product: data-dense tools use the compact end (13–14px body, 32px controls, 8–16 spacing); consumer apps the roomy end.

Colour: neutrals tinted toward the brand, one accent, semantic danger/warning/success/info, each with a subtle background, a border and a text shade that pass contrast on each other. Build ramps in `oklch()` for even lightness.

## Tailwind v4

Tokens live in CSS, not a config file:

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  --color-bg: oklch(0.99 0.003 250);
  --color-surface: oklch(0.97 0.004 250);
  --color-text: oklch(0.22 0.02 255);
  --color-text-muted: oklch(0.5 0.02 255);
  --color-accent: oklch(0.55 0.17 255);
  --radius-md: 0.5rem;
  --ease-out: cubic-bezier(0.23, 1, 0.32, 1);
}
.dark {
  --color-bg: oklch(0.17 0.01 255);
  --color-surface: oklch(0.21 0.012 255);
  --color-text: oklch(0.95 0.005 255);
}
```

Use `@starting-style` for entry animations instead of an animation plugin. Keep class lists readable; extract a component when the same class list repeats three times. Use `cva` or a variants helper for component variants, `cn()`/`tailwind-merge` for overrides.

## shadcn/ui and other libraries

- With `components.json` present, add components through the CLI (`npx shadcn@latest add <name>`) and theme them through the CSS variables, not by editing every component.
- Keep the library's accessibility (Radix/Base UI primitives) intact: don't replace a primitive's trigger with a `div`.
- Restyle defaults deliberately. A stock shadcn screen with the default zinc theme and every card the same is a generic look; set the radius, colours, fonts and density for the product.

## DESIGN.md

Write or update it when a system is created or changes. Plain language plus exact values:

```markdown
# Design system: <product>
## 1. Feel: two or three sentences on the atmosphere and density.
## 2. Colour: each role with a descriptive name, hex/oklch value and what it's used for.
## 3. Type: families, the scale, weights, where each step is used.
## 4. Space and shape: spacing scale, radius scale and when each applies, shadows/elevation.
## 5. Components: buttons (hierarchy), inputs, cards, tables, menus, dialogs: their look and states.
## 6. Motion: easing tokens, durations, what animates and what doesn't.
## 7. Rules: the do's and don'ts specific to this product.
```

Describe shapes and colours in words as well as values ("softly rounded 8px corners", "deep slate text #1E2530 for primary content") so the next person, or model, applies them correctly.
