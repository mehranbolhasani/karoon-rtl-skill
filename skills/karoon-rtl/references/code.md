# Working in code

Karoon's tokens ship as CSS custom properties, a Tailwind v4 theme and JSON in `assets/tokens/`. Their names match the Figma variables: `color/text/secondary` in Figma is `var(--color-text-secondary)` in CSS. Read `assets/tokens/README.md` for the full list of files and classes.

## Setup

Plain CSS or any framework:

```html
<!doctype html>
<html lang="fa" dir="rtl">
<head>
  <link href="https://fonts.googleapis.com/css2?family=Estedad:wght@400..700&family=Inter:wght@400..700&family=Noto+Sans+Arabic:wght@400..700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="karoon-tokens.css">
  <link rel="stylesheet" href="karoon-type.css">
</head>
<body style="background: var(--color-bg-canvas); color: var(--color-text-primary); font-family: var(--font-family-base)">
```

Tailwind v4: `@import "tailwindcss";` then `@import "./karoon-tailwind.css";` and `karoon-type.css`. Don't load `karoon-tokens.css` as well.

## Switches

- **Language:** `lang` and `dir` on `<html>`: `fa` + `rtl`, `ar` + `rtl`, `en` + `ltr`. The font switches with `lang`. Both can also go on part of a page.
- **Theme:** Light by default, `data-theme="dark"` on `<html>` or any element for Dark.
- **Breakpoints:** `--layout-*` follow Desktop, Tablet (under 1024px) and Mobile (under 768px).

## Rules

- **Tokens only.** Every color, space, radius, size, font size, line height and shadow comes from a token. Use the semantic tokens (`--color-bg-*`, `--color-text-*`, `--color-border-*`, `--color-action-*`, `--color-feedback-*`), not the primitives (`--neutral-*`, `--brand-*`).
- **Text styles as classes:** `.text-h1` to `.text-h5`, `.text-display-lg`, `.text-body-lg|md|sm`, `.text-label-lg|md|sm`, `.text-caption`. Don't set font size and line height separately.
- **Logical properties only:** `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `border-inline-start`, `text-align: start`, `border-start-start-radius`. Tailwind: `ms-* me-* ps-* pe-* start-* end-* text-start rounded-s-* border-s`. Flexbox and grid already follow `dir`, so `justify-content: flex-start` means the start side.
- **Directional icons** get `class="icon-directional"`, which mirrors them in RTL. Nothing else gets mirrored.
- **Numbers and dates through Intl:**

  ```js
  const locales = { fa: 'fa-IR', ar: 'ar-SA', en: 'en-GB' };
  const lang = document.documentElement.lang;
  new Intl.NumberFormat(locales[lang]).format(1250000);           // ۱٬۲۵۰٬۰۰۰ | ١٬٢٥٠٬٠٠٠ | 1,250,000
  new Intl.DateTimeFormat('fa-IR-u-ca-persian', { dateStyle: 'long' }).format(date); // Jalali
  new Intl.DateTimeFormat('ar-SA-u-ca-islamic', { dateStyle: 'long' }).format(date); // Hijri
  ```
  Persian currency after the number: `۱٬۲۵۰٬۰۰۰ تومان`. Amounts get `font-variant-numeric: tabular-nums` (`.tabular-nums`).
- **Isolation:** `<bdi>` around user content and Latin runs, `<bdi dir="ltr">` around `+12%`, order IDs and masked card numbers. Inputs for email, URL, phone, IBAN, OTP and codes get `dir="ltr"` and start from the left. Name, address and other free-text inputs keep the page direction (right in RTL); never `dir="auto"` on an input or textarea.
- **Persian and Arabic text:** `karoon-type.css` already sets letter spacing 0, no italic and no uppercase for `:lang(fa)` and `:lang(ar)`. Don't add `uppercase`, `italic`, `tracking-*` or `font-bold` to them.
- **Weights:** 400 body, 500 labels, buttons and small headings, 600 for display and large headings. No 700.
- **Components:** rebuild them from their Figma descriptions in `components.md`, with the same sizes (controls 32, 40, 48), states (hover, pressed, focus ring with `--focus-ring`, disabled, loading, error) and radius (`--radius-md` on controls, `--radius-lg` to `--radius-xl` on cards).
- **Motion:** transform and opacity only, 120 to 200 ms for feedback, honor `prefers-reduced-motion`. Things that slide in come from the start edge.

## Check

Render every page in `fa`, `ar` and `en`, at 1440, 1024, 768 and 390 wide, in Light and Dark, with keyboard focus visible. Take screenshots and look at them. Then run the Quick check at the end of `rtl.md`.
