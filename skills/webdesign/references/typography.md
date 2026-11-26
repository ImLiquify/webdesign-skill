# Typography

Type carries the personality of the page. Get size, measure and line height right first; they matter more than the typeface.

## Choosing faces

- Pick for the job and the subject, not habit. Avoid the faces you'd reach for on any project (Inter, Roboto, Arial, system UI) as the display voice unless the brief wants neutral.
- One family, or two clearly different ones (serif + sans, condensed + normal, geometric + humanist). Two faces that look alike create unease.
- Check the family has the weights and italics you need, good figures, and covers the site's languages.
- Use fonts with a web licence: Google Fonts, Fontshare, or self-hosted files the client owns. Self-host when possible.
- "Type for a moment" (headlines, buttons, logo) can have character. "Type to live with" (body) must be calm and readable.

Good starting points by mood (go past them once you know the subject):

| Mood | Display | Body |
|---|---|---|
| Warm, crafted | Fraunces, Recoleta, Instrument Serif | Inter, Source Sans 3 |
| Editorial, literary | Newsreader, Playfair Display, GT Sectra-like | Source Serif 4, Charter |
| Precise, technical | Geist, Satoshi, General Sans | Geist, IBM Plex Sans |
| Bold, loud | Clash Display, Anton, Archivo Black | Archivo, Manrope |
| Friendly product | Plus Jakarta Sans, Outfit, Cabinet Grotesk | same family |

## Measurements

| Thing | Value |
|---|---|
| Body size | 16px minimum, 17–18px on reading-heavy pages |
| Measure | 45–75 characters, about 65ch (`max-width: 65ch`) |
| Body line height | 1.5–1.7 (serif body a little more than sans) |
| UI text line height | 1.3–1.4 |
| Heading line height | 1.05–1.2, tighter as size grows |
| Display tracking | 0 to −0.03em on large sizes; never below −0.04em |
| Small caps / labels tracking | +0.02 to +0.06em, if labels are used at all |
| Display max | about 6rem (96px) on desktop |

Use a scale with a steady ratio (1.2–1.333 for UI-heavy pages, up to 1.5 for expressive ones) and fluid sizes for headings:

```css
--step-0: clamp(1rem, 0.96rem + 0.2vw, 1.125rem);
--step-1: clamp(1.25rem, 1.15rem + 0.5vw, 1.5rem);
--step-2: clamp(1.6rem, 1.4rem + 1vw, 2.25rem);
--step-3: clamp(2.2rem, 1.8rem + 2vw, 3.5rem);
--step-4: clamp(3rem, 2.2rem + 4vw, 5.5rem);
```

## Hierarchy

- Three levers: size, weight, colour. Combine two for important text; all three only for the single most important element.
- Labels and metadata are quieter than the values they describe.
- More space above a heading than below it, so it belongs to what follows.
- `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs, to avoid orphans.
- `font-variant-numeric: tabular-nums` wherever numbers are compared or update.
- Body weight 400 or above; bold (600–700) for emphasis, sparingly.

## Loading

- Preload the one or two critical font files (`<link rel="preload" as="font" type="font/woff2" crossorigin>`).
- `font-display: swap`, a matched fallback stack, and `size-adjust` on the fallback if the swap jumps.
- WOFF2 only, subset if large. Keep total font weight under ~150 KB.
- Variable fonts when you need three or more weights.

## Using type as design

A headline can be the visual: set very large and cropped by the edge, mixed weights of one family, a single word on a line. When type is the hero, keep everything else quiet. Don't accent one word in another colour or italic by habit (see `direction.md` §3).
