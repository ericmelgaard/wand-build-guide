# Moving the apps onto the guide

`GUIDE.md` was approved by Eric on 2026-12-23. This folder goes away when every app uses it.

| App | Uses the guide | Screens updated |
|---|---|---|
| `OpHub_Playground` (first) | Yes, 2026-12-23 | Yes |
| `ophub_beta` | Yes, 2026-12-23. Copied from the playground | Yes. Move up and Move down come with its label page |
| `studio_beta` | Yes, 2026-12-23 | Yes |
| `Studio_Playground` | Not yet | Not yet |
| `device-management` | When its web app starts | |

Eric okays each app before it changes. For each one:
1. Add a synced copy of `GUIDE.md`, with a check that fails when the copy is edited or falls behind.
2. Cut the app's `CLAUDE.md` down to its own rules: [ophub-rules.md](ophub-rules.md) or
   [studio-rules.md](studio-rules.md), plus its project notes.
3. Update its screens from the list below.

**Button colors (Decision 8, 2026-12-25):** to do in `OpHub_Playground`, then `ophub_beta`, then
`studio_beta`. Add `action: '#1f78b8'` and `'action-dark': '#1b6ca6'` under `brand` in
`tailwind.config.js`, and the `open` variant to `Button`.

## What the screens need

Measured from the colors in the apps' own guides and the OpHub playground's code. This isn't a full
audit.

| What | Result | Needs |
|---|---|---|
| Links in `sky-600` on white | 4.10:1 | 4.5:1; `sky-700` gives 5.93:1 |
| Focus ring `sky-500` on white | 2.77:1 | 3:1; `sky-600` gives 4.10:1 |
| Main buttons, every app | White on brand blue, 2.55:1; then navy on brand blue, 5.24:1 | White on `#1F78B8`, 4.73:1 (see Decision 8) |
| Delete buttons, white on `red-500` | 3.76:1 | 4.5:1; `red-600` gives 4.83:1 |
| Info buttons in Studio, white on `sky-500` | 2.77:1 | 4.5:1; use the main button's colors |
| OpHub button height | 40 px playground, 36 px beta | 48 px (`h-12`) |
| Save on settings pages | OpHub: in the header. Studio: its own Discard and Save | The Save button in a bottom bar |
| Breakfast in Studio | Amber | Coffee |
| Reordering items on a label page | I found only dragging | Move up and Move down as well |

## Decisions

| # | Question | Before | Decided |
|---|---|---|---|
| 1 | Brand blue | OpHub `#00ADEF`, Studio `#00ADF0` | **Settled (Eric, 2026-12-23):** `#00ADEF`, from the WAND stylesheet |
| 2 | Brand navy | OpHub `#002F5E`, Studio `#002E5E` | **Settled:** `#002F5E`, same reason |
| 3 | Breakfast color | OpHub coffee, Studio amber | **Settled:** coffee; amber reads as a warning |
| 4 | Main button text | White on brand blue: 2.55:1, WCAG AA needs 4.5:1 | **Settled (Eric, 2026-12-23):** navy on brand blue, 5.24:1. Replaced by 8 |
| 5 | Button height | 40 px in the OpHub playground, 36 px in both betas | **Tablet sizes are OpHub only (Eric, 2026-12-23).** **Settled:** OpHub's main buttons and touch targets are 48 px; Studio and admin stay at 36 px |
| 6 | Saving several changes | OpHub: Save button with a menu. Studio: a bar at the bottom with Discard and Save | **Settled (Eric, 2026-12-23):** on settings pages, OpHub's button inside Studio's bar. Labels and products keep it in the header |
| 7 | Date filters | OpHub: this week's seven days. Studio: any date or range | Each app keeps its own |
| 8 | Button colors | Navy on brand blue for every main button: readable, but drab | **Settled (Eric, 2026-12-25):** filled `#1F78B8` with white text saves or finishes; a brand blue outline opens or starts something. Save stays filled in dark mode |

## The split

| Section | Goes to |
|---|---|
| Rules for AI, stack, components, color, shape, icons, motion | Shared |
| App frame, layers, location navigation | Shared |
| Filters, bookmark nav, compact rows, item sheet, last opened | Shared |
| Saving changes, one save bar (from Studio) | Shared |
| Cut-off text, IDs with a copy button, weeks and days, writing | Shared |
| Daypart colors, location level icons | Shared |
| Big lists open on a summary | OpHub: about Products, and still marked pending approval |
| User guide | OpHub for now; could be shared when Studio has one |
| Editing a product, products and variants | OpHub. Studio will need parts of it once it has products |
| Site settings, retail labels, adding to several labels, grid card, label edits | OpHub |
| Tablet and touch sizes | OpHub |
| Module menu row, Beta tag, date ranges | Studio |
