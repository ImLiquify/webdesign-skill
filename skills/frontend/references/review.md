# Review

Look at the rendered UI first (screenshots at the real width and at 390), then the code.

## 1. Scored checklist (score = passed ÷ 12 × 10, rounded)

1. **Primary task:** the main action is obvious within seconds; one primary button per view.
2. **Hierarchy:** the squint test passes; labels quieter than values; works in greyscale.
3. **System:** only existing tokens and components, or new ones added to the token layer; one button hierarchy, one radius scale, one focus style.
4. **Type and density:** consistent scale, readable sizes (≥ 13px for dense UI, ≥ 16px for reading), `tabular-nums` where numbers align.
5. **States:** loading, empty, error, success, disabled and selected all designed.
6. **Interaction:** instant press feedback, correct popover origins, sensible tooltip timing, optimistic updates where safe, destructive actions confirmable or undoable.
7. **Keyboard:** everything reachable and operable, logical order, visible focus, Escape closes and restores focus, arrow keys in menus and lists.
8. **Accessibility:** names and roles (icon buttons labelled), labels on fields, live regions for async messages, contrast, 24px minimum targets (44px on touch).
9. **Resilience:** passes the stress test; long content wraps or truncates deliberately; plurals and number formats correct.
10. **Responsive:** works at the real container width, 768 and 390; tables scroll inside themselves; no page sideways scroll.
11. **Motion:** purposeful only, under ~250ms for UI, none on keyboard actions, transform/opacity only, reduced motion respected.
12. **Code:** semantic elements, no `transition: all`, no `outline: none` without replacement, no raw hex in components, state in the URL where it should be, no console errors.

State the score and which rows to fix to reach 10.

## 2. Generic-UI scan

Go through the tells at the end of `operate.md`. Each one present without a reason is a finding.

## 3. Findings

One table, worst first. Severity: **Broken**, **Ugly**, **Polish**.

| # | Severity | Where | What's wrong | Fix |
|---|---|---|---|---|

For code-level craft, use Before / After / Why:

| Before | After | Why |
|---|---|---|
| `transition: all 300ms` | `transition: transform 200ms var(--ease-out)` | Name properties; `all` animates layout too |
| no `:active` style | `transform: scale(.97)` on `:active` | Presses need instant feedback |
| `transform-origin: center` on a popover | origin at the trigger | It should grow from what opened it |

Use `file:line` locations. Then list **what already holds up**.

## 4. Fixing

Fix Broken and Ugly; Polish when cheap. Visual additions reuse existing tokens with a before/after screenshot and are reverted if worse. Re-check fixed areas in the browser.
