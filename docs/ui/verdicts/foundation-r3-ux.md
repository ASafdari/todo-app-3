# ux-critic · foundation · round 3

MUST PASS
1. effort within budget: pass — tick-off 1/1, add-todo 3/3, undo 1/1 (story.json and round.json; the undo setup frame counts 0)
2. repetition handled: pass — none of the three jobs sets the same value on 3 or more items. "Mark all done" is a visible band button (list-390.png, band), so a whole list costs 2 inputs with its confirmation. Repeat adds keep the empty field focused after the reload (add-todo/02-press-enter.png).
3. really clickable: pass — tick-off: no simulated steps; add-todo: none; undo: 1 ("setup-after-ticking-water-the-plants", 0 inputs). flows.md marks Undo as rare and scope.md declares this step, so it is allowed.
4. typical data: pass — the stories run on "Home": 8 open (inside the typical 5–20, at the low end), 1 overdue, 3 completed, mostly undated, and one wrapping 90-character title. Maximum cases: shell-390.png has a 200-character list name (Peach band) and a long display name; list-states-5-390.png, state 13, has 488 open + 12 completed with the form disabled (the 486 rows above are a placeholder box, which is fine for a mockup).
5. recovery: pass — every error path and undo in the round is designed and reachable in one step:
   - tick-off: "Done: Water the plants · Undo" sits where the row was (tick-off/00).
   - undo: restores the todo to its old position (undo/01).
   - delete: "Deleted: … · Undo" (list-states-2-390.png, state 6).
   - Undo expired and Undo refused at 500 (list-states-3-390.png, states 8 and 9).
   - create errors keep the input, with the message under the field (list-states-4-390.png, states 10 and 11).
   - save failed keeps the input, with the error on its own row (state 12).
   - stale version (state 15, now at the row) and "That item no longer exists." (state 16).
   - inapplicable band actions are hidden (list-states-1-390.png, states 3, 4 and 17).
6. matches the category: pass —
   - Tick off vs Apple Reminders: as good. One tap on the leading circle.
   - Tick off vs Google Tasks: as good. The row leaves the open group, "Show 4 completed" counts it, and Undo sits in place.
   - Add vs Google Tasks: as good on phone (docked field in thumb reach). Possibly worse on repeat adds: Google Tasks keeps the keyboard up; here it is unverified after a full reload.
   - Add vs Todoist: as good on phone (date folded and secondary). Worse on desktop: the 1440 field still sits below the fold and has no quick-add shortcut.
   - Undo vs Google Tasks and Gmail: as good. One tap, and the flash names the todo.
QUALITY
1. heuristics: 4/5 — total 32/40. Visibility 4, real-world match 4, control 3, consistency 4 (up from 3: "Moved: Pay council tax" now names its item, and "› Due date" sits right of the label at every width), error prevention 3, recognition 3, flexibility 3, minimalism 3, error recovery 3, help 2. Under 3:
   - Help 2, unchanged. The list page still never says when a todo becomes overdue. "Due today" without a badge (list-390.png, "Return the parcel…") only implies the rule. Nothing visible changed, so the score stays.
