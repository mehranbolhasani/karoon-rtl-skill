# Karoon RTL

Rules for building Persian, Arabic and English interfaces that read as correct right-to-left UI, not a left-to-right screen with the words swapped. They come from Karoon, an RTL-first UI kit, and work with or without it. Karoon's design tokens are in the `tokens/` folder of this repository as CSS, Tailwind v4 and JSON.

## Ground rules

1. **RTL correctness wins** over visual preferences.
2. **The user's brief wins** over this guide, and the product's own brand wins over Karoon's defaults.
3. **Check by looking.** Render or screenshot every screen in every locale it ships in before you call it done.

## The ten rules agents break most

1. **Set language and direction on the root.** `<html lang="fa" dir="rtl">`, `lang="ar" dir="rtl"` or `lang="en" dir="ltr"`. In Karoon's Figma kit, set the frame's Locale mode (Persian, Arabic, English); components follow it.
2. **Think start and end, never left and right.** CSS logical properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`), Tailwind `ms-* me-* ps-* pe-* start-* end-* text-start`. A `left`, `right`, `ml-*`, `mr-*` or `text-left` is a bug.
3. **Mirror the whole layout, not the text.** Sidebar and logo on the start side (right in RTL), primary action first from the start edge, back arrow pointing right in RTL. Never `transform: scaleX(-1)` a container. English is built LTR, not flipped.
4. **Mirror only directional icons:** arrows, chevrons, back, forward, undo, redo, reply, send. Keep play, clock, check, search, phone, download and logos as they are.
5. **One digit set per screen, matched to the locale:** Persian ۰۱۲۳۴۵۶۷۸۹, Arabic ٠١٢٣٤٥٦٧٨٩, English 0123456789. They differ in 4, 5 and 6, so never reuse one for the other. Format with `Intl.NumberFormat('fa-IR' | 'ar-SA' | 'en-GB')`, never by hand. Codes, IDs, card numbers and OTPs stay Latin in every locale.
6. **Isolate Latin and numbers inside RTL text.** `<bdi>` for user content and Latin runs, `<bdi dir="ltr">` for `+12%` and `#KR-10482`, `dir="ltr"` on email, URL, phone, IBAN and code inputs, which start from the left. Name and other free-text inputs keep the page direction (right in RTL); never `dir="auto"` on an input.
7. **Persian and Arabic type:** letter spacing 0, no italic, no uppercase, no fake bold, line height about 1.75 for body text. Use a family drawn for the script: Karoon uses Estedad for Persian, Noto Sans Arabic for Arabic and Inter for English.
8. **Script spelling:** Arabic punctuation `، ؛ ؟`, Persian `ی` and `ک` (not Arabic `ي` `ك`), half-spaces (ZWNJ) in Persian compounds like `می‌شود`. Arabic written by a model gets flagged for a native speaker's review.
9. **Calendars and money follow the locale:** Jalali for Persian (`fa-IR-u-ca-persian`), Hijri or the market's civil calendar for Arabic, Gregorian for English. Persian currency goes after the number: `۱٬۲۵۰٬۰۰۰ تومان`.
10. **Keep it plain:** no gradients, glows or glass; no emoji as icons; no greeting headlines, exclamation marks or invented numbers; one accent color used rarely.

## How to work

1. **Look first.** Screenshot what exists.
2. **Build RTL first** with the RTL rules below, then style it with the tokens (see In code).
3. **Check** each locale with the Quick check below, in Light and Dark.
4. **Report** what you built, anything you could not verify, and copy that needs a native reviewer.

## RTL rules

These rules win over visual preferences. They come from the RTL Guidelines in the Karoon Figma kit and the bugs fixed while building it.

