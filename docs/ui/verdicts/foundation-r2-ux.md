# ux-critic · foundation · round 2

MUST PASS
1. effort within budget: pass. Measured in story.json: tick-off 1/1, add-todo 3/3, undo 1/1 (the setup frame counts 0 inputs). Nothing failed.
2. repetition handled: pass. None of the three jobs sets the same value on 3 or more items.
   - Finishing a list has a bulk path: "Mark all done" is now a visible band button (list-390.png, band).
   - Repeat adds keep the field focused and empty after the reload (add-todo/02-press-enter.png, focus ring on the empty "New todo" field).
3. really clickable: pass. Simulated steps: tick-off none, add-todo none, undo 1 ("setup-after-ticking-water-the-plants", 0 inputs). flows.md marks Undo as rare and scope.md declares this step, so it is allowed.
4. typical data: pass.
   - The storyboard runs on the "Home" list with 8 open todos, 1 overdue and 3 completed. That is inside the typical 5–20, though at the low end. Most rows have no date; the dated ones are due 9 Dec (overdue), 15 Dec and today.
   - The rows include a wrapping 90-character title ("Sort out the drawer under the stairs: …").
   - Maximum cases elsewhere:
     - shell-390.png, Peach band: a 200-character list name.
     - shell-390.png: a long display name.
     - list-states-5-390.png, state 13: 488 open + 12 completed with the form disabled. The 486 rows above are a placeholder box, which is acceptable for a mockup.
5. recovery: pass. Every error path and undo in the round is designed and reachable at one step:
   - tick-off: in-place "Done: Water the plants · Undo" (tick-off/00).
   - Undo restores the todo to its old position (undo/01).
   - Delete: "Deleted: … · Undo" (list-states-2-390.png, state 6).
   - Undo expired and Undo refused at 500 (list-states-3-390.png, states 8 and 9).
   - Create errors keep the input, with the message under the field (list-states-4-390.png, states 10 and 11).
   - Save failed keeps the input (state 12).
   - Stale version and "That item no longer exists" (list-states-3-390.png, states 15 and 16).
   - Inapplicable band actions are hidden (list-states-1-390.png, states 3, 4 and 17).
6. matches the category: pass.
   - Tick off vs Apple Reminders: as good. One tap on the leading circle.
   - Tick off vs Google Tasks: as good. The row leaves the open group, "Show 4 completed" counts it, and the flash with Undo sits where the row was.
   - Add vs Google Tasks: as good on phone now. The field is docked at the bottom, so it is in thumb reach at any scroll position. One gap: Google Tasks keeps the keyboard up for the next task (see SHOULD FIX).
   - Add vs Todoist: as good. The due date is folded and secondary ("› Due date"). Worse on desktop only: Todoist's quick-add is always reachable, while here at 1440 the field sits below the fold (SHOULD FIX).
   - Undo vs Google Tasks and Gmail: as good. One tap, and "Restored: Water the plants" appears above the restored row.

QUALITY
1. heuristics: 4/5. Total 31/40 (visibility 4, real-world match 4, control 3, consistency 3, error prevention 3, recognition 3, flexibility 3, minimalism 3, error recovery 3, help 2). Under 3:
   - Help 2, unchanged from round 1. Nothing on the list page says when a todo becomes overdue. "Due today" without a badge (list-390.png, "Return the parcel…") only implies it. The badge-timing hint lives in Settings, which is a later round. I did not raise this score because nothing visible changed.
2. cognitive load: 4/5.
   - The row has 4 elements: circle, title and date, handle, More.
   - The band holds navigation (back, initials, Sign out) and 4 actions. Delete list is set apart in red.
   - The completed todos and the due date are folded away.
   - Nothing has to be remembered between screens.
   - Deducted: on a phone the band takes about 305 CSS px of an 844 px viewport, and the dock takes about 115. On first open only about 4 of the 8 rows are visible. After each action the page reloads at the item's fragment, so this costs only on landing.
3. defaults and order: 4/5.
   - On phone and tablet the add form is docked in the thumb zone and the due date is folded, which suits under 1 in 5 todos having a date.
   - The new todo goes last in the open group, as flows.md states.
   - Deducted: from 1024 px the inline form sits below the fold at typical data (SHOULD FIX).
4. feedback: 4/5.
   - Every action in the round has a flash naming its item, where the user is looking: "Done: <title>" in place of the row, "Added: Buy oat milk" in the dock above the field, "Deleted: <title>", "Restored: <title>".
   - Counts update ("7 open", "Show 4 completed").
   - Add has an in-flight state (list-states-5-390.png, state 14).
   - Deducted: the stale message sits at the top of the content and does not point to the changed row (SHOULD FIX). "Moved" and "This can no longer be undone." don't name the item.
