# Motion

In product UI, motion explains what changed and confirms what the user did. Anything else gets in the way of work.

## 1. Should it animate at all?

| How often it's seen | Decision |
|---|---|
| Hundreds of times a day, or triggered from the keyboard | No animation |
| Tens of times (hover, list navigation) | Minimal: colour, a 2px lift, a 1.02–1.03 image zoom |
| Occasionally (menus, modals, toasts, accordions) | Standard transition |
| Rarely (first run, a milestone) | Room for a little delight |

Every animation needs a reason: feedback, showing what changed, spatial continuity, or explaining how something works. "It looks cool" isn't enough for anything seen often.

## 2. Easing and duration

Use strong custom curves; the built-in keywords are weak.

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);      /* entering, responding */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);  /* moving on screen */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);   /* sheets and drawers */
```

- Entering or responding: ease-out. Moving on screen: ease-in-out. Colour and hover: ease. Constant motion (marquee, progress): linear.
- Never ease-in for UI; it feels late.

| Element | Duration |
|---|---|
| Button press | 100–160ms |
| Hover, tooltip | 125–200ms |
| Dropdown, popover | 150–250ms |
| Modal, drawer, sheet | 200–450ms |

Exits are faster than entrances.

## 3. The product motion layer

- **Frequent actions don't animate.** Command menu, keyboard shortcuts, tab switches, list navigation: instant.
- **Feedback is immediate:** buttons press to `scale(0.97)` on pointer-down; toggles and checkboxes change state at once with a short colour transition.
- **Overlays:** menus and popovers 150–200ms from their trigger; dialogs 200–250ms, centred; sheets and drawers with the drawer curve; exits faster than entrances.
- **Lists:** new items fade and slide in a few pixels; removed items collapse with opacity first, then height (or `grid-template-rows: 0fr` trick) so nothing jumps.
- **Layout changes** (expanding a panel, reordering) animate position with transform, not width or top.
- **Professional tools are crisp and fast; playful consumer apps can bounce a little.** Match the motion to the product's personality, and keep one set of easing and duration tokens.
- **Never block input** while something animates, and never animate a value the user needs to read (a changing number snaps, or counts with `tabular-nums` in under 300ms).
- Gate hover effects to real pointers: `@media (hover: hover) and (pointer: fine)`.

## 4. Craft details

- Never animate from `scale(0)`. Start at 0.95 with opacity 0.
- Popovers and menus scale from their trigger (`transform-origin` at the trigger). Modals stay centred.
- After the first tooltip opens, neighbouring tooltips open instantly with no delay.
- Use transitions, not keyframes, for anything that can be interrupted or retriggered.
- `@starting-style` animates elements in without JavaScript.
- `clip-path: inset()` reveals are smooth and cheap: image reveals, before/after sliders, hold-to-confirm buttons.
- A crossfade that looks like two objects swapping improves with a brief `filter: blur(2px)` during the change.
- Stagger groups by 30–80ms per item, not more, and never block interaction while it plays.
- Springs (`motion`, `bounce` 0.1–0.3) for drag and gestures; they keep velocity when interrupted.
- Respond on pointer-down, not on release. Drags track the pointer 1:1 and can be flicked (velocity decides, not only distance).

## 5. Performance

- Animate `transform` and `opacity`. Grow with `scale()`, move with `translate()`. Avoid animating width, height, top, left, margin or padding.
- Never `transition: all`; list the properties.
- CSS and the Web Animations API run off the main thread; JS-driven loops drop frames when the page is busy.
- Keep animated `blur()` under 20px. Add `will-change` only after seeing a problem, and remove it after.
- Anything that loops past 5 seconds next to other content gets a pause control.

## 6. Reduced motion

`prefers-reduced-motion: reduce` means fewer and gentler, not none. Keep opacity and colour changes; remove movement, parallax, zoom and autoplaying loops. Nothing may stay hidden because an animation didn't run.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; scroll-behavior: auto !important; }
}
```
