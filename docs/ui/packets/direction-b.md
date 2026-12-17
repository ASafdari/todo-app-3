# Direction packet: B · Quiet column

## Yours to write
- `docs/ui/directions/b-quiet-column.html`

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
- Principle: the todos are the interface; colour marks a list and a state, never a container.
- Palette: Paper `#FFFFFF` · Ink `#000000` · Mist `#F5F0FC` (lilac-tinted rail surface) · Lilac `#CBA6F7` (Home), Mint `#A9F2A0` (Groceries), Sky `#BDE3F8` (Work), Peach `#FFD8A6` (Weekend in Porto), Lilac again for Books to read (list dots and the done-ring fill; dribble-3) · Lime `#D4FF3F` (primary buttons only; dribble-4 Confirm) · Alarm `#B3261E` (overdue)
- Type: Urbanist only, 400/500/600/700, scale 1.2: 14 / 16 / 19 / 23 / 28 px; list title 28 px 700. No display face.
- Density and spacing: medium; rows 56 px min, separated by space and a hairline, not boxes; 16 px phone gutter
- Shape language: almost no boxes; done control a 28 px outlined ring inside a 44 px target; buttons 10 px radius with a 1.5 px outline; badges pill
- Layout idea: at 390, the list page alone with a back link to the lists. At 1440, two panes: a Mist rail on the left with the five lists (colour dot, name, open count, overdue count when above 0; Home marked current), the list on the right in a column of max 680 px. The add field leads the list, under the title; open todos follow; "Show 3 completed" at the end. Tapping a todo's title opens Edit (which holds Delete and Move up/down); the row shows only the done ring, title, due date or badge, and the drag handle (desktop). List actions in a "List actions" disclosure beside the title.
- Signature move: the done ring fills with the list's own pastel and a black tick (Lilac in Home).

## References
- Cluster: `references/dribble-3.webp`, `dribble-4.webp`: palette, type, whitespace; `frames/dribble-5/sheet-2.png`: the detail panel's calm single column
- Bar: `references/dribble-4.webp`, middle phone: its whitespace and type crispness, held in a denser, cardless column; at 1440 the rail reads as calmly as the phone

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
