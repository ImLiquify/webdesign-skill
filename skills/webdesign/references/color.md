# Colour, depth and imagery

## Colour

- **Design the hierarchy in greyscale first.** If the page doesn't read without colour, colour won't save it.
- Build a palette of 4–6 named colours with roles: ground, surface, text, muted text, accent, and one signal colour if needed. Give each a shade range (50–900) only when the UI needs tints.
- Tint the greys toward the palette (cool UIs toward blue-grey, warm UIs toward brown-grey). Pure #808080 greys look dead.
- Text on coloured surfaces: tint secondary text from that surface's hue, never plain grey.
- One accent used with intent: the main action, links, key highlights. If everything is accented, nothing is.
- Contrast: body text ≥ 4.5:1, large text (≥ 24px, or ≥ 18.7px bold) ≥ 3:1, UI borders and icons ≥ 3:1.
- Prefer `oklch()` for building shade ramps; it keeps perceived lightness even.
- Don't use colour alone to carry meaning; pair it with text or an icon.
- Semantic tokens in code (`--color-text`, `--color-surface`, `--color-accent`), never raw hex in components.

Dark mode, when the site has one: not inverted light mode. Ground near #0F1115–#16181D (not pure black), raise surfaces by lightening them rather than with shadows, reduce accent saturation slightly, and set `color-scheme: dark` plus a matching `<meta name="theme-color">`.

## Spacing and layout scale

- One spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128. No 13px or 37px.
- Space within a group is smaller than space between groups. Related things sit closer.
- Start with too much space and remove; generated pages are usually too dense or uniformly padded.
- Sections on landing pages: 96–160px vertical padding on desktop, 64–96px on phones.
- Constrain widths: text to ~65ch, forms to 320–480px, page content to one max width (1120–1280px) with equal left and right edges.

## Depth

- Shadows mean elevation. Small for raised (buttons, cards), large for floating (menus, modals). If everything floats, nothing does.
- A good shadow has two layers, a tight darker one and a wide soft one, both transparent dark, with a vertical offset:

```css
--shadow-sm: 0 1px 2px rgb(0 0 0 / .06), 0 1px 1px rgb(0 0 0 / .04);
--shadow-md: 0 4px 12px -2px rgb(0 0 0 / .08), 0 2px 4px -1px rgb(0 0 0 / .05);
--shadow-lg: 0 16px 40px -8px rgb(0 0 0 / .14), 0 6px 12px -4px rgb(0 0 0 / .06);
```

- Depth without shadows: a change of ground, a 1px border a little lighter or darker than the surface, overlap.
- A radius scale with meaning: small for inputs and chips, medium for cards, large for big media, full for pills. Nested corners: inner radius = outer radius − padding.

## Imagery

- Real photographs of the real thing beat illustration. For a client with no photos, use licensed stand-ins of the same kind of thing (Unsplash, Pexels), list each in the report as a stand-in, and credit in one footer line. Never present stock as the client's own people, product or place.
- No caption explaining or labelling a decorative image.
- Fixed aspect ratios and `object-fit: cover`; crop deliberately; never stretch.
- Text over photos needs a scrim (a gradient from transparent to ~60% dark) or a solid panel.
- Software: show the real product UI, built as HTML in the brand's tokens, doing real work.
- Icons from one real set (Lucide, Phosphor, Tabler, Heroicons) at one stroke weight. Brand logos are the real logo files in their own colours, never redrawn. No emoji as icons.
- Every image area renders at every width. An empty box or a broken image ships as a bug.

## Browser surfaces

The parts you didn't draw still carry the design. Theme them from the palette:

```css
::selection { background: var(--color-accent); color: var(--color-on-accent); }
:root { accent-color: var(--color-accent); caret-color: var(--color-accent); }
a { text-underline-offset: .2em; text-decoration-thickness: 1px; }
:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }
```
