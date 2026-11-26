# Layout and sections

## The page as screens

- Plan the page as screens at 1440×900. The hero owns the first screen alone, with its main button inside it.
- Each section is about one or two screens tall and holds one idea. No next section's heading peeking into the hero.
- Every section sits on the same container: equal left and right edges, nothing drifting to one side, no sideways scroll at any width.
- Vary compositions between sections (split, full-bleed image, grid of mixed sizes, single statement, list) so the page has rhythm. Never the same structure twice in a row, and never the whole page as a stack of identical cards.
- Change the ground (a surface colour, a dark band, a full-bleed photo) once or twice to mark chapters, rather than adding dividers.

## The hero

Lead with the most characteristic thing in the subject's world (`direction.md` §2). Common strong forms:

- **Product forward:** headline left, real product big on the right or bleeding off the bottom edge.
- **Full-bleed photograph** with the name or headline set over it on a scrim.
- **Type-led:** a very large headline as the visual, little else.
- **Live demo:** the product's real interaction, usable right there.

Check the hero at 390: headline, one line of support, the main button, and the start of the visual all fit on the first phone screen.

## Grids and alignment

- Left-align by default. Centre only short headlines, a single-action closer, and empty states.
- A 12-column grid on desktop, 4–6 on tablet, 1 column at 390 with buttons full width.
- In feature lists, feature one item large and keep the rest smaller. Equal weight everywhere means no hierarchy.
- Let images bleed out of cards and sections; not everything needs a box.
- Two levels of boxes deep at most. Never a card inside a card.

## Navigation and footer

- Nav: logo, 3–6 links, the main action. On phones, a full-screen or sheet menu with a button that says its state (`aria-expanded`).
- A sticky header stays short and never covers focused elements or anchor targets (`scroll-margin-top`).
- Footer: what a visitor looks for last (contact, address and hours for a place, legal, social, sitemap links), plus the credit line for stand-in photos.

## Responsive

- Check at 1440, 1024, 768, 390 and 320. Splits stack text first on phones.
- Use `clamp()` for type and spacing, container queries for components that live in different widths.
- Tap targets at least 44×44px on phones with 8px between them.
- Full-bleed layouts respect `env(safe-area-inset-*)`.
- Never disable zoom (`user-scalable=no`, `maximum-scale=1`).

## Section patterns that work

| Need | Pattern |
|---|---|
| Show features | Alternating split rows with real product shots; or one big feature plus a list of smaller ones |
| Prove it works | Real numbers with sources, real customer quotes with name and role, case-study snippets |
| Pricing | 2–3 plans, the recommended one marked by weight not a rainbow badge, a comparison table below |
| A place | Hours and address early, photos of the offer and the room, booking or order, map link |
| Closing | One statement and the main action again; or a large photo with the action |
| FAQ | Real objections, short answers, `<details>` for disclosure |
