# Direction packet: A · Sticky board

## Yours to write
- `docs/ui/directions/a-sticky-board.html`

## What to build
The same for all three directions.
- The List (todos) page for the list "Home", default state, at 390 and 1440
  (one responsive page; the shots are taken at both widths). Today is
  13 Dec 2026. Content, in manual order:
  1. Book the boiler service · due 9 Dec · overdue badge
  2. Water the plants
  3. Replace the hallway bulb
  4. Pay council tax · due 15 Dec
  5. Call Mum about Sunday lunch
  6. Return the parcel to the post office · due 13 Dec (due today: no badge,
     AC-050)
  7. Sort out the drawer under the stairs: batteries, chargers, old keys and
     the takeaway menus nobody reads (the long-title case)
  8. Descale the kettle
  Then "Show 3 completed" (collapsed, AC-027). Header: initials "SN" linking
  to Settings with the accessible name "Signed in as Sam Nakamura", and
  "Sign out" (AC-004, AC-005). Every todo has a done control, and reachable
  Edit, Delete, Move up, Move down (no Move up on the first, no Move down on
  the last, AC-040) and a drag handle (JS only, AC-041, may show on desktop
  only). List actions: Mark all done, Clear completed, Rename, Delete list.
  The add form: a title field labelled "New todo" with an optional, folded
  "Due date" (native date input) and an "Add" button (under 1 in 5 todos get
  a date). A way back to the lists overview.
- Below the page, a components strip: primary and secondary button (default,
  focus, disabled), text input (default, error with the R1 message "Enter
  1–200 characters."), the todo row (open, done, overdue), the flash with
  Undo ("Done: Water the plants" · Undo), the overdue badge, and how a list
  appears on the overview (Home 8 open, 1 overdue; Work 5 open, 2 overdue;
  Groceries 12 open).
- Every control is a plain form control (a form post works without JS):
  disclosures are `<details>`; the done control is a button in a form.

## Token plan
- Principle: each list is a coloured note you pick up; the colour tells you where you are.
- Palette: Paper `#FFFFFF` (ground; dribble-4) · Ink `#000000` (text, 1.5 px outlines; dribble-2) · Lilac `#CBA6F7`, Mint `#A9F2A0`, Sky `#BDE3F8`, Peach `#FFD8A6` (one per list, cycling; Home is Lilac; dribble-3) · Lime `#D4FF3F` (primary action and done fill; dribble-4 Confirm) · Alarm `#B3261E` (overdue text and badge outline)
- Type: Sofia Sans Extra Condensed 300 display (list title 56 px phone, 72 px at 1440); Urbanist 400/500/600 for everything else (16 px body, 14 px meta), UI scale 1.2
- Density and spacing: airy; rows 64 px min, 12 px between rows, 20 px phone gutter; content column max 720 px at 1440
- Shape language: 1.5 px black outlines; radii by hierarchy: note cards 24, rows 16, buttons 12, chips and badges pill; a soft long shadow only on the tilted notes
- Layout idea: two pages with standard back navigation. List page: a full-bleed header band in the list's pastel (Lilac for Home) holding the back link, the display title and the "List actions" disclosure; then open todos as outlined white rows; the add form at the end of the open group; "Show 3 completed" below. Row actions in a per-row "More" disclosure. On the components strip, overview entries are tilted notes (±2° max) in their colours.
- Signature move: the list's note colour carries from the overview's tilted note into the list page's header band.

## References
- Cluster: `references/dribble-1.webp`, `dribble-3.webp`, `dribble-4.webp`: tilted outlined pastel cards, display type; `dribble-2.webp`: card edge craft; `frames/dribble-5/sheet-1.png`: card grid density
- Bar: `references/dribble-4.webp`, middle phone: note craft (outline weight, radius, tilt) and display-type confidence; keep its air with 8 real rows

## Decisions from me that apply
- Feel: playful, warm, tidy; never corporate, clinical, cluttered.
- "Very playful and nice to look at" (about the reference).
- Phone-first, many short visits a day; ticking off is the most frequent job, so the done control gets the biggest target.
- Typical data: 3–8 lists, 5–20 open todos each; due dates on under 1 in 5.
- No brand assets. Motion: none.

## Read first
- `docs/ui/brief.md`, `docs/PRODUCT.md`
- `docs/ui/flows.md`, sections: Tick off a todo; Add a todo
- `~/.claude/skills/ui-design/mockup-rules.md` (theme line, content, fonts,
  commands, images; "Tokens only" starts at step 9, not here)
- impeccable's `reference/operate.md` and `reference/mode-operate.md`

## Not yours
The other directions, `notes.md`, the brief, `flows.md`, `fonts/`. Ask for a
change to them in your report.
