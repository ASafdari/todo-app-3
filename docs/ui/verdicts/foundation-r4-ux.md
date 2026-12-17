# ux-critic · foundation · round 4 (extra)

MUST PASS
1. effort within budget: pass — tick-off 1/1, add-todo 3/3, undo 1/1 (story.json and round.json; the undo setup frame costs 0 inputs). Delete (1) and Edit (3) aren't storied this round. The row now shows them directly, which fits flows.md's new budgets.
2. repetition handled: pass — none of the three jobs sets the same value on 3 or more items. "Mark all done" is still a visible band button, so a whole list costs 2 inputs with its confirmation (list-390.png, band). Repeat adds come back to an empty, focused field (add-todo/02-press-enter.png).
3. really clickable: pass — tick-off has no simulated steps and add-todo has none. Undo has 1 ("setup-after-ticking-water-the-plants", 0 inputs). flows.md marks Undo as rare and scope.md declares the step, so it is allowed.
4. typical data: pass — the stories run on "Home": 8 open, 1 overdue, 3 completed, mostly undated, and one 90-character title. Maximum cases: shell-390.png has a 200-character Peach list name and the long display name. list-states-5-390.png, state 13, has 488 open + 12 completed with the form disabled.
5. recovery: pass — every error path and undo in the round is designed and reachable in one step:
   - tick-off shows "Done: Water the plants · Undo" where the row was (tick-off/00).
   - Undo restores the todo with "Open again: Water the plants" (undo/01).
   - delete shows "Deleted: Replace the hallway bulb · Undo" (list-states-2-390.png, state 6).
   - Undo expired and Undo refused at 500 (list-states-3-390.png, states 8 and 9).
   - create errors keep the input (list-states-4-390.png, states 10 and 11). Save failed keeps the input too (state 12).
   - stale data is flagged at the row with "Changed" (state 15), and a gone item says "That item no longer exists." (state 16).
   - one-tap row Delete is backed by Undo; Delete list keeps its confirmation.
6. matches the category: fail —
   - Tick off vs Apple Reminders: worse, on finding the row. At 390×844 the header and band take ~261 CSS px and the two-row dock ~159. Three always-visible icons narrow the title column to ~135 CSS px, so "Book the boiler service" wraps to 2 lines and the 90-character title to 7. Only 3 of the typical 8 rows show without scrolling (list-390.png; 4 of 8 in round 3). In dark mode about 2 (list-390-dark.png). Reminders shows a typical 8-item list on one screen.
   - Tick off vs Google Tasks: as good. The row leaves the open group, "Show 4 completed" counts it, and Undo sits in place.
   - Add vs Google Tasks: as good on phone (docked field in thumb reach, "Added: Buy oat milk" in the dock). The keyboard after the reload is still unverified.
   - Add vs Todoist: worse on desktop. At 1440 the field starts at about 1,040 CSS px, below a 900 px viewport, with no quick-add key (list-1440.png). Round 3 called this "worse" yet passed the item. That was lenient, and this verdict corrects it.
   - Undo vs Google Tasks and Gmail: as good. One tap, the todo is named, and it returns to its old place.

QUALITY
1. heuristics: 4/5 — total 32/40. Scores: visibility 4, real-world match 4, control 3, consistency 4, error prevention 3, recognition 3, flexibility 3, minimalism 3, error recovery 3, help 2. Under 3:
   - Help 2, unchanged. The list page still never says when a todo turns overdue. "Due today" without a badge (list-390.png, "Return the parcel…") only implies the rule. Nothing visible changed, so the score stays.
