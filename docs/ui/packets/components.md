# Build packet: components

<!-- Written by /ui-design for one ui-design-builder. Besides the files
     under "Read first", this is everything the builder knows: a decision that
     isn't written here or in those files doesn't reach the screens. -->

## Yours to write
- `docs/ui/components.html`: every shared component in every state
- `docs/ui/screens/app.css`: the shared styles (components, shell, page frame);
  every screen links it after `../tokens.css`
- `docs/ui/screens/shell.html`: the app shell at 390, 768 and 1440 with an
  empty content region

## Screens and states
| Screen | States (from map.md) | AC / QS ids |
|---|---|---|
| App shell (header) | signed in with display name ("Sam Nakamura", initials "SN"); username only (`kai_2049`, initials "KA" from the first two characters); long display name (accessible name carries the full name, initials stay two characters); the list-page variant of the header inside the pastel band (back link "Your lists", list title, "List actions" disclosure) with an empty content region below | AC-004, AC-005, R8 |

Show the shell's states side by side or stacked in `shell.html`, each one
labelled, plus the band variant once per note colour (Lilac, Mint, Sky, Peach).

## Components (components.html)
Each with default, hover, focus, disabled and error where they apply, a short
label naming the state, and a note of what it builds on ("native", "custom",
or a Base UI component; see `~/.claude/skills/build/base-ui.md`). Nothing
updates in place: every action is a form post (R4), so menus are `<details>`
disclosures, not popovers, and confirmations are their own pages, not modals.

1. **Buttons**: primary (lime), secondary (outlined surface), destructive
   (for Confirm on delete pages: decide its look within the tokens; Alarm
   outline and text on surface, or `danger` fill with `on-danger`), link-style
   text button ("Undo", "Try again", "Show 3 completed"). States: default,
   hover, focus, disabled, in flight (disabled with its label kept, R4 says JS
   only disables submit buttons). Native `<button>`.
2. **Text input** with label: default, focus, filled, disabled, error
   (`aria-invalid`, 2 px Alarm outline, message below: "Enter 1–200
   characters."), stale (R6: the user's input kept, "Current value: Home
   chores" shown beside or under it). Native.
3. **Date input** (native `type="date"`), folded behind a "Due date"
   disclosure in the add form; error state with the AC-023 message "Enter a
   date between 1 Jan 1900 and 31 Dec 9999." (AC-023, verbatim). Native.
4. **Select**: the timezone select (about 400 zone names, e.g.
   "Europe/Lisbon"), default, focus, disabled, error "Choose a timezone from
   the list.". Use a native `<select>` styled with tokens (it must work
   without JS and with ~400 options); note "native".
