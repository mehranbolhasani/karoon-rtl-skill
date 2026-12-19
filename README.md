# Karoon RTL: an agent skill for Persian and Arabic UI

AI coding agents build right-to-left screens badly. They align Persian to the left, put the sidebar on the wrong side, mix Persian and Arabic digits, point arrows the wrong way, add letter spacing to Arabic, and write prices by hand. Karoon RTL is a skill that teaches Claude, Cursor, Codex and other agents to get it right, plus design tokens they can build with.

It comes from [Karoon](https://www.karoon.pro), an RTL-first UI kit for Persian, Arabic and English.

![A checkout card built with Karoon tokens in Persian, Arabic and English, light and dark](tokens/example-preview.png)

## What agents learn

- **Direction:** `lang` and `dir` on the root, logical properties instead of left and right, a mirrored layout with English built LTR (not flipped).
- **Icons:** mirror arrows and chevrons, keep media, time and object icons as they are.
- **Digits and dates:** Persian ۰۱۲۳۴۵۶۷۸۹ and Arabic ٠١٢٣٤٥٦٧٨٩ kept apart, numbers and dates through `Intl` with Jalali and Hijri calendars, codes and IDs in Latin.
- **Mixed text:** `<bdi>`, direction marks and LTR inputs for emails, phones and codes.
- **Script care:** no letter spacing, italic or uppercase on Persian and Arabic, tall line heights, Arabic punctuation, Persian ی and ک and half-spaces.
- **Tokens:** colors, spacing, radius, sizes, type and shadows as CSS custom properties, a Tailwind v4 theme and JSON, with Light and Dark and per-language fonts.

A quick check at the end lists the RTL mistakes to look for in a screenshot.

## Install

**Claude Code:** copy `skills/karoon-rtl` into `.claude/skills/` in your project, or into `~/.claude/skills/` for every project.

```sh
git clone https://github.com/mehranbolhasani/karoon-rtl-skill
cp -r karoon-rtl-skill/skills/karoon-rtl ~/.claude/skills/
```

**Claude apps:** download `karoon-rtl-skill.zip` from the [latest release](../../releases/latest) and upload it as a skill in Claude's settings ([how](https://support.claude.com/en/articles/12512180-use-skills-in-claude)).

**Cursor:** copy `cursor/karoon-rtl.mdc` to `.cursor/rules/` in your project.

**Codex, Copilot, Windsurf and others:** copy `AGENTS.md` to the root of your project, or paste it into the one you have.

**Tokens:** copy the files you need from `tokens/` and follow [tokens/README.md](tokens/README.md). They work without the skill too.

## Try it

> Build a Persian checkout page for an online coffee shop, with prices in toman. Then make Arabic and English versions.

The Persian and Arabic pages should read from the right, use their own digits, mirror the arrows and keep the email field left to right. The English page should be a proper LTR layout.

## Karoon Free and Pro

- **[Karoon Free](https://www.figma.com/community/file/1698394041960849933/karoon-rtl-ui-kit-for-persian-arabic-and-english)** is the free Figma kit these rules and tokens come from: 17 components and 10 templates in Persian, Arabic and English, Light and Dark.
- **[Karoon Pro](https://www.karoon.pro)** adds 17 more components (Table, Date Picker with Jalali and Hijri calendars, Currency, Phone and OTP inputs and more), 41 more template screens, and the full agent skill: the Figma workflow through Figma's MCP server, a component and template catalogue, craft and copy rules, and a full audit.

## License

MIT, see [LICENSE](LICENSE). Some rules adapt ideas from other open guides; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Made by Mehran Bolhasani, [interfacelogic Studio](https://www.karoon.pro).
