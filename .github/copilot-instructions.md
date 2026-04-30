# Netball Coach — Copilot Instructions

This is a single-file mobile web app (`index.html`) used by a netball coach to plan training sessions. It uses the Anthropic API (Claude) to generate session plans and stores data in `localStorage`. All logic, styles, and markup live in one file.

When planning or implementing new features, adhere to the following rules.

---

## Mobile Web Rules

### Viewport & Layout
- Always include `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">` — prevents unwanted zoom
- Keep the `max-width: 480px; margin: 0 auto` body constraint — this is a phone-first app
- Use `env(safe-area-inset-*)` for iPhone notch/home bar clearance: `padding-top: max(env(safe-area-inset-top), 12px)`
- Avoid fixed pixel widths on interactive elements — use `width: 100%`, flex, or grid

### Touch Targets
- All tap targets must be at least **44×44px** (Apple HIG / WCAG 2.5.5)
- Keep `-webkit-tap-highlight-color: transparent` on `*` — already set, do not remove
- Never rely on hover states for core functionality — touch devices have no hover
- Space interactive elements so mis-taps are not possible

### Typography
- Minimum font size **14px**; prefer 15–16px for body text
- All new UI must respect the `--fs` CSS variable scale: use `calc(Npx * var(--fs))` for every `font-size`
- Line height of **1.5–1.7** for body/descriptive text
- Do not introduce fixed font sizes that bypass `--fs`

### Performance
- Keep everything in one HTML file — do not add build steps, bundlers, or frameworks
- Use `rel="preconnect"` for any new external font or API origins
- Avoid adding large third-party libraries; vanilla JS is preferred

### PWA / Home Screen
- Preserve the existing Apple PWA meta tags (`apple-mobile-web-app-capable`, etc.)
- Any new persistent data must use `localStorage` so the app works offline

### Accessibility & Contrast
- Maintain WCAG AA contrast: **4.5:1** for normal text, **3:1** for large text
- Every new UI element must have a `body.hc` (high-contrast) override using the existing `--c-*` variables
- All interactive elements need visible focus states
- Use semantic HTML: `<button>` for actions, not `<div>` or `<span>`

### Scrolling & Navigation
- Headers use `position: sticky; top: 0; z-index: 100` — keep this pattern
- No horizontal scrolling — all content must fit within the viewport width
- Tabs must remain visible and thumb-reachable at all times

### Forms & Input
- Input `font-size` must be **≥ 16px** rendered (i.e. `calc(16px * var(--fs))`) to prevent iOS auto-zoom
- Use appropriate `type` attributes (`password`, `number`, etc.) to trigger the correct keyboard
- Primary actions must be large buttons, not small inline links

### Security
- Never embed API keys in source — they are entered by the user and stored in `localStorage`
- All API calls must use HTTPS
- Always sanitise user input and AI-returned content before injecting into the DOM — use the existing `esc()` helper for all HTML interpolation
- Do not introduce `innerHTML` assignments without `esc()` wrapping untrusted values