5. **Todo row** (the list row): open; open with due date ("Due 15 Dec");
   due today ("Due today", plain ink-muted text, no badge, AC-050); overdue
   ("Due 9 Dec" in Alarm plus an "Overdue" pill badge with Alarm outline);
   done (surface-muted fill, lime ring with a black tick, title struck
   through, ink-muted); long title (200 code points wrap, never truncate);
   hover; focus on the done control. Parts: done control (a `<button>` in a
   form, ring at least 28 px inside a 44 px target, accessible name "Mark
   'Water the plants' done" / "Mark '…' not done"), title, meta line,
   "More" disclosure (`<details>`: Edit, Delete, Move up, Move down; no Move
   up on the first row, no Move down on the last, AC-040; Delete in Alarm),
   drag handle (JS only, desktop widths, `aria-hidden` with the Move buttons
   as the keyboard path, AC-041). Rows: 64 px min, 16 px radius, 1.5 px ink
   outline, 12 px gap between rows.
6. **List note** (the overview card, also a "card"): name in the display
   face, open count ("8 open"), overdue count only above 0 ("1 overdue" in
   Deep Alarm `--color-danger-on-note`), one per pastel (Home Lilac, Groceries
   Mint, Work Sky, Weekend in Porto Peach, Books to read Lilac again: colours
   cycle in creation order), tilted at most ±2° (alternate, e.g. -2°, 1.5°,
   -1°), note shadow, 24 px radius. The whole note is the link to the list.
   Plus its own More disclosure for Move up / Move down and the drag handle
   (lists reorder too, AC-040/041). A long-name note (200 code points: wraps,
   the note grows). Hover and focus states.
7. **Flash** (the "toast": server-rendered, inline, directly above the
   affected item, R5; not floating, not timed): success ("Todo added",
   "List created: Groceries"); with Undo ("Done: Water the plants" + Undo
   button, "Todo deleted" + Undo, AC-029); info ("This can no longer be
   undone.", "That item no longer exists."); error ("Couldn't save. Try
   again."). Give it a role (`status`, or `alert` for errors).
8. **Page message for a stale version** (R6): "Someone changed this in
   another tab. Compare with the current values below, then save again."
   Shown at the top of the content region and above a form.
9. **Disclosure menu** ("More" on a row or note, "List actions" in the band:
   Mark all done, Clear completed, Rename, Delete list). Closed, open, item
   hover, item focus, destructive item. `<details>`/`<summary>`; note "custom
   (Menu is not used: R4 requires it to work without JS)".
10. **Header / nav**: the app header ("Todo" as the product name in text,
    linking to the overview; initials avatar linking to Settings with the
    accessible name "Signed in as Sam Nakamura"; "Sign out" as a form-post
    button) and the back link "Your lists". Hover and focus.
11. **Confirmation panel** (the "dialog": Delete list, Mark all done, Clear
    completed, Delete my data are full pages, not modals): title ("Delete
    'Home'?"), body ("8 todos will be deleted."), Confirm (destructive) and
    Cancel (secondary); in-flight state with both disabled; stale state with
    "This list changed. Review and confirm again." and the new count.
12. **Empty state**: the overview's first run (AC-002: no lists yet; its one
    action is the new-list field "New list" + "Create") and the list's empty
    state (no todos yet; the add form is its one action). Also the
    "everything done" message in the open area (write the copy: short, warm,
    plain, e.g. "All done. Nice." with "Show 3 completed" below).
13. **Add form** (title field "New todo", folded "Due date" disclosure, Add
    button) and **new-list form** ("New list", Create): default, error with
    input kept, disabled at the limit ("A list can hold at most 500 todos." /
    "You can have at most 50 lists."), in flight.
14. **"Show N completed" / "Hide N completed"** link (to `?showDone=1`) and
    the "Completed" group heading.
15. **Overdue badge** alone, and the counts on a note.

## Jobs
None clickable in this build (the reference build writes the stories). These
components must make the frequent jobs cheap:
- Tick off a todo: many times a day; 5–20 open todos; 1 input on the list
  page. The done control is the biggest, easiest target on the row.
- Add a todo: many times a day; 3 inputs (field, type, Enter); the due date
  stays folded (under 1 in 5 todos get one).
- Check my lists: the landing page; 0 inputs; counts readable at a glance.

## Use
- Direction: `docs/ui/directions/a-sticky-board.html` is the approved
  direction mockup. Reuse its structure, markup patterns and component looks,
  but rewrite every value onto the `tokens.css` variables (its own `:root`
  names are not the token names).
- Bar: `references/dribble-4.webp`, middle phone: note craft (1.5 px outline,
  radius, tilt no more than ±2°) and display-type confidence; rows keep their
  air with 8 real rows. Card-edge craft: `references/dribble-2.webp`.
- Token names: `--color-*`, `--font-display`, `--font-text`,
  `--font-weight-*`, `--text-*`, `--leading-*`, `--spacing-*`,
  `--stroke-*`, `--radius-*`, `--shadow-note`, `--duration-*`, `--ease-*`.
  `--text-display-lg` and `--spacing-gutter-lg` apply from 1024 px.
  Text and outlines on a note or band use `--color-on-note` (black in both
  modes); overdue text on a pastel uses `--color-danger-on-note`.

## Decisions from me that apply
- Feel: playful, warm, tidy; never corporate, clinical, cluttered. "Very
  playful and nice to look at" (about the reference).
- Direction A chosen at gate 1 (2026-12-13), flows approved as written.
- Dark mode follows the system setting; there is no in-app switch. Dark is
  `tokens.dark.json`: an ink-plum ground, never near-black under lime. Notes,
  bands and lime keep their light colours and black text in dark.
- A second alarm red for text on pastels: `--color-danger-on-note`.
- A todo due today reads "Due today" (no badge).
- The header shows "Todo" as the product name for now.
- "Show N completed" is the spec's `?showDone=1` link, not a JS toggle.
- Motion: none. No transitions beyond instant state changes;
  `prefers-reduced-motion` removes anything left.
- Phone-first; typical 3–8 lists, 5–20 open todos; ticking off is the most
  frequent job.
- Keycloak sign-in pages will be themed later (spec change pending); not in
  this build.

## Read first
- `docs/ui/brief.md`, `docs/DESIGN.md`, `docs/PRODUCT.md`, `docs/ui/tokens.css`
- `docs/ui/fonts/fonts.css` (link it; never a remote font)
- `docs/ui/directions/a-sticky-board.html` (the approved direction)
- `~/.claude/skills/ui-design/rubric.md` and `ux-rubric.md`: the "Must pass"
  lists the reviewers will hold these screens to
- `~/.claude/skills/ui-design/mockup-rules.md`
- `docs/ui/map.md` (the states every screen will need from these components)
- `docs/ui/flows.md`, sections: Tick off a todo; Add a todo; Check my lists;
  Undo a mistake; Recover from a change in another tab
- `docs/spec.md`, R4–R8, AC-004, AC-005, AC-029, AC-040, AC-041, AC-050
- impeccable's `reference/operate.md` and `reference/mode-operate.md`

## Check your work
- `node ~/.claude/skills/ui-design/scripts/capture.cjs checks docs/ui/components.html --tokens-css docs/ui/tokens.css`
  and the same with `--dark`, and the same two for `docs/ui/screens/shell.html`,
  until all four pass.
- `crop` a component to look at it; don't read full-page shots.

## Not yours
Tokens, the brief, `flows.md`, `map.md`, `DESIGN.md`, the directions, and the
reference screen (`screens/list.html`, written by the next builder). Ask for a
change to them in your report.
