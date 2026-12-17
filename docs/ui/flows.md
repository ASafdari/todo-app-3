# Flows: Todo pilot

Status: Approved
Flows approved 2026-12-13
Changed 2026-12-13 (owner, foundation round 1): sticky add form on phone and tablet; flashes name the todo; list actions shown in the band; reorder handle per row.
Changed 2026-12-13 (owner, gate 2): Delete, Edit and Move shown on each row (no More menu); due date set from a calendar icon beside the add field; flash "Open again: <title>" after undoing a tick-off.

<!-- One "## <job>" section per job in the spec: every job, not only the first
     slice's. `review` draws each section as a strip of step cards, so keep
     the numbered list in exactly this form, one step per line:
       n. what the user does | the input it costs | the state the screen is in after
     "none" is a valid input (the product did the step for them). -->

Shared facts (owner, 2026-12-13): phone-first, many short visits a day;
typical user has 3–8 lists with 5–20 open todos each; under 1 in 5 todos gets
a due date; ticking off is the most frequent job. Every action is a full form
post and page load that returns to the item's fragment with a flash above it
(R4, R5). Counting inputs: a tap, a typed field, or Enter each count as one.

The "Like" lines describe the public behaviour of shipped apps (not captured
here; Inspo holds only their marketing pages): Todoist, Apple Reminders,
Google Tasks.

