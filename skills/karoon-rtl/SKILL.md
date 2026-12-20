---
name: karoon-rtl
description: Build or fix right-to-left interfaces in Persian and Arabic (and their English LTR versions) so they read correctly, in HTML, CSS, Tailwind, React or Figma. Use for any RTL screen, page or component, for Persian or Arabic UI text, digits and dates, and when working with the Karoon UI kit or its tokens.
---

# Karoon RTL

Rules for building Persian, Arabic and English interfaces that read as correct right-to-left UI, not a left-to-right screen with the words swapped. They come from Karoon, an RTL-first UI kit, and work with or without it. Karoon's design tokens are included in `assets/tokens/` as CSS, Tailwind v4 and JSON.

## Ground rules

1. **RTL correctness wins** over visual preferences.
2. **The user's brief wins** over this skill, and the product's own brand wins over Karoon's defaults.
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
2. **Build RTL first** with `references/rtl.md`, then style it with the tokens (`references/code.md`).
3. **Check** each locale with the Quick check at the end of `references/rtl.md`, in Light and Dark.
4. **Report** what you built, anything you could not verify, and copy that needs a native reviewer.

## Reference files

| File | Read it when |
|---|---|
| `references/rtl.md` | Always, before building anything RTL. Ends with the Quick check |
| `references/code.md` | Writing HTML, CSS or Tailwind with Karoon's tokens |
| `references/components.md` | Using the Karoon Free Figma kit, or rebuilding its components in code |
| `assets/tokens/README.md` | Token names, modes and Tailwind classes |

Karoon Free (Figma): https://www.figma.com/community/file/1698394041960849933/karoon-rtl-ui-kit-for-persian-arabic-and-english
Karoon Pro, with the full agent skill: https://www.karoon.pro
