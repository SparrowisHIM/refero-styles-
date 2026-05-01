---
name: refero-styles
description: Use public Refero Styles pages as frontend design references. Trigger when the user provides a styles.refero.design URL, asks to build or restyle UI from Refero DESIGN.md, Tailwind v4, CSS variables, design tokens, color/type/spacing guidance, or wants public Refero style transfer without the Refero MCP.
---

# Refero Styles

Use public Refero Styles pages to extract design taste from real product references and translate it into production UI. This skill uses only public `styles.refero.design` pages; it does not assume Refero MCP access.

## When To Use

- The user provides a `https://styles.refero.design/style/...` URL.
- The user asks for a UI in the style of a Refero page, brand, mood, palette, or `DESIGN.md`.
- The user asks to apply Refero tokens, Tailwind v4 output, CSS variables, or component rules.
- The user wants a reusable design direction before building a frontend.

## Core Workflow

1. Open the public Refero style page. If the user names a brand but gives no URL, search the public web for `site:styles.refero.design/style/ <brand> Refero Styles`.
2. Extract the visible `DESIGN.md` content and page sections: theme, color palette, typography, spacing, radius, elevation, layout, components, imagery, do/don't rules, and agent prompt guide.
3. Inspect the target app stack and existing styling conventions before editing.
4. Convert the reference into local tokens using the app's existing system first: CSS variables, Tailwind config, theme object, component classes, or design constants.
5. Apply the style as design direction, not a blind clone. Preserve the product's information architecture, accessibility, and domain needs.
6. Verify the result against the Refero do/don't rules and the app's responsive breakpoints.

## Public Page Outputs

Refero style pages commonly expose:

- `Preview`
- `DESIGN.md`
- `Tailwind v4`
- `CSS Variables`
- `Design Tokens`

Use the most implementation-ready output for the project. Prefer `CSS Variables` for plain CSS or CSS module projects, `Tailwind v4` for Tailwind projects, and `DESIGN.md` when translating into a custom component system.

## References

- Read `references/public-extraction.md` when gathering a style page or when the page content is partial.
- Read `references/application-checklist.md` before or after implementation to keep the transfer faithful and usable.

## Guardrails

- Do not claim MCP/private Refero access unless an MCP server is actually configured in the session.
- Do not overfit decorative landing-page patterns onto dashboards, tools, or forms. Operational UI should stay dense, scannable, and task-focused.
- Do not copy proprietary brand assets, logos, or text content unless the user owns or supplied them. Use style principles and tokens.
- Do not introduce inaccessible contrast, tiny hit targets, motion-heavy effects, or font dependencies that the app cannot load.
- If exact custom fonts are unavailable, choose the closest local or web-safe fallback and keep the reference's weight, spacing, and hierarchy.
