# Calm SaaS B

A brand and design system from Motifline Library v1: `brand-tokens/v1` tokens with a light and a dark mode, made with
vibegraph 0.7.0. Every text colour passes 4.5:1 and every border and the brand colour 3:1 in both modes
(`contrast.md`).

## Files

| File | What it is |
|---|---|
| `brand.tokens.json` | The source of truth (`brand-tokens/v1`). Everything else is generated from it. |
| `tokens.css` | CSS custom properties: shared values on `:root`, colours per mode on `:root[data-theme="light"]` and `:root[data-theme="dark"]` (light also applies when no `data-theme` is set). |
| `tailwind.css` | `tokens.css` followed by a Tailwind v4 `@theme inline` block, so one file gives you `bg-bg`, `text-fg`, `bg-brand`, `font-heading`, `rounded-md` and the rest. |
| `tokens.json` | The same properties as JSON, per mode (for code that reads tokens). |
| `contrast.md` | The contrast report for both modes. |
| `previews/` | Brand sheet (HTML + PNG), avatar, X header, LinkedIn banner and OG image, per mode. |

## Fonts (Google Fonts, open licences)

Heading **Fira Sans**, body **Source Sans 3**, mono **Fira Code**.

**Plain HTML:** put these in `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@400;500;600&family=Source+Sans+3:wght@400;600&family=Fira+Code:wght@400;500&display=swap">
```

**Next.js (`next/font/google`):** in `app/layout.tsx`:

```tsx
import { Fira_Sans, Source_Sans_3, Fira_Code } from "next/font/google";
import "./globals.css";

const firaSans = Fira_Sans({ subsets: ["latin"], weight: ["400", "500", "600"], variable: "--nf-fira-sans" });
const sourceSans3 = Source_Sans_3({ subsets: ["latin"], weight: ["400", "600"], variable: "--nf-source-sans-3" });
const firaCode = Fira_Code({ subsets: ["latin"], weight: ["400", "500"], variable: "--nf-fira-code" });

export default function RootLayout({ children }: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en" className={`${firaSans.variable} ${sourceSans3.variable} ${firaCode.variable}`}>
      <body className="bg-bg text-fg font-body">{children}</body>
    </html>
  );
}
```

and point the system's font properties at those variables, after the two imports in `globals.css`:

```css
:root {
  --ff-heading: var(--nf-fira-sans), sans-serif;
  --ff-body: var(--nf-source-sans-3), sans-serif;
  --ff-mono: var(--nf-fira-code), monospace;
}
```

## Use it

**Plain CSS:** include `tokens.css`, then use the properties: `background: var(--bg); color: var(--fg);`
Switch modes with `<html data-theme="dark">`. Modes switch on `<html>` only (the selectors are `:root`): a dark
section inside a light page isn't supported in v1.

**Tailwind v4:** put `tailwind.css` next to your global stylesheet and import it after Tailwind:

```css
@import "tailwindcss";
@import "./tailwind.css";
```

Then `<body class="bg-bg text-fg font-body">`, `<h1 class="font-heading">`, `<button class="bg-brand text-on-brand rounded-md">`.
For the strong fills use the mode roles directly: `bg-[var(--brand-strong)] text-[var(--on-strong)]`.

**Starting from create-next-app:** copy `tailwind.css` to `app/tailwind.css` and replace the whole of the starter's
`app/globals.css` with:

```css
@import "tailwindcss";
@import "./tailwind.css";
```

The starter's file has its own `body` rule (background, colour, Arial) and an `@theme` block that sets
`--font-mono`; both come after or outside Tailwind's layers and override the system's colours and fonts. Add the
`:root` font block above only if you use `next/font`.

## Paste into CLAUDE.md / AGENTS.md

```md
## Design system: Calm SaaS B
- Tokens: `brand.tokens.json` (brand-tokens/v1) is the source of truth; `tailwind.css` / `tokens.css` are generated from it. Don't edit the generated files and don't add colours, fonts or radii that aren't in the tokens.
- Colours: only the CSS properties (`--bg`, `--bg-2`, `--surface`, `--fg`, `--fg-2`, `--fg-3`, `--line`, `--brand`, `--on-brand`, `--brand-strong`, `--on-strong`, `--brand-tint`, `--success`, `--warning`, `--error` …) or their Tailwind classes. No hex values in components.
- Text on `--brand` uses `--on-brand`; text on `--brand-strong` uses `--on-strong`. Body text is `--fg`/`--fg-2`/`--fg-3` on `--bg`/`--bg-2`/`--surface`.
- Modes: light by default; dark with `data-theme="dark"` on `<html>`. Every screen must work in both.
- Type: headings `font-heading` (Fira Sans), body `font-body` (Source Sans 3), code `font-mono` (Fira Code), from Google Fonts.
```
