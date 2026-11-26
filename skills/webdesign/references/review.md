# Review

Used in Stage 7, and as the whole job in `review` mode. Look at the rendered page (screenshots at 1440 and 390), then the code.

## 1. Scored checklist (score = passed ÷ 12 × 10, rounded)

1. **First screen:** says what it is, for whom or where, one hard fact, the main action inside the hero, at 1440 and 390.
2. **Hierarchy:** the squint test passes (blur your eyes: the order of importance still reads), and it works in greyscale.
3. **One system:** one button pair, one card style, one radius scale, one link look, one heading scale; every value on the spacing and type scales.
4. **Type:** body ≥ 16px, measure ≤ 75ch, comfortable line height, balanced headings, real fonts loaded with fallbacks.
5. **Colour:** palette of named roles, tinted greys, accent used with intent, contrast passes.
6. **Layout:** one idea per section, equal edges, varied compositions, no sideways scroll at 320.
7. **Imagery:** real or clearly stand-in photos, the subject shown, no empty frames, one icon set.
8. **Copy:** headings name things, buttons are verb + object, no slop words, nothing invented.
9. **Motion:** one authored moment at most two, hover and press feedback, nothing fades on every scroll, reduced motion respected.
10. **Accessibility:** keyboard reachable with visible focus, labels and alt text, landmarks, tap targets.
11. **States and resilience:** forms validate inline, empty/loading/error states, long content wraps.
12. **Performance:** images sized and modern, fonts preloaded, no layout shift, no blocking scripts.

State the score and the rows to fix to reach 10.

## 2. AI-tells scan

Go through `direction.md` §3 against what's on the page. Each one present without the brief asking for it is a finding.

## 3. Findings format

One table, worst first. Severity: **Broken** (unreadable, unreachable, wrong, inaccessible), **Ugly** (works but visibly wrong or generic), **Polish** (small craft details).

| # | Severity | Where | What's wrong | Fix |
|---|---|---|---|---|
| 1 | Broken | `index.html:42` | Menu button has no accessible name | `aria-label="Open menu"` and `aria-expanded` |
| 2 | Ugly | hero | Headline accents one word in gradient (AI tell) | Single colour; carry emphasis with size |
| 3 | Polish | `styles.css:88` | `transition: all .3s` | `transition: transform .2s var(--ease-out)` |

For code-level craft issues, a Before / After / Why table is clearer:

| Before | After | Why |
|---|---|---|
| `transform: scale(0)` | `scale(.95); opacity: 0` | Nothing appears from nothing |

Use `file:line` locations so they're clickable. Then list **what already holds up**, so the user knows what not to touch.

## 4. Fixing

- Fix Broken and Ugly; Polish when cheap.
- Visual additions follow the rule in SKILL.md Stage 7 (existing tokens, before/after screenshots, revert if worse).
- Re-check the fixed areas in the browser at the same widths.