### Direction and layout
- **Think in start and end, never left and right.**
  - Code: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`, `border-start-start-radius`.
  - Tailwind: `ms-*`, `me-*`, `ps-*`, `pe-*`, `start-*`, `end-*`, `text-start`, `rounded-s-*`.
  - A hard `left`, `right`, `ml-*`, `mr-*` or `text-left` is a bug waiting for the other direction.
- **Set language and direction on the root:** `<html lang="fa" dir="rtl">`, `lang="ar"`, or `lang="en" dir="ltr"`. Without them the browser picks the wrong alignment, fallback fonts and line-end punctuation.
- **The whole screen mirrors:**
  - the sidebar sits on the right in RTL and on the left in LTR
  - the logo sits at the top start
  - the primary action of a pair comes first from the start edge
  - the back arrow points to the start edge's opposite (right in RTL)
- **Mirror order:** navigation, steps, tabs, table columns, breadcrumbs and form columns. Progress bars, sliders and steppers fill from the start edge. A vertical stepper keeps its top-to-bottom order.
- **Never flip a whole container with `scaleX(-1)`.** It mirrors the text too.
- **English is built LTR, not flipped.** In Figma, every Karoon component has a `Direction` variant (RTL default, LTR for English), bound to the `locale/dir` variable so it switches with the Locale mode.

### Icons
- **Mirror** icons that show direction or order: arrows, chevrons, back, forward, undo, redo, reply, send, list indent, sidebar toggle.
- **Keep** icons that show an object, media, time or a universal sign: play, pause, clock, check, plus, search, phone, download, logos, and anything with Latin letters.
- **Swappable icon slots keep your choice in both directions**, so pick the arrow yourself. Arrow-left means forward in RTL, arrow-right in LTR.
- **In code**, mirror the icon only: `[dir="rtl"] .icon-directional { transform: scaleX(-1) }`, or swap to the opposite icon.

### Numerals, dates and money
- **One digit set per screen, matched to the locale:**
  - Persian digits (۰۱۲۳۴۵۶۷۸۹) for Persian
  - Arabic-Indic digits (٠١٢٣٤٥٦٧٨٩) for Arabic
  - Latin digits for English
  - Latin digits for codes, IDs, OTP fields, IBANs, card numbers and order numbers in every locale

  Persian and Arabic digits differ in 4, 5 and 6, so never reuse one set for the other.
- **Format with the locale, never by hand:**
  - Persian: `Intl.NumberFormat('fa-IR')` groups with the Persian separator `٬`. Pick one thousands separator per locale and keep it on every screen.
  - Arabic: `Intl.NumberFormat('ar-SA')`.
  - English: `Intl.NumberFormat('en')`.
- **Currency follows the locale's order.** Persian puts it after the number (`۱٬۲۳۴٬۵۶۷ تومان`). Use one format per screen: if one figure is `€48,210`, the next is not `€124,860.40`.
- **Calendars follow the locale:** Jalali for Persian, Hijri (or the market's civil calendar) for Arabic, Gregorian for English. Week start follows the locale too: Saturday for Persian, Sunday or Saturday for Arabic, Monday for English.
- **Figures align.** Use `tabular-nums` (tabular figures). A column of amounts aligns to its end edge, which is the left edge in RTL.

### Mixed-direction text
- **Isolate Latin inside RTL.** Latin words, brand names, emails, URLs, code and version numbers keep their own direction.
  - Code: wrap them in `<bdi>` or use `unicode-bidi: isolate`, so punctuation does not jump.
- **Signed numbers and changes** (`+12%`, `−3`) go in `<bdi dir="ltr">`. Otherwise the sign jumps to the far side and reads `12%+`.
- **A string that starts with a digit needs a right-to-left mark (U+200F) in front of it**, or the number jumps to the far end. Example: a date range like `‏۲۴ تا ۳۰ مهر`. Karoon's Locale strings already carry it. In code, keep the mark or set `dir="rtl"` on the element.
- **Latin runs inside RTL lines need a left-to-right mark (U+200E)** to hold their order. Examples: a masked card number `•••• ۴۴۱۷`, an order ID `#KR-10482`, digit groups in OTP or phone fields. Arabic-Indic digits are bidi-RTL by default and need this more often than Persian digits.
- **Inputs for email, URL, phone, IBAN and codes are `dir="ltr"` and start from the left in every locale.** Don't set `text-align: end` or `right` on them; the field box still lines up with the other fields.
- **Free-text inputs** (name, address, notes, search) keep the page direction, so in RTL they start from the right. Never put `dir="auto"` on an `<input>` or `<textarea>`: while it is empty it turns LTR and the caret and placeholder jump to the left.
- **User-typed content** (names, titles, search queries) goes in `<bdi>`, which picks its direction from its first strong letter. Put `dir="auto"` on an inline element, never on a table cell, a block or a form input.

