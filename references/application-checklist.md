# Refero Style Application Checklist

## Before Editing

- Identify the app type: landing page, dashboard, editor, ecommerce, marketing site, game, or internal tool.
- Inspect existing design system files, Tailwind config, global CSS, component primitives, and icon library.
- Decide where tokens belong before touching component code.

## Token Mapping

- Map colors to semantic roles, not brand names only: `background`, `surface`, `text`, `muted`, `border`, `primary`, `accent`, `danger`.
- Preserve exact radius values when the reference makes them distinctive.
- Preserve typography relationships even when exact fonts are unavailable.
- Use the reference's spacing density, but adapt for the target content volume.

## Component Translation

- Buttons: match fill/outline/ghost hierarchy, radius, padding, font weight, icon treatment, and hover states.
- Cards: match whether separation comes from whitespace, borders, shadows, surface color, or image clipping.
- Inputs: match border/fill/radius/focus style and placeholder tone.
- Navigation: match height, alignment, link treatment, active states, and CTA placement.
- Data UI: keep tables and dashboards legible; do not sacrifice density for decorative reference patterns.

## Fidelity Checks

- The page should read as the chosen Refero style within three seconds: palette, type, shape, and spacing should all agree.
- The implementation should honor the page's do/don't rules.
- UI text must fit at mobile and desktop widths.
- Interactive states must remain visible and accessible.
- Contrast should be checked for primary text, secondary text, buttons, and focus states.

## Common Failure Modes

- Using the accent color everywhere instead of reserving it for the roles defined by the reference.
- Mixing radius systems, such as pill CTAs with arbitrary card radii.
- Adding shadows to a deliberately flat style, or removing shadows from a style that depends on elevation.
- Replacing a precise typographic system with generic bold headings.
- Turning an operational app into a marketing landing page because the reference is visually expressive.
