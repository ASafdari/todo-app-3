# ux-critic · foundation · round 1

MUST PASS
1. effort within budget: pass. Measured in story.json: tick-off 1/1, add-todo 3/3, undo 1/1 (its setup frame counts 0 inputs). No step failed.
2. repetition handled: pass. None of the three jobs sets the same value on 3 or more items. Finishing a list has a bulk path ("Mark all done" in the List actions menu, shell-1440.png, Work band). flows.md says repeat adds keep focus on the field at `#add`. I could not see that in add-todo/02-press-enter.png (see BLOCKING 1).
3. really clickable: pass. Simulated steps: tick-off none, add-todo none, undo 1 ("setup-after-ticking-water-the-plants", 0 inputs). The rubric allows a simulated step only for a rare job; Undo is marked rare in flows.md, and scope.md declares this step.
4. typical data: fail (I could not verify it). Every story frame is a full-page capture of the whole list.html states gallery: 780×50306, 780×50322, 780×50468 and 780×50624 px. At that size each frame shows only 40 px wide, so I could not read the titles, due dates, flash text or focus in any step. The maximum case does appear elsewhere: components-1440.png has a 200-character todo title, and shell-390.png and shell-1440.png have a 200-character list name ("Weekend in Porto…") and a long display name. The list shots are captured the same way (list-390, list-768 and list-1440 are about 37,000–47,000 px tall) and are just as unreadable. So I cannot tell from evidence whether the storyboard uses 5–20 open todos. From the outline, the first section of the 390 frames looks like about 8 rows, but that is all I can say.
5. recovery: pass, on evidence from components-1440.png, which the storyboard frames do not show:
   - The Flash section has "Done: Water the plants · Undo", "Todo deleted · Undo", "This can no longer be undone", "That item no longer exists", "Couldn't save. Try again" and a 500-limit message.
   - The text input error is "Enter 1–200 characters", with the input kept.
   - The stale message comes with "Current value: Home chores".
   - The add form is disabled at the limit.
   - Delete list sits in red at the end of the List actions menu and goes to a confirmation panel (Confirmation panel section).
6. matches the category: fail.
   - Tick off vs Apple Reminders: as good. One tap on the leading circle.
   - Tick off vs Google Tasks: as good. The row moves into a collapsed "Show N completed" and the flash offers Undo.
   - Undo vs Google Tasks and Gmail: as good. One tap on Undo in the flash.
   - Add vs Google Tasks: worse. Google Tasks puts "Add a task" at the top of the list. Here the "New todo" field sits under the open todos. In the add-todo 390 frames the field starts at about y=112 of the 40-px display, roughly 1,090 CSS px down, against an 844 px phone viewport. That is already below the fold with about 8 todos, and at the typical 20 it would be about 1,100 px lower. Each add costs one or two scroll flicks that story.json doesn't count, because Playwright scrolls on its own. This is an estimate from the illegible frame; please confirm it with viewport frames.
   - Add vs Todoist: as good on the date. The due date stays folded and secondary. Worse on reach, because Todoist's quick-add can always be reached.

QUALITY
1. heuristics: 3/5. Total 29/40 (visibility 3, real-world match 4, control 3, consistency 3, error prevention 3, recognition 3, flexibility 2, minimalism 3, error recovery 3, help 2). The two under 3:
   - Flexibility 2. Enter is the only accelerator. On the no-JS path, Move up and Move down sit inside the row's "⋮" menu (components-1440.png, Todo row, "menu open": Edit / Move down / Delete). Each step of a move then costs 2 taps, but flows.md budgets "1 tap per step moved".
   - Help 2. Nothing on the list page explains when the overdue badge appears; flows.md says a todo due today is not overdue. The badge-timing hint lives only in Settings, which is a later round.
2. cognitive load: 4/5. The todo row has 4 elements (circle, title, due date, menu). The band has back, initials, Sign out and List actions. The List actions menu has 4 items, with Delete set apart and in red. Completed todos and the due date are folded away. Nothing has to be remembered from one screen to the next. I deducted for the add field being out of view, which hides something the frequent job needs.
3. defaults and order: 3/5. On a phone the page order runs against the frequent job: open todos come first and the add field after them, below the fold. The due date is folded, which suits under 1 in 5 todos having a date.
4. feedback: 3/5. Every action has a flash, and the buttons have an in-flight state (Buttons, "In flight"). Two problems:
   - The flash names the item for "Done: <title>" but not for "Todo added" or "Todo deleted" (components-1440.png, Flash). After a full reload, the user can't confirm which todo was affected.
   - I could not check from any story frame whether the flash actually appears where the user is looking.
5. personas: 3/5.
   - Casey (distracted, one-handed phone user, and also the product's own "many short visits" user): hesitates at add-todo step 1. The field is not on screen when the list opens, so they scroll to find it.
   - Jordan (first-timer): hesitates at the row's icon-only "⋮" when looking for Edit or Delete. Neither is visible on the row.
   - Sam (screen reader): hesitates after each tick-off reload. Nothing visible shows where focus lands or that the flash is announced. The circle's accessible name ("Mark <title> done"?) can't be read in any image.
   - Alex (power user): hesitates at the second add. No shortcut exists, and the focus retention after reload can't be confirmed in add-todo/02.

PREVIOUS FINDINGS
none (no previous verdict given)

BLOCKING
- stories/*/all frames and the list-*.png shots, whole image. Each is a full-page capture of the entire list.html gallery (780×50306 to 50624; list-1440 is 2880×47166), so no step's resulting state can be read. That covers the flash "Done: Water the plants", the focus kept on `#add`, the restored row after Undo, and the typical 5–20 rows. Change: capture each step at the 390×844 viewport, scrolled to the item acted on, or clip each step to the gallery section it acts in. Keep a full-page capture only for the default state.
- stories/add-todo/00-tap-new-todo.png, "New todo" field under the open rows (about 1,090 CSS px down with about 8 todos). This hurts the phone user adding a todo many times a day: 1–2 uncounted scrolls on every visit, more at 20 todos. Change: put the add form above the open todos, as Google Tasks does with "Add a task". If the new todo must stay "last open" (flows.md), make the flash name it ("Added: <title>"). Whether new todos go first or last is an ordering question for the owner. Re-measure on viewport frames.

SHOULD FIX
- shell-1440.png, Work band, "List actions" menu. Mark all done, Clear completed and Delete list each sit behind the menu, so each costs 3 inputs against flows.md's budget of 2 ("Mark all done, Confirm"; "Clear completed, Confirm"; "Delete list, Confirm"). Those jobs are judged in a later round, but the menu is part of this round's screen. Change: show "Clear completed" beside "Show N completed", as Apple Reminders puts "Clear" next to the completed count. Otherwise, update the budgets in flows.md with a reason.
- components-1440.png, Todo row, "⋮" menu with Move down. A no-JS move costs 2 taps per step against the budget of 1 per step. Change: put Move up/down directly on the row in the no-JS rendering, or record the overrun reason in flows.md.
- components-1440.png, Flash, "Todo added" and "Todo deleted". These don't name the todo, unlike "Done: <title>". Change: "Added: <title>" and "Deleted: <title>". Google Tasks' snackbar is the model for keeping these short.

NITS
- scope.md promises light and dark shots at 390, 768 and 1440, but list-768-dark, shell-*-dark and components-*-dark are not in the folder.
- Undo frame 01 grows the page by 146 px over the setup frame, but tick-off grew it by only 16 px. That may mean a second message is stacked after Undo. Check this once the frames are readable.

Questions skipped: delegated run
VERDICT: changes required