## Tick off a todo
- Who, device, frequency: user · phone · many times a day
- Data: minimum 1 open todo, typical 5–20 open, maximum 500 in a list
- Budget: 2 inputs from the overview, 1 when already on the list · frequent
- Bulk path: Mark all done (its own job) for finishing a whole list; otherwise one tap per todo
- Screens: Lists overview, List (todos)
- Story: `stories/tick-off.json` (written with the job's slice)
- Like: Apple Reminders: a large empty circle leading each row, one tap fills it and the row stays put until the view refreshes; Google Tasks: a tap on the circle completes it, the task moves into a collapsed "Completed (N)" section and a snackbar offers Undo

### Steps
1. Taps a list on the overview | 1 tap | List page with open todos in manual order, completed collapsed
2. Taps the done control on a todo's row | 1 tap | Page reloads at that todo's position; the todo has left the open group, "Show N completed" counts it, flash "Done: <title>" with Undo above where it was

- Error path: stale version (changed in another tab) → the list re-renders with the R6 message and current data, the user taps again; database down → R7 error page with "Try again"
- Undo or cancel: Undo in the flash until any other action or page load (AC-029); later, uncomplete it from the Completed group (Show completed)

## Add a todo
- Who, device, frequency: user · phone · many times a day
- Data: title typically 2–6 words, maximum 200 code points; due date on under 1 in 5
- Budget: 3 inputs (field, type, Enter) on the list page; +2 with a due date · frequent
- Bulk path: n/a (each add is one todo; repeat adds keep the focus on the field after the reload at `#add`)
- Screens: List (todos)
- Story: `stories/add-todo.json` (written with the job's slice)
- Like: Google Tasks: an "Add a task" row at the top of the list, Enter saves and opens the next empty row; Todoist: a quick-add field where the date is optional and secondary to the title

### Steps
1. Taps the add field on the list page (pinned to the bottom of the viewport on phone and tablet, at the end of the open group from 1024 px) | 1 tap | Field focused, keyboard up; the date pill is shown
2. Types the title | 1 field | Title typed
3. Presses Enter or Add | 1 tap | Page reloads at `#add`; the new todo is the last open one, just above the form, flash "Added: <title>" above the form, field empty and ready for the next
4. (Only with a due date) taps the date pill (beside the field from 480 px; on phone it shows under the field while the add form has focus) and picks a date before step 3 | 2 inputs | Platform date picker opens; the picked date shows in the pill

- Error path: R1 or AC-023 error → the form re-renders with the input kept and the message beside the field; 500 todos → the form is disabled with "A list can hold at most 500 todos." before typing; save failed → form re-rendered with input and "Couldn't save. Try again."
- Undo or cancel: delete the new todo (with Undo); before submit, clear the field

## Check my lists
- Who, device, frequency: user · phone · many times a day (it is the landing page)
- Data: minimum 0 lists (first run), typical 3–8, maximum 50; open count 0–500 per list, overdue count shown only above 0
- Budget: 0 inputs (sign-in lands here) · frequent
- Bulk path: n/a
- Screens: Lists overview, App shell (header)
- Story: none (no input; covered by tick-off's first step)
- Like: Apple Reminders: lists as rows with a count on the right; Todoist: the sidebar's project list with counts

### Steps
1. Opens the app | none | Overview: lists in manual order, each with name, open count and overdue count when above 0

- Error path: session expired → Keycloak sign-in, then back to the overview (AC-007)
- Undo or cancel: n/a

## Create a list
- Who, device, frequency: user · phone or desktop · weekly at most; once at first run
- Data: name typically 1–3 words, maximum 200 code points; 0–50 lists
- Budget: 3 inputs (field, type, Enter) · setup
- Bulk path: n/a
- Screens: Lists overview
- Story: `stories/create-list.json` (setup job; written with the job's slice)
- Like: Apple Reminders: "Add List" at the foot of the lists, a name and it's created; Google Tasks: "Create new list" in the list switcher, a name dialog

### Steps
1. Taps the new-list field on the overview | 1 tap | Field focused (on first run it is the empty state's one action)
2. Types the name | 1 field | Name typed
3. Presses Enter or Create | 1 tap | Overview reloads at the new list, last in the order, flash "List created: <name>" above it

- Error path: R1 error → form re-renders with input kept; 50 lists → form disabled with "You can have at most 50 lists."; save failed → input kept, "Couldn't save. Try again."
- Undo or cancel: delete the list (confirmation)

## Fix a todo
- Who, device, frequency: user · phone or desktop · weekly
- Data: title up to 200 code points; due date set, changed or cleared
- Budget: 3 inputs (Edit, change one field, Save) · rare
- Bulk path: n/a
- Screens: List (todos), Edit todo
- Story: none (rare)
- Like: Todoist: tapping a task opens its detail with editable title and date; Apple Reminders: tap the title to edit in place, the "i" opens date details

### Steps
1. Taps Edit on the todo's row | 1 tap | Edit todo page with title and due date filled in
2. Changes the title or the date (or clears the date) | 1–2 fields | Values changed
3. Taps Save | 1 tap | Back on the list at the todo, flash "Todo updated" above it, overdue badge re-evaluated

- Error path: R1 or AC-023 error → re-rendered with input kept; stale → R6 message with "Current value: …" beside each field, Save again uses the new version
- Undo or cancel: Cancel returns to the list unchanged; after saving, edit again

## Delete a todo
- Who, device, frequency: user · phone · weekly
- Data: one todo at a time
- Budget: 1 input (Delete on the row) · rare
- Bulk path: Clear completed (its own job) for done todos
- Screens: List (todos)
- Story: none (rare)
- Like: Google Tasks: delete from the task detail, snackbar Undo; Apple Reminders: swipe left, Delete, no confirmation

### Steps
1. Taps Delete on the todo's row | 1 tap | List reloads at the top of the group, the todo is gone, flash "Deleted: <title>" with Undo

- Error path: stale → R6 message; already gone → "That item no longer exists."
- Undo or cancel: Undo in the flash until any other action or page load (AC-029); no confirmation step

## Undo a mistake
- Who, device, frequency: user · phone · weekly
- Data: the last single complete or delete only
- Budget: 1 input · rare
- Bulk path: n/a (bulk actions are confirmed instead)
- Screens: List (todos)
- Story: `stories/undo.json` (written with the job's slice)
- Like: Gmail and Google Tasks: an Undo in the snackbar right after the action; Todoist: Undo in the toast after completing

### Steps
1. Taps Undo in the flash | 1 tap | List reloads at the todo, back in its old position; flash "Open again: <title>" after a tick-off, "Restored: <title>" after a delete

- Error path: too late (another action or page load happened) → "This can no longer be undone."; list full at 500 → not restored, AC-022 message
- Undo or cancel: n/a

## Reorder todos or lists
- Who, device, frequency: user · desktop sometimes, phone rarely · weekly
- Data: typical 5–20 items in a group, maximum 500 todos or 50 lists
- Budget: 1 drag with JS; without JS 1 tap to show the arrows, then 1 tap per step · rare
- Bulk path: drag (JS, press and hold the reorder handle, phone or desktop) moves an item any distance in one input; without JS each step is one form post
- Screens: Lists overview, List (todos)
- Story: none (rare)
- Like: Apple Reminders: press and drag a row; Todoist: drag handle on hover (desktop), long-press drag on phone

### Steps
1. Presses and holds the item's reorder handle and drags it to the new place (JS) | 1 drag | Page reloads with the new order, flash "Moved: <title>"
2. Or taps the reorder handle | 1 tap | Move up / Move down arrows shown on that row
3. Taps Move up or Move down | 1 tap per step | Page reloads at the item in its new place, its arrows still shown for the next step

- Error path: stale order → R6 message and current order; the user moves again
- Undo or cancel: move it back
- Over budget because: without JS a move of k places costs 1 + k taps (AC-040 exchanges neighbours only); drag is the bulk path

## See and reopen completed todos
- Who, device, frequency: user · phone · weekly
- Data: 0–500 done todos; typical a handful between clears
- Budget: 2 inputs (Show N completed, then the done control) · rare
- Bulk path: n/a
- Screens: List (todos)
- Story: none (rare)
- Like: Google Tasks: a collapsed "Completed (N)" section at the bottom; Apple Reminders: "Show Completed" in the list menu

### Steps
1. Taps "Show N completed" | 1 tap | Same list with `?showDone=1`: a "Completed" group below the open todos, "Hide N completed"
2. Taps the done control on a completed todo | 1 tap | It returns to its old position among the open todos; Completed stays shown

- Error path: stale → R6 message
- Undo or cancel: complete it again; "Hide N completed" collapses the group

## Finish a whole list
- Who, device, frequency: user · phone · rare
- Data: N ≥ 1 open todos, typical 5–20
- Budget: 2 inputs (Mark all done, Confirm) · rare
- Bulk path: is the bulk path for completing
- Screens: List (todos), Confirm mark all done
- Story: none (rare)
- Like: Todoist: no one-tap "complete all" on a project; Google Tasks: none either; Apple Reminders: Select All, then Complete, in edit mode

### Steps
1. Taps "Mark all done" | 1 tap | Confirmation page: "Mark N todos as done?" with Confirm and Cancel
2. Taps Confirm | 1 tap | List reloads at the top, open area shows the everything-done message, flash names the count

- Error path: stale → the confirmation re-renders with the new N and "This list changed. Review and confirm again."; new N = 0 → redirect with "Nothing left to mark done."
- Undo or cancel: Cancel changes nothing; afterwards, uncomplete one by one (no Undo)

## Clear completed todos
- Who, device, frequency: user · phone or desktop · weekly
- Data: N ≥ 1 done todos
- Budget: 2 inputs (Clear completed, Confirm) · rare
- Bulk path: is the bulk path for deleting done todos
- Screens: List (todos), Confirm clear completed
- Story: none (rare)
- Like: Google Tasks: "Delete all completed tasks" in the list menu, with a confirm; Apple Reminders: "Clear" next to the completed count, with a choice of age

### Steps
1. Taps "Clear completed" | 1 tap | Confirmation page: "Delete N completed todos from '<list>'?"
2. Taps Confirm | 1 tap | List reloads at the top, "Show N completed" gone, flash names the count

- Error path: stale → re-confirm with the new N; new N = 0 → "Nothing left to clear."
- Undo or cancel: Cancel changes nothing; not reversible after Confirm

## Rename a list
- Who, device, frequency: user · phone or desktop · rare
- Data: name up to 200 code points
- Budget: 4 inputs (open rename, edit name, Save) · rare
- Bulk path: n/a
- Screens: List (todos), Rename list
- Story: none (rare)
- Like: Apple Reminders: "Show List Info" from the list menu, edit the name; Google Tasks: "Rename list" in the list menu

### Steps
1. Taps "Rename" on the list page | 1 tap | Rename page with the current name filled in
2. Edits the name | 1 field | Name changed
3. Taps Save | 1 tap | Back on the list, flash "List renamed to <name>"

- Error path: R1 error → input kept; stale → R6 with "Current value: …"
- Undo or cancel: Cancel returns unchanged; rename again

## Delete a list
- Who, device, frequency: user · phone or desktop · rare
- Data: a list holding 0–500 todos
- Budget: 2 inputs (Delete list, Confirm) · rare
- Bulk path: n/a
- Screens: List (todos), Confirm delete list
- Story: none (rare)
- Like: Apple Reminders: Delete List, then a confirmation naming the list; Google Tasks: "Delete list", with a warning that its tasks go too

### Steps
1. Taps "Delete list" | 1 tap | Confirmation page with the list name and "N todos will be deleted"
2. Taps Confirm | 1 tap | Overview, flash "List deleted: <name>" at the top

- Error path: stale → re-confirm with the new count and "This list changed. Review and confirm again."
- Undo or cancel: Cancel leaves everything unchanged; not reversible after Confirm

## Set my timezone
- Who, device, frequency: user · phone or desktop · once at setup, then rarely
- Data: one of ~400 canonical zone names; default `APP_DEFAULT_TZ`
- Budget: 3 inputs with JS (open Settings, "Use <zone>", Save); 4 without (open Settings, open select, pick, Save) · setup
- Bulk path: default changed by exception ("Use <zone>" fills the browser's zone)
- Screens: App shell (header), Settings
- Story: `stories/set-timezone.json` (setup job; written with the job's slice)
- Like: Google Calendar: a timezone select with a "use device timezone" option; Todoist: Settings, General, timezone select

### Steps
1. Taps the initials in the header | 1 tap | Settings with the current timezone and the badge-timing hint
2. Taps "Use <zone>" (JS; hidden when it equals the saved zone) | 1 tap | Select filled with the browser's zone
3. Taps Save | 1 tap | Settings reloads, flash confirms; overdue badges recomputed

- Error path: invalid zone (no-JS tampering) → "Choose a timezone from the list."; stale → R6 message
- Undo or cancel: change it again; "Back to lists" leaves unsaved

## Delete my data
- Who, device, frequency: user · desktop or phone · rare (once, if ever)
- Data: everything the user has: up to 50 lists × 500 todos, settings
- Budget: 3 inputs (Settings, Delete my data, Confirm) · rare
- Bulk path: is the bulk form
- Screens: Settings, Confirm delete my data, Signed out
- Story: none (rare)
- Like: Todoist: Settings, Account, Delete account, with a confirmation stating what goes; Google Tasks: none in-app

### Steps
1. Opens Settings from the header | 1 tap | Settings
2. Taps "Delete my data" | 1 tap | Confirmation listing what will be removed: all lists, todos and settings
3. Taps Confirm | 1 tap | Signed-out page: "Your data was deleted."

- Error path: save failed → R7 error page, nothing deleted
- Undo or cancel: Cancel returns to Settings unchanged; not reversible after Confirm

## Sign in, register and sign out
- Who, device, frequency: user · phone or desktop · once at setup; sign out rarely
- Data: Keycloak account; display name may be missing (initials from the username)
- Budget: sign-in is Keycloak's (not designed here); sign out 1 input · setup
- Bulk path: n/a
- Screens: App shell (header), Signed out
- Story: none (Keycloak pages are not ours)
- Like: any OIDC app: redirect to the identity provider, back to the page asked for

### Steps
1. Opens any page while signed out | none | Keycloak sign-in (or Register), then back on the page asked for; first run lands on the empty overview
2. Taps "Sign out" in the header | 1 tap | Signed-out page, with a sign-in link

- Error path: Keycloak unreachable on sign out → signed-out page with "You may still be signed in to Keycloak." and "Try signing out again"
- Undo or cancel: sign in again

## Recover from a change in another tab
- Who, device, frequency: user · any · rare
- Data: any versioned form
- Budget: 1 input (save again) · rare
- Bulk path: n/a
- Screens: every form screen (Edit todo, Rename list, Settings, List, Overview, confirmations)
- Story: none (rare)
- Like: Google Docs offline conflict notices; GitHub "this file changed since you started editing"

### Steps
1. Submits a form whose item changed elsewhere | none | Same page with current data, "Someone changed this in another tab. Compare with the current values below, then save again.", input kept, "Current value: …" beside text fields
2. Saves again | 1 tap | Normal success redirect and flash

- Error path: the item is gone → redirect to its list with "That item no longer exists."
- Undo or cancel: leave the page; nothing was saved