### Script care (Persian and Arabic)
- **Letter spacing is always 0,** at every size, display headlines included. Tracking pulls joined letters apart.
- **No uppercase, no italic, no fake bold.** These scripts have no capitals and no italic, and a slanted or synthetic-bold glyph reads as broken. Emphasis comes from weight, size and color.
- **Use a family drawn for the script, with real weights.** Karoon uses:
  - Estedad (Estedad-VF) for Persian
  - Noto Sans Arabic for Arabic
  - Inter for English

  Never let a Latin family fall back to a system Arabic font. Cairo or Tajawal on everything, chosen by nobody, is the Arabic version of default Inter.
- **Size and line height:**
  - Persian and Arabic look smaller than Latin at the same size, so body text is 15 to 17 and captions no smaller than 12 to 13.
  - Dots and vowel marks need room: body line height around 1.75 (Karoon body 16/28), headings 1.3 to 1.45. The tight 1.0 to 1.1 of Latin heroes clips marks.
- **No justified short text, no tatweel (ـ) to stretch words.** Align to the start.
- **Punctuation:** use the Arabic comma `،`, semicolon `؛` and question mark `؟`.
  - No space before punctuation, one space after.
  - Pick one quote style (`«»`) and keep it.
- **Persian spelling:**
  - Use the half-space (ZWNJ, U+200C) in compounds: `می‌شود`, `جست‌وجو`, `کتاب‌ها`.
  - Write the ezafe after `ه` as `هٔ` where the kit already does (`نسخهٔ`).
  - Use Persian `ی` and `ک`, not Arabic `ي` and `ك`.
- **Arabic register:** Modern Standard Arabic in one register for the whole product, never translated English word order. Arabic copy written by a model gets a native speaker's review before release.

### Quick check

Look at a screenshot of each locale and check for these:

- Persian or Arabic aligned left. A missing `dir` or `lang`.
- A sidebar, logo or back arrow on the wrong side for the locale.
- `ml-*`, `mr-*`, `left-*`, `text-left`. In Figma, frames aligned Left or Right instead of following Direction.
- Chevrons and arrows pointing the LTR way in RTL. Media icons flipped.
- Progress filling from the wrong edge. A vertical stepper reversed.
- Letter spacing, uppercase, italic or fake bold on Persian or Arabic.
- Mixed digit sets on one screen, or Latin digits where the locale's digits belong.
- A sign or number jumping to the far end (`12%+`). Punctuation pushed to the wrong side by a Latin word.
- Clipped dots and vowel marks from tight line height.
- Latin punctuation (`,` `?` `;`) in Persian or Arabic. Arabic `ي` and `ك` in Persian. Missing half-spaces.
- Hardcoded Persian strings showing in the English or Arabic mode.
- English built by flipping the RTL layout.

## In code

Karoon's tokens ship as CSS custom properties, a Tailwind v4 theme and JSON in `tokens/`. Their names match the Figma variables: `color/text/secondary` in Figma is `var(--color-text-secondary)` in CSS. Read `tokens/README.md` for the full list of files and classes.

### Setup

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

### Switches

- **Language:** `lang` and `dir` on `<html>`: `fa` + `rtl`, `ar` + `rtl`, `en` + `ltr`. The font switches with `lang`. Both can also go on part of a page.
- **Theme:** Light by default, `data-theme="dark"` on `<html>` or any element for Dark.
- **Breakpoints:** `--layout-*` follow Desktop, Tablet (under 1024px) and Mobile (under 768px).

