# Rounds: Todo pilot

## Builders
| Name | Packet |
|---|---|
| direction-a builder | `packets/direction-a.md` |
| direction-b builder | `packets/direction-b.md` |
| direction-c builder | `packets/direction-c.md` |
| components builder | `packets/components.md` |
| reference builder | `packets/reference.md` |

## Gate 1 (2026-12-13): answered decisions
| Decision | Answer |
|---|---|
| Which direction | A · Sticky board (`directions/a-sticky-board.html`) |
| Flows | approved as written |
| Dark mode | follow the system setting, no in-app switch |
| Keycloak pages | option 2: theme them (needs a spec change; STATUS Late questions) |
| A todo due today | "Due today" |
| Header without a product name | option 2: "Todo" for now |
| Positioning, languages | stay TBD (product owner) |
| Carried to step 8 | as listed: dark set on an ink-plum ground, a second alarm red for text on pastels, "Show N completed" as the spec's `?showDone=1` link |

## Foundation round 1 (2026-12-13)
- Shots: `shots/r1/` (components, shell, list; 390/768/1440, light and dark)
- Checks: ok on all three files, light and dark · detect: ok
- Stories: tick-off 1/1, add-todo 3/3, undo 1/1 (undo starts on a simulated setup step, 0 inputs)
- ui-judge: changes required (`verdicts/foundation-r1-judge.md`)
- ux-critic: changes required (`verdicts/foundation-r1-ux.md`)

### Owner's answers (2026-12-13), asked during round 1
| Decision | Answer |
|---|---|
| Add form position (both reviewers BLOCKING) | Sticky at the bottom of the viewport on phone and tablet (CSS only); inline at the end of the open group from 1024 px |
| Flash copy for add and delete | Name the todo: "Added: <title>", "Deleted: <title>" |
| List actions behind one menu (3 taps vs budget 2) | Show all of them in the band, so each costs 2 |
| Move up/down behind More (2 taps per step) | A reorder handle on each row: press and hold to drag (JS), tap to show the Move up / Move down arrows |

`flows.md` was updated to match these answers.

### My calls on the rest
- Judge BLOCKING "the rows are white bars, which is Direction B": declined. The approved direction A (`directions/notes.md`) specifies "open todos as outlined white rows". The judge had no notes.md. → `decisions.md` at gate 2.
- Judge BLOCKING "the evidence is a 50,000 px sheet": accepted. `list.html` keeps the default (clickable) state; the other states are split over `screens/list-states-<n>.html`, each kept under 8,000 px.
- Judge BLOCKING on row spacing: accepted. Row gap goes to `spacing-4`, group gaps to `spacing-8`/`spacing-10`.
- Judge SHOULD FIX: long band title stepped down (accepted); light outline on bands in dark (accepted); a 768 layout of its own (left to the builder); full-width Confirm (accepted); initials hover and focus (accepted). Overdue on the band: declined. `danger-on-note` passes 4.5:1 on every pastel in `tokens.py --check`, and meta text is 14 px.
- Judge NIT: the "Todo" wordmark goes into the display face (accepted).

## Foundation round 2 (2026-12-13)
- Shots: `shots/r2/` (components, shell, list + list-states-1…6)
- Checks: ok on all nine files, light and dark · detect: ok
- Stories: tick-off 1/1, add-todo 3/3, undo 1/1
- What changed since r1: the owner's 4 answers (dock, flash copy, band actions, reorder handle); the judge's fixes (spacing, long title, dark band outline, full-width Confirm, avatar states, display-face wordmark, 768 row layout); states split into 6 files; dock date field moved full width
- ui-judge: changes required (`verdicts/foundation-r2-judge.md`)
- ux-critic: **approve** (`verdicts/foundation-r2-ux.md`)

### My calls
- Judge BLOCKING "rows read as Direction B" (2nd time): declined again, because the approved direction A specifies outlined white rows. → `decisions.md`.
- Judge BLOCKING overlaps (state 12 dock error vs Due date; state 19 date vs arrows; state 18 arrows squeezing the title at 390): accepted.
- Judge SHOULD FIX: dark bands still glare (accepted; builder picks a deep tone or an inset card); 768 dock edge (accepted); empty state points to the form (accepted, and the copy goes to the gate); handle quieter than More (accepted); 1440 dashed add-form frame → solid (accepted); band buttons up to 44 px (accepted). Nit, disabled controls keep their outline: accepted.
- UX SHOULD FIX: R6 message placed above the changed row, with the changed value marked (accepted; the spec fixes only the text). 500-limit Undo copy: declined, because the text is spec copy (AC-022). → gate. Desktop form docked or a shortcut: declined, because the owner chose inline from 1024. → gate. Keyboard after reload: not judgeable without a device.
- UX nit "Moved: <title>": accepted, the same naming pattern the owner chose. flows.md updated.
- Round 2 fixes, components builder: dark band is inset as an outlined card (no new tokens; the brief keeps notes light with black text in dark). Light mode keeps the approved full-bleed band, so the band layout now differs by theme. → `decisions.md` at gate 2.

