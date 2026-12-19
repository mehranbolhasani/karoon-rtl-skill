# Karoon tokens

The colors, spacing, radius, sizes, type and shadows of the Karoon Figma kit, as code. The names match the Figma variables, so a person or an AI agent can go from a Figma layer to the right CSS without guessing.

## Pick one

| You use | Add |
|---|---|
| Plain CSS, or any framework | `karoon-tokens.css` and `karoon-type.css` |
| Tailwind CSS v4 | `karoon-tailwind.css` (instead of `karoon-tokens.css`) and `karoon-type.css` |
| Style Dictionary, Tokens Studio or another token tool | `dtcg/*.tokens.json` (W3C design token format) |
| An AI agent that needs a lookup table | `tokens.json` (every token with its CSS name, value per mode and when to use it) |

Load the fonts too. All three are free on Google Fonts: Estedad (Persian), Noto Sans Arabic (Arabic) and Inter (English).

```html
<link href="https://fonts.googleapis.com/css2?family=Estedad:wght@400..700&family=Inter:wght@400..700&family=Noto+Sans+Arabic:wght@400..700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="karoon-tokens.css">
<link rel="stylesheet" href="karoon-type.css">
```

## Modes

The Figma file switches language and theme with variable modes. In code the same switches are attributes.

- **Language.** `<html lang="fa" dir="rtl">`, `lang="ar" dir="rtl"` or `lang="en" dir="ltr"`. The font follows `lang` (`--font-family-base`). Set `dir` yourself; CSS can't. Persian is the default.
- **Theme.** Light is the default. `data-theme="dark"` on `<html>` or on any element switches it and everything inside it to Dark. `data-theme="light"` switches a part back.
- **Breakpoints.** The `--layout-*` tokens follow Figma's Desktop, Tablet and Mobile modes: Tablet below 1024px, Mobile below 768px.

Language and theme also work on part of a page, for example an English card inside a Persian page.

## Names

Figma `color/text/secondary` is `var(--color-text-secondary)` in CSS. Every token follows the same rule: replace `/` with `-` and add `--`.

- **Use the semantic tokens** (`--color-*`, `--spacing-*`, `--radius-*`, `--size-*`, `--font-*`). The primitives (`--neutral-*`, `--brand-*` and the rest) are the raw palette behind them and don't switch with the theme.
- **Text styles** become classes: `.text-display-lg`, `.text-h1` to `.text-h5`, `.text-body-lg`, `.text-body-md`, `.text-body-sm`, `.text-label-lg`, `.text-label-md`, `.text-label-sm`, `.text-caption`, `.text-latin-body-sm`.
- **Shadows:** `--shadow-xs`, `--shadow-sm`, `--shadow-md`, `--shadow-lg`, `--shadow-xl` and `--focus-ring`.

### Tailwind

Utilities keep the Figma names after the Tailwind prefix:

`bg-bg-surface`, `text-text-secondary`, `border-border-default`, `bg-action-primary-bg`, `text-action-primary-text`, `p-lg`, `gap-sm`, `rounded-md`, `text-md` (size), `font-medium`, `shadow-md`, `font-base`.

Tailwind's default color palette is removed, so `bg-blue-500` and the like don't exist. That keeps an agent on Karoon's colors. In this file the primitives are `--color-neutral-500` and so on, so `bg-neutral-100` works when you really need one.

## RTL helpers in karoon-type.css

- Persian and Arabic get zero letter spacing, no italic and no uppercase.
- `.tabular-nums` lines up numbers in prices and tables.
- `.icon-directional` mirrors an arrow or chevron when its direction is RTL. Use it on directional icons only, never on a whole container.

Digits are not a token. Format numbers with `Intl.NumberFormat('fa-IR')`, `('ar-SA')` or `('en-GB')` so each language gets its own digits. Keep codes, IDs, emails and card numbers in Latin digits with `dir="ltr"` or `<bdi>`.

## Example

`example.html` is a checkout card in Persian, Arabic and English, Light and Dark, built only from these tokens. `example-preview.png` shows how it renders.
