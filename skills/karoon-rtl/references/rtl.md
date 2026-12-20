# RTL rules

These rules win over visual preferences. They come from the RTL Guidelines in the Karoon Figma kit and the bugs fixed while building it.

## Direction and layout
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

## Icons
- **Mirror** icons that show direction or order: arrows, chevrons, back, forward, undo, redo, reply, send, list indent, sidebar toggle.
- **Keep** icons that show an object, media, time or a universal sign: play, pause, clock, check, plus, search, phone, download, logos, and anything with Latin letters.
- **Swappable icon slots keep your choice in both directions**, so pick the arrow yourself. Arrow-left means forward in RTL, arrow-right in LTR.
- **In code**, mirror the icon only: `[dir="rtl"] .icon-directional { transform: scaleX(-1) }`, or swap to the opposite icon.

## Numerals, dates and money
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

## Mixed-direction text
- **Isolate Latin inside RTL.** Latin words, brand names, emails, URLs, code and version numbers keep their own direction.
  - Code: wrap them in `<bdi>` or use `unicode-bidi: isolate`, so punctuation does not jump.
- **Signed numbers and changes** (`+12%`, `−3`) go in `<bdi dir="ltr">`. Otherwise the sign jumps to the far side and reads `12%+`.
- **A string that starts with a digit needs a right-to-left mark (U+200F) in front of it**, or the number jumps to the far end. Example: a date range like `‏۲۴ تا ۳۰ مهر`. Karoon's Locale strings already carry it. In code, keep the mark or set `dir="rtl"` on the element.
- **Latin runs inside RTL lines need a left-to-right mark (U+200E)** to hold their order. Examples: a masked card number `•••• ۴۴۱۷`, an order ID `#KR-10482`, digit groups in OTP or phone fields. Arabic-Indic digits are bidi-RTL by default and need this more often than Persian digits.
- **Inputs for email, URL, phone, IBAN and codes are `dir="ltr"` and start from the left in every locale.** Don't set `text-align: end` or `right` on them; the field box still lines up with the other fields.
- **Free-text inputs** (name, address, notes, search) keep the page direction, so in RTL they start from the right. Never put `dir="auto"` on an `<input>` or `<textarea>`: while it is empty it turns LTR and the caret and placeholder jump to the left.
- **User-typed content** (names, titles, search queries) goes in `<bdi>`, which picks its direction from its first strong letter. Put `dir="auto"` on an inline element, never on a table cell, a block or a form input.

## Script care (Persian and Arabic)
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

## Quick check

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