## Foundation round 3 (2026-12-13)
- Shots: `shots/r3/` · checks ok on all nine files, light and dark · detect ok · stories tick-off 1/1, add-todo 3/3, undo 1/1
- Fixed since r2: the dock error has its own row; reorder arrows sit on their own line below 768 with a gap from 768; dark band inset; dock aligned at 768; quieter handle; solid add form; 48 px band buttons; disabled outlines; empty state; R6 message above the changed row; "Moved: <title>"

### Step 12 · impeccable audit (components, shell, list)
18/20, P0 0, P1 0, P2 3, P3 2 (`.impeccable/audit/2026-12-13T16-37-42Z__docs-ui.md`, not committed)
- P2: a role="status" flash isn't announced after a full reload (land focus on it, or carry it in <title>). For /design.
- P2: `li.flash-slot role="none"` inside the todo `<ol>`.
- P2: the fixed dock under 200 % text and in short landscape viewports.
- P3: the drag state's shadow is an exception to the Outline Not Shadow rule; P3: the mockup script's flashes lack role="status".
- Judge r3: changes required (`verdicts/foundation-r3-judge.md`) · UX r3: approve (`verdicts/foundation-r3-ux.md`). Round limit (3) reached. What's left → `decisions.md`.
- Pre-gate fixes, not reviewed: state 20 was hidden by a literal `<title>` in its caption (parsed as an element), now fixed. Dark band width and padding, the handle/More gap and the input focus ring (components builder).
- Gap for /retro: `checks` and `detect` passed a mockup whose state was swallowed by a stray `<title>`. A check for raw-text elements in `<body>`, or for an expected state count, would have caught it.

## Gate 2 answers (product owner, 2026-12-13)
| Decision | Answer |
|---|---|
| Todo rows | Tint only: a light tint of the list's colour on every row, outline kept, no shadow (new tokens, light and dark) |
| Dark-mode band | Inset pastel card |
| Band layout by theme | Accept the difference (light full-bleed, dark inset) |
| Builder-written copy | Keep |
| Flash after undo | "Open again: <title>" after a tick-off, "Restored: <title>" after a delete |
| Arrows after a move | Stay open |
| Add form on desktop | Inline from 1024 px |
| Undo at 500 | Change the spec: late question for /spec |
| Overdue rule | The overdue badge's accessible name explains the rule |

Screen answers: list-states-2..6, list, shell, tick-off, screen map approved. Changes asked for:
- components: the date picker doesn't follow the design; Delete, Edit and Move (in that order) shown on the row surface instead of the More menu
- list-states-1: the band actions all look the same except Delete list
- add-todo: no "Due date" disclosure; a small calendar icon beside the new-todo field opens the date picker
- undo: asks whether the Done/Undo flashes animate out, and whether rows animate. Answered: per AC-029 the flash stays until the next action or page load, and the brief says Motion: none (see decisions.md)

My calls on the changes:
- Band actions hierarchy: Rename becomes an icon button beside the list title (it edits the title); Mark all done stays secondary; Clear completed becomes a tertiary text button; Delete list stays destructive.
- Row at 390 with three visible actions: done 56 + 3 × 44 px targets; titles wrap, they don't truncate.
- Owner, after gate 2: date picker → native (no spec change). Motion → CSS entry motion for the flash and added/restored rows, one motion round after foundation approval (brief updated).
- My call: R4 rules out a client-rendered date chip, so the native date field itself is the visible compact control beside the add field (icon + value or mask), always visible, never folded.
- Owner changes built (components and reference builders), focus order fixed at phone width. Final capture `shots/final`: 9 files checks ok, light and dark; stories 3/3, 1/1, 1/1; detect ok; tokens --check 38 pairs ok. Not reviewed by the judge or UX critic (budget used) → decisions.md.

