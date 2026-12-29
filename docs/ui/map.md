# Screen map: Todo pilot

<!-- Every screen of the spec, written at step 1 and kept current. `review`
     and `/ui-design <n>` read this table by its column names.
     - File: relative to docs/ui/
     - Slice: filled by /design from its slice map; 0 is the foundation
     - Design: "-" (not designed), "shell", "reference", then
       "approved <date>" or "reference · approved <date>" -->

Every screen is server-rendered and works without JavaScript (R4), so
"loading" means a submit in flight: the button is disabled with JS, or a plain
page load without it. "Offline" is the browser's own error page: nothing
updates in place, so no in-app offline state exists. Every screen also gets
long text (200-code-point names and titles, R1), 200% text, dark mode and
390 / 768 / 1440 widths. Those aren't repeated per row.

| Screen | File | States | AC / QS ids | Jobs | Slice | Design |
|---|---|---|---|---|---|---|
| App shell (header) | `screens/shell.html` | signed in with display name; username only (first two characters as initials); long name | AC-004, AC-005, R8 | all | 0 | shell |
| Lists overview | `screens/overview.html` | default (lists with open and overdue counts); empty, first run (AC-002); flash "List created: <name>" above the new list; flash "List deleted: <name>"; create error (R1 messages); 50-list limit, form disabled with "You can have at most 50 lists."; save failed "Couldn't save. Try again." with input kept (R7); stale lists order (R6 message); "That item no longer exists." flash; move up/down (none on the first and last); drag handle (JS); submit in flight | AC-010–013, AC-040, AC-041, AC-028, R2, R5, R6, R7 | Check my lists; Create a list; Reorder lists | 1
| List (todos) | `screens/list.html` (default) + `screens/list-states-*.html` | default (open todos with due dates and overdue badges, "Show N completed"); completed shown (`?showDone=1`, "Completed" group, "Hide N completed"); empty list; all done (message in the open area); flash with Undo after delete or complete; Undo expired "This can no longer be undone."; Undo refused at 500 (AC-022 message); create error (R1, AC-023 date message); 500-todo limit, form disabled; stale version on a toggle, move or delete (R6 message); "That item no longer exists."; save failed with input kept (R7); Mark all done hidden with no open todos; Clear completed hidden with no done todos; move up/down per group; drag (JS); submit in flight | AC-020–029, AC-031, AC-033, AC-040, AC-041, AC-050, R5, R6, R7 | Add a todo; Tick off a todo; Undo a mistake; Reorder todos; Show completed | 1 | reference · approved 2026-12-17 |
| Edit todo | `screens/edit-todo.html` | default (title and due date); R1 error; AC-023 date error; stale version with "Current value: …" beside each field; save failed (R7); clearing the due date | AC-023, AC-024, R2, R6, R7 | Fix a todo | 3
| Rename list | `screens/rename-list.html` | default; R1 error; stale version with "Current value: …"; save failed (R7); flash on the list "List renamed to <name>" | AC-013, AC-014, R6, R7 | Rename a list | 4
| Confirm delete list | `screens/confirm-delete-list.html` | default (name, "N todos will be deleted"); N = 0; stale "This list changed. Review and confirm again." with the new N; in flight (Confirm and Cancel disabled) | AC-015, AC-028 | Delete a list | 4
| Confirm mark all done | `screens/confirm-mark-done.html` | default ("Mark N todos as done?"); stale with the new N; in flight | AC-030, AC-028 | Finish a whole list | 6
| Confirm clear completed | `screens/confirm-clear.html` | default ("Delete N completed todos from '<list>'?"); stale with the new N; in flight | AC-032, AC-028 | Clear completed todos | 6
| Settings | `screens/settings.html` | default (timezone select, hint on when overdue badges change, "Back to lists"); "Use <zone>" button (JS; hidden when it equals the saved zone); invalid timezone "Choose a timezone from the list."; stale settings version; save failed (R7); flash after save | AC-060, AC-061, AC-004, R6, R7 | Set my timezone | 2
| Confirm delete my data | `screens/confirm-delete-data.html` | default (lists what will be removed: all lists, todos and settings); in flight (Confirm and Cancel disabled) | AC-062, AC-028 | Delete my data | 7
| Signed out | `screens/signed-out.html` | default; "You may still be signed in to Keycloak." with "Try signing out again"; "Your data was deleted." | AC-005, AC-062, R8 | Sign out | 0 (+"Your data was deleted.": 7)
| Generic error | - (to design in `/ui-design 0`) | "Something went wrong. Try again." with "Reference: <trace id>"; reached when Postgres is down (any page or action, including Sign out: the user stays signed in) or when sign-in fails twice | R7 (spec line pending) | (any request that can't load the session or page) | 0
| Error page | `screens/error.html` | save failed for an action without user input: names the action and the item, link back, "Try again" (re-posts), "Reference: <trace id>"; long item name | R7, AC-063 | (any action that fails) | 1
| Not found | `screens/not-found.html` | 404, the same for a missing id and another user's id | R3, AC-070, QS-003 | (any) | 1

Keycloak sign-in and registration pages (AC-001, AC-002): the owner chose
to theme them (gate 1, 2026-12-13). The spec doesn't cover a theme yet, so
the screens are added once that spec change is answered (STATUS, Late
questions).