2. cognitive load: 3/5 (down from 4) — each row now has 5 elements: circle, title and date, trash, pencil, handle. Over 8 rows that is 24 icons in a column beside a squeezed title. The first view holds 3 of 8 rows, so the frequent job's target is often hidden behind a scroll. Still good: completed todos are folded away, nothing has to be remembered between screens, and the band has ≤4 actions with Delete list set apart in red.
3. defaults and order: 3/5 (down from 4) — at 390 the date pill takes a whole second dock row (~55 CSS px) for a field used on under 1 in 5 todos. At 768 the same dock fits on one row (list-768.png). The desktop form is still below the fold (list-1440.png). Still good: the dock sits in the thumb zone, new todos go last in the open group, and the pill shows the native placeholder with no value set.
4. feedback: 4/5 — every action names its item where the user is looking: Done, Added (in the dock), Deleted, Open again, Moved. The stale message sits at the changed row with "Changed". Add has an in-flight state (state 14). Deducted: "This can no longer be undone." (state 8) and "A list can hold at most 500 todos." (state 9) name neither the todo nor the failed action. On phone the new row isn't in view after the add reload (add-todo/02: the page is at the top and "Buy oat milk" is at the bottom).
5. personas: 4/5 — where each one hesitates:
   - Casey (one-handed phone user, the product's "many short visits" user): tick-off on a typical 8-item list. Rows 4–8 sit behind the dock and need a scroll first. The trash icon is ~48 CSS px from the pencil, so a thumb slip deletes; Undo recovers it in 1 tap.
   - Jordan (first-timer): the icon-only trash and pencil on each row. The same trash icon on the band means "delete the whole list", where it is red-outlined and confirmed. The red outline is the only cue that separates the two.
   - Sam (screen reader): after a tick-off reload. The images don't show whether focus lands on the in-place "Done … Undo" flash, or what the icon buttons are called ("Delete Water the plants"?).
   - Alex (power user): desktop add. The field is below the fold and there's no focus shortcut.

PREVIOUS FINDINGS
- SHOULD FIX: the Undo-refused-at-500 flash names neither the todo nor a next step: not fixed. list-states-3-390.png, state 9 still reads only "A list can hold at most 500 todos." The disabled form in list-states-5-390.png, state 13 still gives no "Clear completed" route.
- SHOULD FIX: the desktop add form sits below the fold: not fixed. list-1440.png puts the field at about 1,040 CSS px, with no shortcut.
- SHOULD FIX: the keyboard after the add reload is unverified: not fixed. There is no device evidence and no note in flows.md.
- SHOULD FIX / Help 2: no overdue explanation on the list page: not fixed.
- NIT: the year-0026 date error suggests no fix: not fixed (list-states-4-390.png, state 11).
- NIT: "Restored:" for an un-complete: fixed. undo/01 and list-states-2-390.png, state 7 now read "Open again: Water the plants".
- NIT: "This can no longer be undone." doesn't name the todo: not fixed (list-states-3-390.png, state 8).
- NIT: handle and More ~45 CSS px apart: superseded. More is gone. The new spacing, trash ~48 px from pencil, is noted under NITS.
- Round 3 cognitive-load deduction (about 4 of 8 rows visible on phone): worse. Now 3 of 8 in light and about 2 in dark.
- Round 3 persona Jordan, the icon-only "⋯" hiding Edit and Delete: partly fixed. Both are visible now, but still icon-only.

BLOCKING
- list-390.png and list-390-dark.png, the first screen of the list page at 390 (tick-off).
  - Who it hurts: the phone user ticking off, many times a day.
  - Measured cost: header and band ~261 CSS px (dark ~318, because Delete list wraps to its own line) plus a two-row dock of ~159 leave ~424 px of a 390×844 viewport for rows. Titles wrap in a ~135 px column, so 3 of the typical 8 rows show; in dark mode about 2. For most todos in a typical list, a tick-off is a scroll plus a tap.
  - Change, aiming for at least 5 of 8 rows at 390×844:
    - dock on one row: the title field plus Add, with the date pill shown on `:focus-within` (CSS, no JS, still a visible native pill while adding) or as a compact pill on the same row (about −55 px);
    - band: put the actions on the counts line and tighten the title block (about −50 px);
    - row: a narrower circle gutter and icon spacing that still keeps WCAG 2.2 target sizes, so typical 2–6-word titles fit on one line (title column about 175 px).
  - Apple Reminders fits a typical list on one screen.
- list-1440.png, the "New todo" card after the last open row.
  - Who it hurts: the desktop user tidying a list.
  - Measured cost: the field starts at about 1,040 CSS px at the typical 8 todos and about 2,000 at 20. That is 1–2 uncounted scrolls per add.
  - Change: a key that focuses the field, as in Todoist's "q" quick-add. Or, keeping the approved inline form, a "New todo" link in the band that jumps to `#add`.

SHOULD FIX
- list-states-3-390.png, state 9 ("A list can hold at most 500 todos.").
  - Who it hurts: the Undo user whose delete can't be restored.
  - Problem: the flash doesn't say the Undo failed or which todo is lost, and offers no way out.
  - Change: "Couldn't restore 'Replace the hallway bulb': a list can hold at most 500 todos." with a "Clear completed" link. Do the same in list-states-5-390.png, state 13: "Clear 12 completed to make room." Apple Reminders puts "Clear" next to the completed count.
- list-390.png, any dated row, and the band's "1 overdue".
  - Who it hurts: every user meeting the overdue badge (this is the Help 2 heuristic).
  - Problem: nothing on the page explains when a todo turns overdue.
  - Change: a one-line hint, or the badge's accessible name: "Overdue: the due date has passed in your timezone".
- add-todo/02-press-enter.png, after the add reload.
  - Who it hurts: the phone user adding several todos.
  - Problem 1: the new row "Buy oat milk" is at the page bottom while the page sits at the top. `#add` targets the fixed dock, which doesn't scroll the page.
  - Change 1: point the fragment at the end of the open group, so the new row lands just above the dock as flows.md step 3 says.
  - Problem 2: the keyboard after the reload is still unverified. If it drops, each further add costs 3 inputs, not 2.
  - Change 2: check on a device. If the keyboard drops, write the 3-input repeat cost into flows.md. Google Tasks keeps the keyboard up between tasks.
- list-390-dark.png, the band.
  - Who it hurts: dark-mode phone users.
  - Problem: the inset card is narrower, so the Delete list icon wraps alone onto a third line. That adds ~57 CSS px and orphans a destructive control.
  - Change: keep all three actions on one line at 390 in both modes.

NITS
- list-390.png, each row: the trash sits ~48 CSS px, centre to centre, from the pencil, next to the title. A slip deletes. Undo covers it, but putting Edit first and Delete last, beside the handle, would keep the destructive tap away from the title.
- list-states-3-390.png, state 8: "Can't undo 'Water the plants' any more" would match the other flashes.
- list-states-4-390.png, state 11: the year-0026 error could offer "Did you mean 2026?".
- list-390.png, dock: flows.md says the calendar sits "beside the field". At 390 it sits on the row below, beside Add. Align the wording or the layout.
- undo/01-tap-undo.png: "Open again" uses the same lime tick as "Done". A neutral icon would avoid reading as "completed".

Questions skipped: delegated run

VERDICT: changes required