## Gate 2, second pass (product owner, 2026-12-13)
| Decision | Answer |
|---|---|
| Due date control | Keep the pill |
| Changes without a review round | One extra review round (round 4, over the brief's budget of 3, owner's call) |

Changes asked for:
- components: the header and navigation shouldn't share the list's colour
- list-states-1: band actions (Mark all done, Clear completed, Delete list) aligned right; Delete list can be just an icon
- everything else approved

My calls: the header and nav sit on the neutral page ground with a bottom rule, and the list's pastel starts at the band below it. Delete list becomes a trash icon button (44 px, destructive, named "Delete list '<name>'").
- Second-pass changes built: header on the page ground with a rule, band below it; band actions right-aligned; Delete list as a trash icon button.

## Round 4 (extra, owner's call)
- Shots `shots/r4`: 9 files checks ok, light and dark; stories add-todo 3/3, tick-off 1/1, undo 1/1; detect ok; round ok.
- Reviewer folders now include the token files and the approved direction notes (round 3 gap).
- Judge r4: changes required (`verdicts/foundation-r4-judge.md`): direction now passes; blocking: row icons squeeze titles at 390; "Open again" flash reads as a done todo. UX r4: changes required (`verdicts/foundation-r4-ux.md`): blocking: 3 of 8 rows on the phone's first screen; desktop add form below the fold.
- My calls: fix within the owner's decisions (row density, one-row dock with the date pill shown while the add form has focus, compact band, flash glyph, delete shown in danger colour everywhere, stronger row tint, focus ring, `#add` anchored at the end of the open group). Desktop add and dark-band lightness go back to the owner. No round 5: the fixes go to the gate on checks.
- Round 4 fixes built (both builders). Final capture `shots/final`: 9 files checks ok, light and dark; stories 3/3, 1/1, 1/1; detect ok; tokens --check 38 pairs ok. At 390×844, 6 of the 8 typical rows show (was 3). Not re-reviewed (no round 5).

## Gate 2, third pass (product owner, 2026-12-13)
| Decision | Answer |
|---|---|
| Desktop add form | Inline, plus a "New todo" link in the band that jumps to `#add` |
| Date pill on phone | Shown while adding |
| Dark band glare | Keep the colour, shorter band |

Changes asked for: list-states-1: the band should have rounded corners and not be full width, as in components. This replaces "band layout differs by theme": the band is an inset rounded card in both themes. Everything else approved.
- Third-pass change built: the band is an inset rounded card in both themes, with 24 px padding on each side (8 px below 480 px so the actions stay on one line), and a "New todo" link from 1024 px that jumps to `#add` (the empty and all-done states anchor just before the dock). Final capture `shots/final`: 9 files checks ok, light and dark; stories 3/3, 1/1, 1/1; detect ok; tokens 38 pairs ok.

## Gate 2 approved (product owner, 2026-12-17)
Foundation approved with the band card and the "New todo" link. Next: the CSS entry-motion round (budget 1).

## Motion round (motion-r1, 2026-12-17)
- Built: `.flash` (`flash-in`) and `.todo.is-entering` (`row-in`) in app.css, `duration.base` + `ease.standard`, cancelled by the reduced-motion rule; `is-entering` on state 7's restored row and set by list.html's script after an add or Undo. `round … shots/final`: all checks ok, stories 3/3, 1/1, 1/1, detect ok.
- Frames: `motion` on `list-states-2.html#s7` at 390 and 1440 (1 s, 30 fps), then `frames`; burst ≈ 267 ms at 390 (±67 ms); at 1440 only ≈ 67 ms is caught, as recording starts while the page paints.
- Gap for /retro: `capture.cjs motion` only scrolls, so page-load motion in one state is reached through a URL fragment and its start is partly lost.
- Judge (motion-r1, `verdicts/foundation-r1-motion.md`): changes required; motion itself matches the spec (≈200 ms, 8 px, decelerating, layout reserved), 4–5/5 on every quality line.
  - BLOCKING, reduced-motion evidence: not re-recorded (the capture tool can't emulate it). app.css already has `@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important } }`, which is the change the judge asks for.
  - Font swap reflow on first paint: real (`font-display: swap`), not motion; noted in the brief's motion spec for /design (preload, `optional` or a size-adjusted fallback).
  - Recorder scroll, partial 1440 burst, missing dark and final shots: capture limits, logged as /retro gaps.
  - NIT applied: the row is delayed by `duration.fast` so the flash leads. Final `round … shots/final`: all ok. Budget of 1 motion round used; no re-review.
