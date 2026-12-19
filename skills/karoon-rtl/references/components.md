# Components and templates (Karoon Free)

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

## Karoon Pro

[Karoon Pro](https://www.karoon.pro) adds 17 more components (Table, Date Picker with Jalali, Hijri and Gregorian calendars, Currency Input with amount in words, Phone Input, OTP Input, Number Input, Combobox, Drawer, Sidebar, Top Bar, Stepper and more), 41 more template screens (checkout, orders, invoices, wallet, booking, CRM, onboarding, billing) and the full agent skill with the Figma workflow, craft and copy rules and the audit.
