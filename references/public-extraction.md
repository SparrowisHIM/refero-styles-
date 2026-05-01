# Public Refero Extraction

## Finding A Style

- If given a style URL, open it directly.
- If given a brand name, search: `site:styles.refero.design/style/ <brand> Refero Styles`.
- If multiple matches exist, prefer exact brand matches and ask only when ambiguity affects the design direction.

## What To Capture

Capture these in compact notes before coding:

- Style name, source brand, theme, and one-sentence mood.
- Core palette: primary text, secondary text, page background, surfaces, borders, accents, CTA colors.
- Typography: font families, fallbacks, weight range, display/body sizes, line height, letter spacing.
- Shape and spacing: max width, section gap, card padding, element gap, border radius by component type.
- Elevation: explicit shadows, shadow-as-border rules, flatness rules, surface layering.
- Components: navigation, primary CTA, secondary/ghost buttons, cards, inputs, badges, tables, footers.
- Imagery: photo/product/abstract usage, icon style, screenshot framing, density.
- Do/don't rules: treat these as hard constraints unless the product need conflicts.
- Agent prompt guide or quick color reference when visible.

## Handling Partial Visibility

Search snippets often expose only part of the page. If a section is missing:

- Open the style page itself and inspect around `Copy.md`, `Tokens`, `Components`, `Do`, and `Don't`.
- Use visible page sections over search snippets when they differ.
- If the requested output button content is not directly accessible, reconstruct from visible tokens and explain the limitation briefly.

## Translating Outputs

- `DESIGN.md`: best for design direction, component behavior, and do/don't constraints.
- `CSS Variables`: best for apps using global CSS, CSS modules, or design-token files.
- `Tailwind v4`: best for Tailwind projects; adapt to the repo's Tailwind version instead of forcing v4.
- `Design Tokens`: best when the app has a token pipeline or central theme object.

Keep a local `DESIGN.md` in the project only when the user wants the style to become canonical for that project.
