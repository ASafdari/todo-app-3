# Build packet: reference

<!-- Written by /ui-design for one ui-design-builder. Besides the files
     under "Read first", this is everything the builder knows: a decision that
     isn't written here or in those files doesn't reach the screens. -->

## Yours to write
- `docs/ui/screens/list.html`: the List (todos) page inside a copy of the
  shell (band variant), every state below, labelled, side by side or stacked.
  The default state comes first and is the clickable one.
- `docs/ui/screens/reference.css`: this screen's own styles, if any (shared
  styles stay in `app.css`; ask for a change there)
- `docs/ui/stories/tick-off.json`, `docs/ui/stories/add-todo.json`,
  `docs/ui/stories/undo.json`

This screen sets the level for every later slice: spacing, density and
component use here are what the other screens copy.

## Screens and states
| Screen | States (from map.md) | AC / QS ids |
|---|---|---|
| List (todos) | default (open todos with due dates and overdue badges, "Show 3 completed"); completed shown (`?showDone=1`, "Completed" group, "Hide 3 completed"); empty list; all done (message in the open area); flash with Undo after complete ("Done: Water the plants") and after delete ("Todo deleted"); Undo expired "This can no longer be undone."; Undo refused at 500 ("A list can hold at most 500 todos."); create error (R1 "Enter 1–200 characters." and the AC-023 date message, input kept); 500-todo limit, form disabled with "A list can hold at most 500 todos." before typing; stale version on a toggle, move or delete (R6 message, current data); "That item no longer exists."; save failed with input kept ("Couldn't save. Try again."); Mark all done hidden with no open todos; Clear completed hidden with no done todos; Move up/down per group (none up on the first, none down on the last of each group); drag handle (JS, desktop); submit in flight (button disabled, label kept) | AC-020–029, AC-031, AC-033, AC-040, AC-041, AC-050, R5, R6, R7 |

Content of the default state (today is 13 Dec 2026; list "Home", Lilac; user
Sam Nakamura, initials "SN"), open todos in manual order:
1. Book the boiler service · due 9 Dec · overdue
2. Water the plants
3. Replace the hallway bulb
4. Pay council tax · due 15 Dec
5. Call Mum about Sunday lunch
6. Return the parcel to the post office · due 13 Dec ("Due today", no badge, AC-050)
7. Sort out the drawer under the stairs: batteries, chargers, old keys and
   the takeaway menus nobody reads (long title)
8. Descale the kettle

Completed (3, shown only in the `?showDone=1` state): Buy light bulbs; Renew
the bike lock; Defrost the freezer.

Copy that's fixed by the spec (use verbatim): "Show N completed", "Hide N
completed", "Completed", "Undo", "Enter 1–200 characters.", "Remove line
breaks and control characters.", "Enter a date between 1 Jan 1900 and 31 Dec
9999.", "A list can hold at most 500 todos.", "This can no longer be
undone.", "That item no longer exists.", "Couldn't save. Try again.",
"Someone changed this in another tab. Compare with the current values below,
then save again." Flashes: "Todo added", "Done: <title>", "Todo deleted",
"Moved". The all-done message: use the components build's copy.

Placement rules (R5): after a submit the page lands on the item's fragment
and the flash sits directly above that item (above the add form after an
add, at `#add`); bulk actions and deletes without Undo put the flash at the
top of the content region.

## Jobs
- Tick off a todo: many times a day; 5–20 open todos; budget 1 input on the
  list page (2 from the overview); bulk path Mark all done; story
  `stories/tick-off.json`: tap the done control on "Water the plants" →
  it leaves the open group, "Show 4 completed" counts it, flash
  "Done: Water the plants" with Undo where it was. Budget 1.
- Add a todo: many times a day; title 2–6 words, a due date on under 1 in 5;
  budget 3 inputs (tap field, type, Enter), +2 with a date; bulk path: the
  field stays focused-ready after the reload at `#add`; story
  `stories/add-todo.json`: tap "New todo", type "Buy oat milk", press Enter
  → the new todo is the last open one, flash "Todo added" above the form,
  field empty. Budget 3.
