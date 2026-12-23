# What to review

This draft joins the guides in `OpHub_Playground` and Studio beta. No app has changed. When it's
approved, this `review/` folder goes away.

1. Read [GUIDE.md](../GUIDE.md). Parts marked **New** are proposals.
2. Look over the decisions below.
3. Check the split at the end.

## Decisions

All settled except 7, where the draft keeps today's behavior.

| # | Question | Now | In the draft |
|---|---|---|---|
| 1 | Brand blue | OpHub `#00ADEF`, Studio `#00ADF0` | **Settled (Eric, 2026-12-23):** `#00ADEF`, from the WAND stylesheet |
| 2 | Brand navy | OpHub `#002F5E`, Studio `#002E5E` | **Settled:** `#002F5E`, same reason |
| 3 | Breakfast color | OpHub coffee, Studio amber | **Settled:** coffee; amber reads as a warning |
| 4 | Main button text | White on brand blue: 2.55:1, WCAG AA needs 4.5:1 | **Settled (Eric, 2026-12-23):** navy on brand blue, 5.24:1. On hover the blue lightens to `sky-400`, 6.25:1 |
| 5 | Button height | 40 px in the OpHub playground, 36 px in both betas | **Tablet sizes are OpHub only (Eric, 2026-12-23).** **Settled:** OpHub's main buttons and touch targets are 48 px; Studio and admin stay at 36 px |
| 6 | Saving several changes | OpHub: Save button with a menu. Studio: a bar at the bottom with Discard and Save | **Settled (Eric, 2026-12-23):** on settings pages, OpHub's button inside Studio's bar. Labels and products keep it in the header |
| 7 | Date filters | OpHub: this week's seven days. Studio: any date or range | Each app keeps its own |

## Where today's apps would miss the new rules

GUIDE.md already has the new values. Measured from the colors in the apps' own guides and the OpHub playground's code. This isn't a full audit.

| What | Result | Needs |
|---|---|---|
| Links in `sky-600` on white | 4.10:1 | 4.5:1; `sky-700` gives 5.93:1 |
| Focus ring `sky-500` on white | 2.77:1 | 3:1; `sky-600` gives 4.10:1 |
| Main buttons, every app | White text, 2.55:1 | Navy text, 5.24:1 |
| Delete buttons, white on `red-500` | 3.76:1 | 4.5:1; `red-600` gives 4.83:1 |
| Info buttons in Studio, white on `sky-500` | 2.77:1 | 4.5:1; use the main button's colors |
| OpHub button height | 40 px playground, 36 px beta | 48 px (`h-12`) |
| Save on settings pages | OpHub: in the header. Studio: its own Discard and Save | The Save button in a bottom bar |
| Breakfast in Studio | Amber | Coffee |
| Reordering items on a label page | I found only dragging | Move up and Move down as well |

If you approve the rules, these become fixes in each app. They don't have to happen at once.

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

OpHub's rules are in [ophub-rules.md](ophub-rules.md), word for word. Studio's are in
[studio-rules.md](studio-rules.md).

## After approval

1. Each app keeps a synced copy of `GUIDE.md`, and its checks fail when the copy is edited there or
   falls behind. `ophub_beta` already does this with the playground.
2. OpHub's own rules stay in the playground's `CLAUDE.md`; Studio's stay in Studio's.
3. Changes to a shared rule are made here, once.