5. personas: 4/5. Where each one hesitates:
   - Casey (one-handed phone user, also the product's "many short visits" user), add-todo step 1 of the second add. The dock is in reach, but after a full page reload a mobile browser generally does not reopen the keyboard. The focus ring in 02-press-enter.png may not mean the keyboard is up, so a second tap is likely.
   - Jordan (first-timer), at the row's icon-only "⋯" and the "⠿" handle when looking for Edit or Delete. Neither label shows.
   - Sam (screen reader), after a tick-off reload. The images cannot show whether focus lands on the "Done … Undo" flash or whether it is announced. On the add reload, the focus is visibly kept.
   - Alex (power user), the same as Casey on repeat adds. On desktop there is also no shortcut to the add field, which sits below the fold.

PREVIOUS FINDINGS
- BLOCKING: story frames and list shots were illegible full-page captures: fixed. The story frames are 780×3088–3252, clipped to state 1, and every step can be read. The state galleries are split into list-states-1…6.
- BLOCKING: "New todo" field below the open rows, about 1,090 CSS px down on a phone: fixed. Below 1024 px it is docked to the viewport bottom (add-todo/00), and the flash names the added todo.
- SHOULD FIX: Mark all done, Clear completed and Delete list each cost 3 inputs behind the "List actions" menu: fixed. They are visible band buttons (list-390.png), so each costs 2 with its confirmation, and they are hidden when not applicable.
- SHOULD FIX: a no-JS move cost 2 taps per step through the "⋮" menu: fixed. A tap on the handle shows the arrows on the row, and after a move they stay shown, so each further step is 1 tap (list-states-6-390.png, states 18 and 19).
- SHOULD FIX: "Todo added" and "Todo deleted" didn't name the todo: fixed. They are now "Added: Buy oat milk" and "Deleted: Replace the hallway bulb".
- Heuristic Help 2 (no overdue explanation on the list page): not fixed.
- NIT: dark shots missing: fixed. list-768-dark, shell-*-dark and components-*-dark are present.
- NIT: possible second message stacked after Undo: fixed. undo/01 shows a single "Restored: Water the plants" flash.

BLOCKING
none

SHOULD FIX
- list-states-3-390.png, state 15, the message box at the top of the content.
  - Who it hurts: the tick-off user whose todo changed in another tab.
  - Problem: the message doesn't say which todo changed, and nothing marks "Pay council tax" (now "Due 20 Dec"). The user must re-scan up to 20 rows to find the one they tapped, then tap again.
  - Change: re-render at that row's fragment, put the R6 message directly above that row, and mark the changed value. GitHub's "this file changed" notice is the model: it points at the change.
- list-states-3-390.png, state 9, the flash "A list can hold at most 500 todos."
  - Who it hurts: the Undo user.
  - Problem: the flash doesn't say that the Undo failed or which todo was not restored. It also gives no next step, though 12 completed todos could be cleared.
  - Change: "Couldn't restore 'Replace the hallway bulb': a list can hold at most 500 todos. Clear completed to make room." Link "Clear completed" (Apple Reminders puts "Clear" next to the completed count).
- list-1440.png, the "New todo" form at the end of the open group.
  - Who it hurts: the desktop user adding a todo.
  - Cost: with the typical 8 todos the field starts at about 1,045 CSS px, below a 1440×900 viewport. At 20 todos it is about 2,030 px down, which means 1–2 uncounted scrolls per add on desktop.
  - flows.md places the form there on purpose and names phone as the add device, so this is not blocking.
  - Change: keep the form docked at all widths, or add a keyboard shortcut that focuses it, as Todoist's "q" quick-add does.
- add-todo/02-press-enter.png, the docked field after the reload.
  - Who it hurts: the phone user adding several todos in a row.
  - Problem: the field shows focus, but the frame cannot show whether the keyboard is up. Mobile browsers generally drop it on a full page load, so each further add costs 3 inputs, not 2.
  - Change: confirm this on a device. If the keyboard drops, record it in flows.md ("repeat add: 3 inputs, tap needed after reload") or accept it. Google Tasks keeps the keyboard up between tasks.

NITS
- list-states-4-390.png, state 12: the "Couldn't save. Try again." box overlaps the "› Due date" toggle at its right edge, so the toggle is partly covered.
- list-states-4-390.png, state 11: "Enter a date between 1 Jan 1900 and 31 Dec 9999" for "20/12/0026" is correct but doesn't suggest the obvious fix (2026).
- list-states-6-390.png, state 19: "Moved" is the only flash that doesn't name its item. "Moved: Pay council tax" would match the others.
- undo/01-tap-undo.png: "Restored:" reads as un-deleting. For an un-complete, "Open again: Water the plants" is clearer. The mockup itself flags this copy as an open question.
- list-390.png, row: the "⠿" handle and the "⋯" More button sit about 45 CSS px apart, centre to centre, at the right edge. One-handed thumbs will sometimes hit the handle. That is harmless (it shows the arrows), but it is noise.
- "› Due date" sits right of the "New todo" label on phone but under the field at 1440 (list-1440.png). It is a small placement inconsistency.
- The story frames live under shots/stories/<job>/, not stories/<job>/ as the brief says. I read them from there.

Questions skipped: delegated run
VERDICT: approve