### Rules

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
- **Components:** rebuild them from their Figma descriptions (see Karoon Free components), with the same sizes (controls 32, 40, 48), states (hover, pressed, focus ring with `--focus-ring`, disabled, loading, error) and radius (`--radius-md` on controls, `--radius-lg` to `--radius-xl` on cards).
- **Motion:** transform and opacity only, 120 to 200 ms for feedback, honor `prefers-reduced-motion`. Things that slide in come from the start edge.

### Check

Render every page in `fa`, `ar` and `en`, at 1440, 1024, 768 and 390 wide, in Light and Dark, with keyboard focus visible. Take screenshots and look at them. Then run the Quick check.

## Karoon Free components

These are the components in [Karoon Free](https://www.figma.com/community/file/1698394041960849933/karoon-rtl-ui-kit-for-persian-arabic-and-english), the free Figma kit. Each has a `Direction` property (RTL or LTR) bound to the `locale/dir` variable, so it switches with the frame's Locale mode (Persian, Arabic, English). In code, rebuild them from these notes and the tokens, with the same sizes and states.

| Component | Use it for | Key properties |
|---|---|---|
| **Button** | Every action. For a forward arrow, use arrow-left in RTL and arrow-right in LTR | Type: Primary, Secondary, Tertiary, Ghost, Destructive. Size: sm 32, md 40, lg 48. State: Default, Hover, Pressed, Focus, Disabled, Loading. Start and end icon |
| **Input** | Single-line text | Size: sm, md, lg. State: Default, Hover, Focus, Filled, Error, Disabled, Read-only. Text Direction: Auto, or LTR for emails, URLs and codes |
| **Textarea** | Multi-line text | Same as Input, sizes md and lg |
| **Select** | Pick one from a short list | Open list |
| **Checkbox** | Multiple choice, terms. Box on the start edge | Unchecked, Checked, Indeterminate. Error state |
| **Radio** | One choice from a few. Circle on the start edge | Checked. Error state |
| **Switch** | An on/off setting that applies at once | Checked. Size: sm, md, lg |
| **Alert** | Inline feedback | Type: Info, Success, Warning, Danger. Icon, title, description, action, close |
| **Badge** | A status or category, one meaning each | Color: Neutral, Brand, Success, Warning, Danger, Info. Style: Soft, Solid, Outline |
| **Tooltip** | Short helper text on hover or focus | Placement: Top, Bottom |
| **Card** | Grouped content | Style: Outlined, Elevated, Filled. Header, image, footer |
| **Modal** | A focused task above the page | Size: sm, md, lg. Type: Default, Destructive |
| **Dropdown** | Menus | Items, groups, dividers |
| **Tabs** | Sections of one page. Read from the start edge | Size: sm, md |
| **Breadcrumb** | Path to the current page. Chevron-left divider in RTL | Up to 6 items |
| **Pagination** | Paged lists | Position: Start, Middle, End |
| **Avatar** | People and entities | Size: xs to lg. Circle or Rounded. Image, Initial, Icon. Status dot |

Icons are the full Lucide set.

**Templates** in Persian, Arabic and English, Light and Dark: Sign in, Sign up, Forgot password, Account settings, Delete account, Dashboard, Header navigation, News hero, Chat, Contact.

### Karoon Pro

[Karoon Pro](https://www.karoon.pro) adds 17 more components (Table, Date Picker with Jalali, Hijri and Gregorian calendars, Currency Input with amount in words, Phone Input, OTP Input, Number Input, Combobox, Drawer, Sidebar, Top Bar, Stepper and more), 41 more template screens (checkout, orders, invoices, wallet, booking, CRM, onboarding, billing) and the full agent skill with the Figma workflow, craft and copy rules and the audit.

---

Karoon Free (Figma): https://www.figma.com/community/file/1698394041960849933/karoon-rtl-ui-kit-for-persian-arabic-and-english
Karoon Pro, with the full agent skill: https://www.karoon.pro
