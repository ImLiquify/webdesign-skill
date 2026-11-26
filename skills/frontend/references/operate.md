# Product UI patterns

In product UI the user is trying to get something done. Scannability, consistency and the platform's conventions come before expression.

## Layout

- App shell: sidebar (collapsible, 220–260px) or top nav, a page header (title, one primary action, secondary actions in an overflow menu), then content.
- One primary action per view, top right of the page header or bottom of a form.
- Align to one grid; consistent page padding (24–32px desktop, 16px mobile).
- Hierarchy through size, weight and colour, not boxes. Group with space first, then a subtle surface change, then a border. Avoid boxes inside boxes.
- Key metric large, its context small. Labels quieter than values.

## Navigation

- Current location always visible (`aria-current="page"`). Breadcrumbs past two levels deep.
- The back button works: every view, tab, filter and open panel has a URL.
- Command menu (`⌘ K`) for apps with many destinations or actions.
- Mobile: bottom tab bar with 3–5 items, or a drawer. Don't hide the primary action behind a menu.

## Tables and lists

- Left-align text, right-align numbers, `tabular-nums`. Headers quieter than data.
- Row height 40–48px (compact 32–36). Zebra stripes or row dividers, not both.
- Sticky header on long tables; sticky first column on wide ones; horizontal scroll inside the table container, never the page.
- Sorting, filtering and pagination reflected in the URL. Show the result count.
- Bulk actions appear when rows are selected, with the count.
- Empty table: explain and offer the action. No results: show the filter that caused it and a way to clear it.
- More than ~100 rows: paginate or virtualise.

## Forms and settings

- One column. Labels above fields. Group with headings and space, not boxes.
- Mark the optional fields, not the required ones (when most are required).
- Validate on blur, then live once the field has been corrected. Errors under the field.
- Settings that apply instantly show a short confirmation; settings with a Save button show unsaved state and warn on leave.
- Destructive settings live in a separate danger section, confirmed by typing the name or with an undo.
- Long forms: save progress, show steps, allow going back without losing input.

## Dashboards

- Start from the questions the user asks every day; one view answers the most important one at the top.
- 3–5 key numbers at most, each with its comparison (vs last period) and a clear time range.
- Charts: the right type for the question (line for change over time, bar for comparing, avoid pie beyond 3 slices), direct labels over legends, accessible colours, tooltips with exact values, and the axis starting at zero for bars.
- No decorative sparklines, progress rings or placeholder cards standing in for real content.

## Empty, first-run and onboarding

- First use: what this area is for, one action to start, optionally a sample to explore.
- Teach in context (an empty state, an inline hint) rather than a tour of tooltips.
- Celebrate rare milestones lightly; never block the user with it.

## Feedback

- Toasts for background results (bottom or top-right, auto-dismiss 4–6s, pause on hover and when the tab is hidden, an action like Undo where it helps, `aria-live`).
- Inline messages for anything about a specific field or row.
- Progress for anything over ~1s; a skeleton for content; never a full-page spinner for a partial load.

## Generic-UI tells in apps

- The stock component library theme untouched (default zinc, default radius, default font).
- Every area wrapped in an identical card with the same shadow.
- A hero-metric strip of four identical stat cards with sparklines on every dashboard.
- Purple/indigo accents and gradients; glass panels; glowing borders.
- Emoji as icons, icons with no labels in primary navigation.
- Lorem ipsum, "John Doe", round numbers everywhere.
- Coloured left borders on alerts and cards.
- Modals for tasks that need neither interruption nor protected focus.
