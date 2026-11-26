# Quality floor

Build to this without announcing it. Each item is checked on the built page, not assumed.

## Structure and accessibility (WCAG 2.2 AA)

- `<html lang>`, a `<title>`, a meta description, one `<h1>`, headings in order without skipped levels, landmarks (`header`, `nav`, `main`, `footer`).
- A skip link as the first focusable element.
- `<button>` for actions, `<a href>` for navigation. No clickable `div`s.
- Icon-only buttons have `aria-label`; decorative icons have `aria-hidden="true"`.
- Every image has `alt` (empty `alt=""` when decorative).
- Visible focus on everything interactive with `:focus-visible`; never `outline: none` without a replacement. Focus is never hidden under a sticky header.
- Contrast: text ≥ 4.5:1, large text ≥ 3:1, borders, icons and focus rings ≥ 3:1. Information never carried by colour alone.
- Tap targets 44×44px on touch (24×24 minimum anywhere), 8px apart.
- Works at 200% zoom and in Windows High Contrast. Never disable zoom.
- Async messages (form errors, toasts) in an `aria-live="polite"` region.
- Gestures (drag, swipe) have a click or keyboard alternative.
- Media: captions for video with speech; autoplaying video is muted, has controls or a pause, and stops under reduced motion.

## Forms

- Visible `<label>` for every field (placeholders aren't labels). Labels clickable.
- Correct `type`, `inputmode`, `autocomplete` and `name`. Never block paste.
- Errors inline under their field, saying how to fix it; focus moves to the first error on submit.
- The submit button stays enabled until the request starts, then shows progress. A success message only after a real send.
- Spellcheck off for emails and codes. Warn before leaving with unsaved changes.

## Content resilience

- Long words, URLs and emails wrap (`overflow-wrap: anywhere`); flex children that hold text get `min-width: 0`.
- Empty, loading and error states exist wherever data appears.
- Dates and numbers through `Intl.DateTimeFormat` / `Intl.NumberFormat`; plurals through `Intl.PluralRules`.
- Brand names and code get `translate="no"`.

## App specifics

- Inputs with `value` have `onChange`; use `defaultValue` when uncontrolled. Controlled inputs stay cheap per keystroke.
- Guard dates and random values against server/client hydration mismatch; `suppressHydrationWarning` only where truly needed.
- No layout reads (`getBoundingClientRect`, `offsetHeight`) during render; batch reads before writes.
- Filters, tabs, pagination and open panels live in the URL so links and the back button work.
- Native `<select>` gets explicit `background-color` and `color` (Windows dark mode).
- `overscroll-behavior: contain` in modals, drawers and sheets.

## Head and sharing

- `viewport` meta, favicon (SVG plus PNG), `theme-color`, Open Graph and Twitter tags with a 1200×630 share image, a canonical URL when the domain is known.
- `color-scheme` set to match the page.

## Performance

| Target | Value |
|---|---|
| LCP | under 2.5s on mobile |
| CLS | under 0.1 |
| INP | under 200ms |

- Images: AVIF or WebP with `srcset`/`sizes`, explicit `width` and `height` (or `aspect-ratio`), `loading="lazy"` below the fold, `fetchpriority="high"` on the main above-the-fold image only.
- Fonts: WOFF2, the critical one or two preloaded, `font-display: swap` with a matched fallback.
- No render-blocking third-party scripts in `<head>`; defer or load on interaction. `preconnect` to required origins.
- Video instead of GIF (`autoplay muted loop playsinline`, with a poster).
- Lists over ~50 items: paginate or virtualise; `content-visibility: auto` for long pages.
- Animation cost as in `motion.md` §5.Four WebGL contexts at most, each with a still fallback.

## Trust and privacy

- Contacts use `example.com` until the client supplies real ones; real phone numbers, house numbers and company registration numbers are the client's to add.
- Stand-in photos are listed and credited. No third-party logo redrawn or misused.
- No tracking scripts added without being asked.
