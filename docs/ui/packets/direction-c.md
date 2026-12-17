# Direction packet: C · Chip rail

## Yours to write
- `docs/ui/directions/c-chip-rail.html`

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
- Principle: black line on white; lime means "this one", "now", or "done".
- Palette: Paper `#FFFFFF` · Ink `#000000` (2 px outlines; dribble-4 chips and "+") · Lime `#D4FF3F` (active chip, done fill, primary button; dribble-4) · Smoke `#F1F1F1` (count pill ground on inactive chips; dribble-4 select) · Peach `#FFD8A6` (due-date chip; dribble-3) · Alarm `#B3261E` (overdue)
- Type: Sofia Sans 400/500/700 for text (16 px body, 14 px meta); Sofia Sans Extra Condensed 600 for the list title (40 px) and chip labels (18 px)
- Density and spacing: compact; rows 52 px min with 44 px targets, 8 px gaps; chips 40 px tall
- Shape language: 2 px outlines, pill chips, 12 px row radius, 12 px-radius square "+"/Add buttons (dribble-4 "+"); no shadows
- Layout idea: under the header, a horizontally scrolling rail of list chips (Home 8, Groceries 12, Work 5 with an Alarm "2 overdue" mark, Weekend in Porto 3, Books to read 14; Home filled Lime as current), plus an "All lists" chip that goes to the overview. Then the list title with a "List actions" disclosure, the open todos, "Show 3 completed". The add form is a sticky bar at the bottom of the viewport at 390 (CSS only), and inline at the top of the column at 1440. Row actions in a per-row "More" disclosure. At 1440 the chips wrap into rows above a 720 px column. On the components strip, an overview entry is a full-width outlined row with the counts as chips.
- Signature move: the lime chip rail: lists as hashtag-style chips with open counts; the active one filled lime, and a done todo's control fills with the same lime.

## References
- Cluster: `references/dribble-4.webp`, `dribble-1.webp`: chip row, "+" button, lime Confirm; `frames/dribble-5/sheet-1.png`: chip selection states (bursts 3–4)
- Bar: `references/dribble-4.webp`, middle phone: the chip row (outline weight, pill shape, lime fill on the active chip) and its "+" button, while every todo row stays a standard, readable row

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
