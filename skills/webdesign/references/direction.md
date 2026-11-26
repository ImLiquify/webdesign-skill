# Direction

How to decide what the site looks like before writing code.

## 1. The kind of site decides the visuals

| Kind | Examples | What leads the page | What to avoid |
|---|---|---|---|
| **Software** | SaaS, AI tool, developer tool, fintech app | The product's real UI, built as live HTML in one app frame, showing real work (a diff, an invoice, a query) | A generic dashboard mock; floating UI fragments with no context |
| **Product** | Hardware, furniture, food sold online | The product, big and whole, a different view in each section, every headline promise pictured | The product mid-size in a grey rounded box; the same shot twice |
| **Service** | Agency, clinic, law firm, studio, trade | The people, the work, the rooms; proof of results | Abstract shapes standing in for people |
| **Place** | Cafe, bakery, hotel, shop, gym | Photographs: the room, the food, the street. Address and hours on screen two | Shader effects, gradients, dark tech heroes, diagrams |
| **Portfolio** | Designer, photographer, architect | The work itself from the first screen; the interface recedes | Long intros before any work |
| **Content** | Docs, blog, guide, changelog | Readable structure: measure, headings, navigation | Marketing chrome on reading pages |

Effects (shaders, WebGL, animated grounds, dark glowing heroes) belong to software, gaming and hardware only. A local business gets photographs, flat colour and good type.

Light or dark comes from the use scene (who reads it, where, in what light), not the category.

## 2. Ground the design in the subject

Distinctive choices come from the subject's own world: its materials, trade vocabulary, signage, tools, era. A bakery's type and colour come from flour, crust and chalkboards; a code-review tool's from diffs and terminals. Before choosing a palette or font, write three nouns from the subject's world and let them steer.

The first screen opens with the most characteristic thing in that world, in its best form: a headline, a photograph, a live product demo, an interaction. The "big number, small label, three stats, gradient accent" hero is a default; use it only when it really is the best option.

## 3. AI tells (check the plan against these)

These are the defaults generated sites fall into. Any is fine when the brief asks for it. When the brief leaves the choice open, picking one means you weren't deciding.

**Looks**
- Cream background (~#F4F1EA) with a high-contrast serif and a terracotta accent (~#D97757).
- Near-black background with one acid-green or vermilion accent.
- Purple, violet or indigo as the brand colour; purple-to-blue gradients.
- Newspaper layout: hairline rules, zero radius, dense columns, by default.
- Tinted near-black (#0B0B0B, #111) used where black or a real colour was meant.

**Scaffolds**
- The page as a stack of identical rounded cards (icon, heading, two lines), one radius everywhere, the same soft grey shadow under each. Nested cards.
- The three-column feature grid with emoji or generic line icons.
- Logo cloud of invented companies; testimonials from invented people.
- Section numbers (01 / 02 / 03) on content that isn't a sequence.

**Type and labels**
- An eyebrow label above every heading, especially tracked-out ALL CAPS. Prefer none: the heading carries itself.
- One word in the headline set in italic, bold, gradient or a different colour.
- Gradient text.
- Monospace for small labels when nothing is code or data.
- Meta strings joined with middle dots ("Fast · Secure · Simple"); labels like "WORD — fragment"; a "→" appended to every link and button.

**Motion and decoration**
- Every section fading and sliding up on scroll; hover lift on every card.
- Glassmorphism and blur as decoration; glowing orbs and blobs as filler.
- A coloured left border on cards, callouts or list items.
- Hard offset "neo-brutalist" shadows in a site that isn't neo-brutalist.
- Emoji or unicode glyphs standing in for icons.

**Copy**
- "Elevate", "seamless", "unleash", "supercharge", "revolutionize", "cutting-edge", "game-changer", "in today's fast-paced world".
- "It's not X, it's Y" reveals; "No X. No Y. Just Z." triplets.
- Headlines that could sit on any competitor's page.

## 4. The plan

Write it before code, short enough to read in 30 seconds:

```
Kind: place (neighbourhood bakery). Nouns: flour, enamel, chalk.
Palette: Flour #F7F3EC (ground) · Crust #8A4B2A (accent, buttons) · Enamel #1F3B4D (text) · Chalk #E6E1D7 (surfaces) · Oven #C9382A (prices, sparingly)
Type: Fraunces 600 for headings (soft serif, warm), Inter 400/500 for body. Scale 16/20/28/40/64.
Layout: hero = full-bleed photo of the counter, name set large bottom-left, Order button; then hours+address; then this week's bakes (6 photos, 2 sizes); then the room; then order/pickup; footer with map link.
Bold move: the name set huge across the hero photo, cropped by the edge.
Motion: hero photo settles from 1.04 scale on load; photos zoom 1.03 inside their frame on hover; buttons press to 0.97.
```

Then do the self-check: work through a similar prompt in your head ("a bakery site"). If your plan matches what you'd get anyway on any line, change that line and say why.

## 5. Restraint

- One bold move per page. Everything else quiet and disciplined.
- Before finishing, remove one thing: the extra badge, the second accent, the decorative divider.
- Structure is information. Borders, numbers, labels and dividers must encode something about the content, not decorate it.
