# Stress test

UI is usually built against kind data: names that fit on one line, every optional field filled, twelve members. Production data isn't kind. Feed the UI the realistic worst case and see what breaks.

## Rules

1. **Plausible or schema-backed.** Every value is something a real user could produce, or the actual limit from the schema, database column or API. Random strings of "aaaa" prove nothing. No limit found is itself a finding.
2. **Through the real boundary.** Swap data where the demo data enters (fixture, mock, props, API stub). Never edit the markup or CSS to fake a break.
3. **Spread failures across rows,** as real data does: row 1 a long name, row 2 a long email, row 3 a one-letter name, row 4 missing an avatar.
4. **Dev-only toggle.** Never shipped.
5. **Report before fixing** (some fixes are design decisions).

## 1. Map the surface

List every value the component renders: field, source, type, limit (with `file:line`), optional or not. Include counts, timestamps, badge text, button labels from data, tooltips, avatars, and the list's own length.

## 2. Worst-case values

| Kind | Try |
|---|---|
| Long name | `Aleksandra Wiśniewska-Kowalczyk`, `Maximilian Alexander von Hohenberg-Lichtenstein III` |
| Short name | `Jo`, `X`, a single emoji |
| Email / URL | `bartholomew.fitzgerald@northwind-industries-holdings.example.com`; a 120-character URL with query string |
| Missing optional | no avatar, no role, no description, null date |
| Counts | 0, 1 (plural!), 1,284, 1,000,000, negative, a decimal |
| Money | `-€1,234,567.89`, zero, a currency with no decimals (JPY) |
| Dates | just now, 3 years ago, in the future, different time zone, far-future year |
| Non-Latin | Arabic (RTL), Thai and Vietnamese (tall diacritics), Chinese and Japanese (no spaces), German compound words |
| Mixed | emoji mid-name, a name with an apostrophe (`O'Brien`), HTML-looking text (`<b>hi</b>`, `&amp;`) |
| Long label | a translated button (German is ~30% longer), a 60-character status |
| Collections | empty, exactly one, 1,000+ rows |
| Media | a broken image URL, a very tall or very wide image |

## 3. The toggle

A small neutral segmented control fixed bottom-centre: **Demo / Worst case / Empty / One / Many**, switching instantly, kept in the URL (`?data=worst`) so a reload keeps it. Without a project, a single standalone HTML file with both datasets.

## 4. Look for these breaks

Check at the component's real container width, then 320px and the widest layout, at 200% zoom, in dark mode and RTL if supported.

| You see | Cause | Fix |
|---|---|---|
| Avatar or icon squished | flex child shrinking | `flex-shrink: 0` |
| Text overflowing its box | flex/grid child `min-width: auto` | `min-width: 0` / `minmax(0, 1fr)` |
| Email running past the edge | no break points | `overflow-wrap: anywhere` |
| Trailing menu pushed off-screen | middle content took the space | `min-width: 0` on middle, `flex-shrink: 0` on action |
| Badge wrapping to two lines | badge shrinking | `white-space: nowrap; flex-shrink: 0` |
| Avatar adrift next to a 3-line name | centre alignment on variable rows | `align-items: flex-start` |
| "1 members" | hard-coded plural | `Intl.PluralRules` |
| `1284`, `NaN`, `undefined` | raw values rendered | `Intl.NumberFormat`, null guards |
| Numbers jitter as they update | proportional figures | `tabular-nums` |
| Diacritics clipped | tight line height with overflow hidden | looser line height |
| Wrong initials | naive split | grapheme-aware initials, skip suffixes, fallback icon |
| Truncated with no way to read it | ellipsis only | tooltip or `title`, full value in detail view |
| 1,000 rows stutter | everything rendered | paginate or virtualise |
| Raw `&amp;` or markup shown | wrong escaping | escape once at render |

## 5. Report

| # | Severity | Field | Worst-case value | What happens | Fix (`file:line`) |
|---|---|---|---|---|---|

Severity: **Broken** (unreadable, unreachable, wrong data), **Ugly** (visibly wrong), **Fragile** (one step from breaking, such as no length limit). Then **Decisions for you** (truncate or wrap, paginate or virtualise, what an empty role shows), then **What held up**. Say where the toggle is and its states. Fix on request, then flip through every state again, including Demo, to check nothing regressed. Keep the worst-case fixture as a regression test.
