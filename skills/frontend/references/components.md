# Components

## Architecture

- One component, one job. Split past ~200 lines or when a part is reused.
- Colocate the component, its styles, tests, stories and small hooks.
- Prefer composition (children, slots, compound components like `<Tabs><Tabs.List/>…`) over a growing list of boolean props.
- Variants are a small fixed set (`variant`, `size`), not free-form style props.
- Keep state as low as possible; derive instead of syncing; put shareable UI state (tabs, filters, pagination, open panels) in the URL.
- Server data through the project's data layer (React Query, SWR, loaders), with loading and error handled at the boundary.
- Forward refs and spread remaining props onto the root element so the component composes.

## Every state

| State | What it needs |
|---|---|
| Default | Real-looking content |
| Hover | A visible change on pointer devices only (`@media (hover: hover)`) |
| Focus | `:focus-visible` ring from the focus token, 2px, offset 2px |
| Active / pressed | Instant feedback (`scale(0.97)` or a darker fill) on pointer-down |
| Disabled | Reduced contrast, `cursor: not-allowed`, still readable; say why when it isn't obvious |
| Loading | Skeleton matching the final layout for content; spinner inside the button for actions; keep the button's width |
| Empty | What this is, why it's empty, the action that fills it |
| Error | What happened and how to fix it, next to where it happened; retry where possible |
| Success | Confirm with the same verb as the action ("Saved", "Invited 3 people") |
| Selected / current | More than colour: weight, a mark, `aria-current` / `aria-selected` |

Interactive states get more contrast than rest, never less.

## Button hierarchy

Primary (filled accent, one per view), secondary (subtle fill or outline), tertiary (text), destructive (danger colour, only for the destructive action itself, often secondary-weight until confirmation). Labels are verb + object. Icon buttons have tooltips and `aria-label`. Destructive actions get a confirmation or, better, an undo window.

## Interaction craft

- Respond on pointer-down. Remove artificial delays, debounces on clicks, and 300ms tap delays (`touch-action: manipulation`).
- Optimistic updates for low-risk actions, with rollback on failure.
- Popovers and menus scale in from their trigger (`transform-origin` from the trigger); modals stay centred.
- Tooltips: a short delay on the first, instant on the next one while the pointer stays in the group.
- Menus and lists: arrow keys move, Home/End jump, typing jumps to a match, Escape closes and returns focus to the trigger.
- Dialogs trap focus, close on Escape, return focus on close, and use `overscroll-behavior: contain`.
- Drags use pointer capture, track 1:1, accept a quick flick by velocity, add friction past boundaries instead of a hard stop, ignore a second finger, disable text selection while dragging, and have a keyboard alternative.
- Inputs: keep focus where the user is typing; never steal it with `autoFocus` on mobile.
- Keyboard shortcuts for frequent actions, shown in menus and tooltips (`⌘ K`), and never animated.

## Text that doesn't break

- Flex/grid children holding text get `min-width: 0`; avatars, icons and trailing actions get `flex-shrink: 0`.
- Decide per field: wrap (names, titles), truncate at the end with a tooltip (descriptions, previews), truncate in the middle (file names, emails, hashes), clamp to 2–3 lines (card previews). Never truncate numbers, money or dates.
- `overflow-wrap: anywhere` on emails and URLs. `tabular-nums` on numbers that change or line up.

## Icons and images

One icon set at one stroke width (Lucide, Phosphor, Tabler, Heroicons), sized to the text it sits next to (16px with 14px text, 20px with 16px). Avatars fall back to initials (from grapheme clusters, first and last word) then an icon. Images have fixed aspect ratios.