- Undo a mistake: weekly; the last single complete or delete; budget 1;
  story `stories/undo.json`: starts from the "Done: Water the plants" flash
  state (a `goto` or a first click that completes it, not counted against
  the budget if the story format allows a setup step; otherwise budget 2 and
  say so), taps Undo → "Water the plants" back as open todo 2, flash names it.
- Reorder todos: rare; Move up/down in the row's More menu, drag (JS) on
  desktop. Not a story.
- See and reopen completed: rare; "Show 3 completed" then the done control.
  Not a story.

Make these clickable in the default state with plain inline JS that imitates
the page after the reload (the real app reloads; nothing updates in place).
Select by role and accessible name in the stories, never by id or class.

## Use
- Components: everything from `components.html`: header band with back link
  "Your lists" and the "List actions" disclosure; todo row in all its
  variants with its More menu; flash (with Undo); stale page message;
  add form with folded "Due date"; "Show / Hide N completed" link and the
  "Completed" heading; empty state; all-done message; overdue badge.
  Don't restyle them; a missing or wrong component is a REQUEST.
- Shell: `screens/shell.html`, the band variant in Lilac.
- Bar: `references/dribble-4.webp`, middle phone: note craft and display-type
  confidence; the list page keeps its air with 8 real rows.
- Direction: `docs/ui/directions/a-sticky-board.html` is the approved
  direction's version of this screen: keep its layout (band, rows, add form
  at the end of the open group, "Show 3 completed" below).

## Decisions from me that apply
- Direction A chosen at gate 1 (2026-12-13); flows approved as written.
- Feel: playful, warm, tidy; never corporate, clinical, cluttered. "Very
  playful and nice to look at" (about the reference).
- Dark mode follows the system setting, no in-app switch; ink-plum ground.
  The band keeps its pastel and black text in dark.
- Overdue text on the pastel band uses the second alarm red,
  `--color-danger-on-note`.
- A todo due today reads "Due today", no badge.
- The header shows "Todo" for now.
- "Show N completed" is the spec's `?showDone=1` link, not a JS toggle.
- Motion: none.
- Phone-first, many short visits a day; ticking off is the most frequent job,
  so the done control is the biggest target on the row. Desktop is for
  tidying (reordering, bulk actions).
- Positioning and languages stay TBD; English copy only.

## Read first
- `docs/ui/brief.md`, `docs/DESIGN.md`, `docs/PRODUCT.md`, `docs/ui/tokens.css`
- `docs/ui/fonts/fonts.css` (link it; never a remote font)
- `docs/ui/components.html`, `screens/app.css` and `screens/shell.html`
- `docs/ui/directions/a-sticky-board.html`
- `~/.claude/skills/ui-design/rubric.md` and `ux-rubric.md`: the "Must pass"
  lists the reviewers will hold these screens to
- `~/.claude/skills/ui-design/mockup-rules.md`, and the header of
  `~/.claude/skills/ui-design/scripts/capture.cjs` for the story steps format
- `docs/ui/flows.md`, sections: Tick off a todo; Add a todo; Undo a mistake;
  Reorder todos or lists; See and reopen completed todos; Recover from a
  change in another tab
- `docs/spec.md`, R1, R2, R4–R7, AC-020–AC-033, AC-040, AC-041, AC-050
- impeccable's `reference/operate.md` and `reference/mode-operate.md`

## Check your work
- `node ~/.claude/skills/ui-design/scripts/capture.cjs checks docs/ui/screens/list.html --tokens-css docs/ui/tokens.css`,
  and again with `--dark`, until both pass.
- `node ~/.claude/skills/ui-design/scripts/capture.cjs story docs/ui/screens/list.html $TMPDIR/story-tick --steps docs/ui/stories/tick-off.json`
  (and the same for the other two stories) until each passes within budget.
- `crop` an element to look at it; don't read full-page shots.

## Not yours
Tokens, the brief, `flows.md`, `map.md`, `DESIGN.md`, the directions,
`components.html`, `screens/app.css` and `screens/shell.html`. Ask for a
change to them in your report.
