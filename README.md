# Calm SaaS B: a free design system for your app

![Calm SaaS B brand sheet, light](calm-saas-b/previews/og-1200x630-light.png)

Calm SaaS B is one of the 24 brand and design systems in [Motifline Library v1](https://motifline.com/?utm_source=github&utm_medium=readme&utm_campaign=free-system),
given away free under the MIT licence. Quiet colour and soft corners, for tools people use all day. It has a light
and a dark mode, and every text colour passes 4.5:1 contrast in both (`calm-saas-b/contrast.md`).

Use it in your own product, change it, ship it in your source code. Hand the folder to your coding agent and it builds
your screens in this look instead of its defaults.

## What's in the folder

| File | What it is |
|---|---|
| `calm-saas-b/brand.tokens.json` | The source of truth, in the `brand-tokens/v1` format |
| `calm-saas-b/tokens.css` | CSS custom properties, per mode (`data-theme="light"` / `"dark"`) |
| `calm-saas-b/tailwind.css` | `tokens.css` plus a Tailwind v4 `@theme inline` block: one file to import |
| `calm-saas-b/tokens.json` | The same properties as JSON, per mode |
| `calm-saas-b/contrast.md` | The contrast report for both modes |
| `calm-saas-b/previews/` | Brand sheet, avatar, X header, LinkedIn banner and OG image, light and dark |
| `calm-saas-b/README.md` | The system's own README: fonts, Next.js setup and the full agent block |

## Try it on your product in five steps

1. **Copy the theme.** Put `calm-saas-b/tailwind.css` next to your global stylesheet (in a Next.js app,
   `app/tailwind.css`).
2. **Import it after Tailwind.** Your global stylesheet becomes:

   ```css
   @import "tailwindcss";
   @import "./tailwind.css";
   ```

   Not on Tailwind? Import `tokens.css` instead and use the properties: `background: var(--bg); color: var(--fg);`
3. **Load the fonts.** Fira Sans, Source Sans 3 and Fira Code, from Google Fonts. The `<link>` tags and a `next/font`
   snippet are in `calm-saas-b/README.md`.
4. **Tell your agent.** Paste this into `CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex, Cursor and others) at
   the root of your repo:

   ```md
   ## Design system: Calm SaaS B
   - Tokens: `brand.tokens.json` (brand-tokens/v1) is the source of truth; `tailwind.css` / `tokens.css` are generated from it. Don't edit the generated files and don't add colours, fonts or radii that aren't in the tokens.
   - Colours: only the CSS properties (`--bg`, `--bg-2`, `--surface`, `--fg`, `--fg-2`, `--fg-3`, `--line`, `--brand`, `--on-brand`, `--brand-strong`, `--on-strong`, `--brand-tint`, `--success`, `--warning`, `--error` …) or their Tailwind classes. No hex values in components.
   - Text on `--brand` uses `--on-brand`; text on `--brand-strong` uses `--on-strong`. Body text is `--fg`/`--fg-2`/`--fg-3` on `--bg`/`--bg-2`/`--surface`.
   - Modes: light by default; dark with `data-theme="dark"` on `<html>`. Every screen must work in both.
   - Type: headings `font-heading` (Fira Sans), body `font-body` (Source Sans 3), code `font-mono` (Fira Code), from Google Fonts.
   ```
5. **Ask for a restyle.** For example: "Restyle the dashboard with the design system in CLAUDE.md. Replace every
   hard-coded colour, font and radius with the system's tokens, and check both light and dark."

Dark mode is `<html data-theme="dark">`. Light is the default.

## Want a different look?

This is 1 of 24. The other 23 (two more Calm SaaS systems, and three each of editorial serif, dev tool, fintech,
warm consumer, playful creator, neo-brutalist and dark-first AI) are in [Motifline Library v1](https://motifline.com/?utm_source=github&utm_medium=readme&utm_campaign=free-system).
Every system has its own page at [motifline.com/systems](https://motifline.com/systems?utm_source=github&utm_medium=readme&utm_campaign=free-system).

If this saved you time, a star helps other builders find it.

## Licence

The files in this repository are MIT licensed (`LICENSE`). The fonts are Google Fonts under their own open licences
(SIL Open Font License or Apache 2.0) and are not part of this repository.

Made by SprintZero Studios, Chandigarh, India. Questions: hey@motifline.com