2. cognitive load: 4/5 — the row has 4 elements (circle, title and date, handle, More). The band holds navigation plus 4 actions, with Delete list set apart in red. Completed todos and the due date are folded away, and nothing has to be remembered between screens. Deducted, unchanged: on a phone the band (~305 CSS px) plus the dock (~115) leave about 4 of 8 rows visible on first open (list-390.png).
3. defaults and order: 4/5 — the dock is in the thumb zone below 1024 px, the date is folded (fits under 1 in 5 todos having one), and new todos go last in the open group (add-todo/02). Deducted: at 1440 the inline form starts at about 1,125 CSS px, below a 900 px viewport, with the typical 8 todos (list-1440.png).
4. feedback: 4/5 — every action names its item where the user is looking: Done, Added, Deleted, Restored and now Moved. The stale message now sits directly above the changed row, with "Changed" on the new value (list-states-3-390.png, state 15). Counts update, and Add has an in-flight state (state 14). Deducted: "This can no longer be undone." (state 8) and "A list can hold at most 500 todos." (state 9) name neither the todo nor the failed action.
5. personas: 4/5 — where each one hesitates:
   - Casey (one-handed phone user, the product's "many short visits" user): add-todo, the second add. The focus ring in 02-press-enter.png does not prove the keyboard is up after a full page load, so a likely extra tap.
   - Jordan (first-timer): the icon-only "⋯" and "⠿" on each row, when looking for Edit or Delete.
   - Sam (screen reader): after a tick-off reload. Whether focus lands on, or announces, the in-place "Done … Undo" flash cannot be seen in the images.
   - Alex (power user): desktop add. The field is below the fold and has no focus shortcut.
PREVIOUS FINDINGS
- SHOULD FIX: the stale message didn't point to the changed row: fixed. list-states-3-390.png, state 15: the message sits above "Pay council tax", "Due 20 Dec" carries a "Changed" badge, and the page re-renders at the row's fragment.
- SHOULD FIX: the Undo-refused-at-500 flash names neither the todo nor a next step: not fixed. list-states-3-390.png, state 9 still reads only "A list can hold at most 500 todos."
- SHOULD FIX: the desktop add form sits below the fold: not fixed. list-1440.png, field at about 1,125 CSS px, and no shortcut is shown.
- SHOULD FIX: keyboard after the add reload is unverified: not fixed. There is no device evidence and no note in flows.md.
- Heuristic Help 2 (no overdue explanation on the list page): not fixed.
- NIT: "Couldn't save" box overlapped "› Due date": fixed. list-states-4-390.png, state 12: the error has its own row above the form.
- NIT: the year-0026 date error suggests no fix: not fixed. State 11 still says "Enter a date between 1 Jan 1900 and 31 Dec 9999".
- NIT: "Moved" didn't name its item: fixed. State 19: "Moved: Pay council tax".
- NIT: "Restored:" for an un-complete: not fixed. undo/01 and list-states-2, state 7, still read "Restored: Water the plants". The mockup still flags it as an open question.
- NIT: handle and More about 45 CSS px apart: not fixed (unchanged layout).
- NIT: "› Due date" placement inconsistent between phone and 1440: fixed. It sits right of "New todo" at 1440 too (list-1440.png).
- NIT: story frames under shots/stories/: unchanged. I read them from there.
BLOCKING
none
SHOULD FIX
- list-states-3-390.png, state 9, the flash "A list can hold at most 500 todos."
  - Who it hurts: the Undo user whose delete can't be restored.
  - Problem: it doesn't say the Undo failed or which todo is lost, and gives no way out, though 12 completed todos could be cleared.
  - Change: "Couldn't restore 'Replace the hallway bulb': a list can hold at most 500 todos." plus a "Clear completed" link. Apple Reminders puts "Clear" next to the completed count.
  - The same applies to the disabled form in list-states-5-390.png, state 13: add "Clear 12 completed to make room."
- list-1440.png, the "New todo" card after the last open row.
  - Who it hurts: the desktop user tidying a list.
  - Cost: at the typical 8 todos the field is about 1,125 CSS px down, and at 20 about 2,100, so 1–2 uncounted scrolls per add. flows.md places it there on purpose, so this is not blocking.
  - Change: a key that focuses the field (Todoist's "q" quick-add), or a sticky form at all widths.
- add-todo/02-press-enter.png, the focused empty field after the reload.
  - Who it hurts: the phone user adding several todos.
  - Problem: if mobile browsers drop the keyboard on a full page load, each further add costs 3 inputs, not 2.
  - Change: check on a device. If the keyboard drops, write "repeat add: 3 inputs" into flows.md's Add a todo bulk path. Google Tasks keeps the keyboard up between tasks.
- list-390.png, any dated row ("Due today", "Due 15 Dec").
  - Who it hurts: every user meeting the overdue badge (this is the Help 2 heuristic).
  - Problem: nothing on the page explains when a todo turns overdue.
  - Change: a one-line hint under the band's "1 overdue" count, or on the badge's accessible name ("Overdue: due date has passed in your timezone"). The Settings hint alone is a later round and off this page.
NITS
- list-states-3-390.png, state 8: "This can no longer be undone." doesn't name the todo. "Can't undo 'Water the plants' any more" would match the other flashes.
- list-states-4-390.png, state 11: the year-0026 error could suggest the fix ("Did you mean 2026?").
- undo/01-tap-undo.png: "Restored:" reads as un-deleting. "Open again: Water the plants" is clearer for an un-complete. This is still an open question in the mockup.
- list-390.png, each row: the "⠿" handle and the "⋯" More sit about 45 CSS px apart, centre to centre, at the right edge. A thumb will sometimes hit the handle; that is harmless, but noise.
Questions skipped: delegated run
VERDICT: approve
