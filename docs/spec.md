# Todo pilot: Specification

Status: Approved 2026-12-07  ·  UI: yes  ·  Owner: Owner

## Problem
The delivery "factory" (spec → design → build → test → deploy, with Claude Code
skills, CI gates, Docker Compose and observability) hasn't been run end to end on
a real app. Without a small but complete app to run it on, gaps in the process
and the templates only show up on real projects, where they cost more. The
"user" of this pilot is the team running the factory. The app's end users are
people keeping personal todo lists.

## Goals
- A working, self-hosted todo app that covers auth (OIDC with back-channel
  logout), CRUD with per-user isolation and optimistic concurrency, bulk actions,
  a scheduled background job, observability and health checks, through every
  factory phase.
- Every acceptance criterion below is traced to an automated test.
- Every form works without JavaScript (progressive enhancement).

## Non-goals
- Sharing lists between users.
- Email or push notifications, including for overdue todos.
- Mobile apps, and a public or third-party API.
- Deleting the Keycloak account itself. Only the app's data is deleted (AC-062).
- Automatically purging data of users deleted in Keycloak (see AC-064).
- An availability SLO, alerting, multi-instance deployment or horizontal scaling.

## Users and context
- **User:** a person with a Keycloak account in the app's realm, managing their
  own lists. Users never see each other's data.
- **Operator:** runs the Compose stack and has database access.
- **Platform:** web, responsive from 360 px wide. Last 2 versions of Chrome,
  Firefox, Safari and Edge, desktop and mobile.
- **Environment:** self-hosted with Docker Compose: the app, Postgres, Keycloak
  and an OpenTelemetry collector. Single instance.

Clients of the system: web UI only.

## Acceptance criteria

### Shared rules
Every AC below follows these rules.

- **R1 Text rule.** For list names and todo titles, the input is normalised to
  Unicode NFC, then leading and trailing Unicode whitespace is trimmed. If the
  result contains a control character (Unicode category Cc, including line
  breaks and tabs), it is rejected with "Remove line breaks and control
  characters." After trimming, the length must be 1–200 code points. Otherwise
  it is rejected with "Enter 1–200 characters." Duplicate list names and
  duplicate todo titles (within a list) are allowed.
- **R2 Form error.** A rejected submit re-renders the same form with the user's
  input kept and an inline error next to the field. Nothing is saved.
- **R3 Ownership.** Every read and write is scoped to the signed-in user. A list
  or todo id that doesn't exist, or belongs to another user, gets 404 Not Found,
  with the same response in both cases. The one exception is in R6.
- **R4 No-JS.** Every action works as a plain HTML form post with JavaScript
  disabled. A successful submit ends in a redirect (POST/redirect/GET).
  Validation errors, limit errors, stale versions and stale re-confirmations
  re-render in the POST response instead, with the input kept. JavaScript only
  adds drag to reorder (AC-041) and disables submit buttons while a submit is in
  flight. Every action still does a full POST and page load; nothing updates in
  place.
- **R5 After submit.** A successful POST redirects to the page the user acted
  from and shows a one-time flash message naming what happened (e.g. "List
  created", "3 todos deleted"). The redirect carries the affected item's
  fragment (`#todo-<id>`, `#list-<id>`, or `#add` after a create), and the
  flash renders directly above that item, so both are in view after a no-JS
  submit. Actions with no surviving item (bulk actions, deletes without Undo)
  return to the top of the page:
  - confirmation steps (AC-030, AC-032) and any separate edit page return to
    their list
  - `?showDone=1` is kept on the redirect if the user had it
  - Delete list (AC-015) and Delete my data (AC-062) state their own
    destinations
- **R6 Versions (optimistic concurrency).** Each list, each todo and the user's
  settings have their own version. There are also two collection versions:
  - each list's contents version changes when its todos are created, deleted,
    reordered or changed
  - the user's lists-order version changes when their lists are created,
    deleted or reordered
  Moves change only a collection version, never the moved items' own versions.
  The overdue flag is derived state: setting or clearing it (by the job, a
  timezone change or a write) never changes any version.
  Every form that writes a list, todo or setting carries the version it was
  rendered with:
  - rename list, and edit, toggle and delete todo carry that item's version
  - todo moves, Delete list and the bulk actions carry the list's contents
    version
  - list moves carry the lists-order version
  - Settings carries the settings version
  Delete my data carries none.
  If the version no longer matches, nothing changes and the page re-renders with
  current data and the message "Someone changed this in another tab. Compare with the current values below, then save again."
  A text field keeps the user's input, with "Current value: …" shown beside it,
  and resubmitting uses the new version. If the user's own item no longer
  exists, but the list in the route still exists and belongs to them, they are
  redirected to that list (or the overview, for a deleted list) with "That item
  no longer exists." Otherwise R3 applies (404).
- **R9 Return-to.** Every form carries a return-to field holding the path of the
  page it was on. Only same-origin paths starting with a single `/` are
  accepted, and any other value falls back to the overview.
- **R7 Failure.** If saving fails (for example the database is unreachable),
  nothing of that action is saved. If the action was a form with user input
  (create or rename a list, create or edit a todo, change the timezone), the
  page the user came from re-renders with that form open, their input kept,
  and "Couldn't save. Try again." Otherwise the user sees an error page that
  names the action and the item that weren't saved, with a link back to the
  page they came from, a "Try again" button that re-sends the same POST
  (same fields and versions, so R6 still applies), and a "Reference: <trace
  id>" line carrying the request's OpenTelemetry trace id (an id only, AC-063).
- **R8 Public routes.** Only these work without signing in: `/health/live`,
  `/health/ready`, the signed-out page, and the OIDC callback and back-channel
  logout endpoints. Every other route requires a session.

### Accounts and sessions
- **AC-001** Sign in
  Given a signed-out visitor / When they open a route that isn't public (R8) /
  Then they are redirected to Keycloak sign-in, and after signing in they land
  on the page they requested (for a GET). For a POST, see AC-007.
- **AC-002** Self-registration
  Given a visitor on the Keycloak sign-in page / When they use "Register" and
  complete it / Then they are signed in to the app with an empty overview (no
  lists). Keycloak shows any registration errors, and no app user is created
  until registration succeeds.
- **AC-003** App user from the ID token
  Given a Keycloak user signing in / When the sign-in completes / Then the app
  user keyed by their Keycloak subject is created if missing (timezone =
  `APP_DEFAULT_TZ`). Their username (`preferred_username`), display name and
  email (optional, may be absent) are updated from the ID token on every
  sign-in.
- **AC-004** Header identity
  Given a signed-in user / When any page renders / Then the header shows their
  initials, from the stored display name, or the first two characters of the
  stored username if there is no display name, with "Signed in as <display
  name or username>" as its accessible name; the initials link to Settings;
  and the header has a "Sign out" action.
- **AC-005** Sign out
  Given a signed-in user / When they choose "Sign out" / Then the app session in
  this browser ends first, then the Keycloak SSO session ends (RP-initiated
  logout), and they land on the signed-out page. App sessions in other browsers
  are not ended by this action, except through AC-006 for sessions tied to the
  same Keycloak session. If Keycloak is unreachable, the user still lands on the
  signed-out page with "You may still be signed in to Keycloak." and a "Try
  signing out again" action that retries the Keycloak logout.
- **AC-006** Back-channel logout
  Given a user signed in to the app / When their Keycloak session ends outside
  the app (admin logout, or sign-out from another client of the realm) and
  Keycloak calls the back-channel logout endpoint / Then the app session tied to
  that Keycloak session ends, and the user's next request redirects to sign-in.
  An invalid or failed back-channel call is logged as an error and changes
  nothing. Keycloak's own retry behaviour applies.
- **AC-007** Expired session
  Given a user whose Keycloak session has ended by idle timeout (realm default
  30 min) or max lifetime (realm default 10 h) / When they make any request /
  Then they are redirected to sign-in. Afterwards they return to the requested
  page for a GET, or for a POST to the page in the form's return-to field (R9). Form
  input from the expired request is not kept, and nothing is saved.
- **AC-008** Server-side refresh
  Given a signed-in user whose access token has expired but whose Keycloak
  session is still valid / When they make a request / Then the server refreshes
  the tokens and the request succeeds without any visible redirect. If the
  refresh fails, AC-007 applies.

### Lists
- **AC-010** Overview
  Given a signed-in user / When they open the overview / Then they see only
  their own lists in their manual order (AC-040). Each shows its name, its count
  of open todos, and its count of overdue todos when that is above 0.
- **AC-011** Create list
  Given a signed-in user with fewer than 50 lists / When they submit a name that
  meets R1 / Then the list is created at the bottom of their lists, and they stay
  on the overview with "List created: <name>".
- **AC-012** List count limit
  Given a user with 50 lists / When they submit a new list / Then nothing is
  created, and the form shows "You can have at most 50 lists." While the user
  has 50 lists, the overview shows that message with the form disabled before
  anything is typed; the server check still applies. The limit is
  enforced atomically, so concurrent creates can never exceed it.
- **AC-013** Invalid list name
  Given a signed-in user / When they submit a list name that breaks R1 / Then
  the form shows the R1 error and nothing is saved.
- **AC-014** Rename list
  Given a user's list / When they submit a new name that meets R1 with a current
  version (R6) / Then the list shows the new name. Its todos and position don't
  change. The flash reads "List renamed to <name>". An invalid name behaves as in AC-013, and a stale version as in R6.
- **AC-015** Delete list
  Given a user's list holding N todos / When they choose "Delete list" / Then a
  confirmation step shows the list name and "N todos will be deleted", and
  Cancel leaves everything unchanged. On Confirm with a current list contents version,
  the list and all its todos are deleted in one transaction (all or nothing),
  and the user lands on the overview with "List deleted: <name>". If the version is
  stale, the confirmation step re-renders with the new count and "This list
  changed. Review and confirm again." This can't be undone.

### Todos
- **AC-020** View list
  Given a user's list / When they open it / Then they see its open todos in
  manual order (AC-040). Each shows its title, due date (if set), done state
  and an "overdue" badge when flagged (AC-051). Done todos are collapsed (AC-027).
  When the list has done todos but no open ones, the open area shows a short
  message saying everything is done.
- **AC-021** Create todo
  Given a list with fewer than 500 todos (open and done counted together) /
  When the user submits a title that meets R1, and optionally a due date
  (AC-023) / Then the todo is created as not done, at the bottom of the list,
  and flagged overdue immediately if AC-050 holds.
- **AC-022** Todo count limit
  Given a list with 500 todos (open and done) / When the user submits a new todo
  / Then nothing is created, and the form shows "A list can hold at most 500
  todos." While the list holds 500 todos, the list page shows that message
  with the form disabled before anything is typed; the server check still
  applies. The limit is enforced atomically, so concurrent creates can never
  exceed it.
- **AC-023** Due date rule
  Given the create or edit todo form / When the due date is not a calendar date
  `YYYY-MM-DD` with a year from 1900 to 9999 / Then the form shows "Enter a date
  between 1 Jan 1900 and 31 Dec 9999." and nothing is saved. Past dates are
  allowed, and the due date may be left empty.
- **AC-024** Edit todo
  Given a user's todo / When they submit a changed title and/or due date
  (including clearing the due date) with a current version / Then the todo shows
  the new values, its overdue flag is re-evaluated by AC-050 in the same
  transaction, and its position and done state don't change. Invalid input
  behaves as in AC-013 or AC-023, and a stale version as in R6.
- **AC-025** Complete and uncomplete
  Given a user's todo / When they submit the done form, which posts the target
  state (done = true or false) and the todo's version / Then the todo takes that
  state, its overdue flag is re-evaluated by AC-050 in the same transaction, and
  its position doesn't change. After completing a single todo, the flash
  offers "Undo" (AC-029); uncompleting and Mark all done offer none.
  Resubmitting the same target state with the
  updated version changes nothing; resubmitting with the old version behaves as
  in R6.
- **AC-026** Delete todo
  Given a user's todo / When they choose "Delete" with a current version / Then
  it is deleted immediately, with no confirmation, and the flash offers "Undo"
  (AC-029). A stale version behaves as in R6.
- **AC-029** Undo delete or complete
  Given the flash right after deleting a todo, or after completing a single
  todo (AC-025) / When the user chooses "Undo" before any other action / Then
  a deleted todo comes back with its title, due date, done state and old
  position, and a completed todo becomes open again in the same position; in
  both cases its overdue flag is re-evaluated by AC-050 and it gets a new
  version. Undo has no timer: it is offered only in that flash, and it
  expires as soon as the user makes any other change (in any tab) or loads
  another page, so the flash is never shown again. A late or repeated Undo
  changes nothing and shows "This can no longer be undone." If the list
  meanwhile holds 500 todos, a deleted todo is not restored and the flash shows
  the AC-022 message. Works without JS (a form post, R4).
- **AC-027** Collapsed done todos
  Given a list with N > 0 done todos / When the user opens it / Then the done
  todos are hidden behind a "Show N completed" link. Following the link
  (`?showDone=1`, works without JS) shows them in a separate "Completed" group
  below the open todos, in their manual order among themselves, with a "Hide N
  completed" link. The state isn't remembered: every new visit without the
  parameter is collapsed again. Open and done todos share one manual order, so
  uncompleting a todo puts it back in its old position among the open ones
  (AC-025).
- **AC-028** Creates are not de-duplicated
  Given a create list or create todo form / When it is submitted twice / Then
  two items are created. With JavaScript enabled, the submit button is disabled
  while a submit is in flight; on a confirmation page (AC-030, AC-032, AC-015,
  AC-062) Cancel is disabled too.

### Bulk actions
- **AC-030** Mark all done
  Given a list with N ≥ 1 open todos / When the user chooses "Mark all done" /
  Then a confirmation step shows "Mark N todos as done?", and Cancel changes
  nothing. On Confirm with a current list contents version, every open todo in the list
  becomes done in one transaction (all or nothing): positions don't change and
  overdue flags are cleared. If the version is stale, the confirmation step
  re-renders with the new N and "This list changed. Review and confirm again."
  If the new N is 0, the user is instead redirected to the list with "Nothing
  left to mark done."
- **AC-031** Mark all done with nothing open
  Given a list with no open todos / When the user views the list / Then "Mark
  all done" is not offered.
- **AC-032** Clear completed
  Given a list with N ≥ 1 done todos / When the user chooses "Clear completed" /
  Then a confirmation step shows "Delete N completed todos from '<list>'?", and Cancel changes
  nothing. On Confirm with a current list contents version, every done todo in the list
  is deleted in one transaction (all or nothing). If the version is stale, the
  confirmation step re-renders with the new N and "This list changed. Review and
  confirm again." If the new N is 0, the user is instead redirected to the list
  with "Nothing left to clear." This can't be undone.
- **AC-033** Clear completed with nothing done
  Given a list with no done todos / When the user views the list / Then "Clear
  completed" is not offered.

### Ordering
- **AC-040** Manual order
  Given the user's lists on the overview, or the open todos or the shown
  "Completed" group in a list / When the user chooses "Move up" or "Move down"
  on an item with a current version (R6) / Then the item and its nearest
  neighbour in the same group in that direction exchange positions, and the new
  order persists. Todos of the other group between them keep their positions.
  Move up is not offered on the first item of a group, and Move down not on the
  last. Drag (AC-041) also stays within one group.
- **AC-041** Drag to reorder (JavaScript only)
  Given JavaScript is enabled / When the user drags an item to a new position /
  Then the order persists as if they had used repeated Move up/down, under the
  same version check. Without JavaScript, AC-040 still works.

### Overdue
- **AC-050** Overdue rule
  A todo is overdue when it is not done, it has a due date, and the current date
  in its owner's timezone is later than that due date. A todo due today is not
  overdue. Every write that changes a todo's due date or done state, or the
  owner's timezone, re-evaluates this rule for the affected todos in the same
  transaction, and stores the result as the todo's overdue flag. The badge
  (AC-020) and the overview count (AC-010) show the stored flag, never a live
  evaluation. A lag of up to 15 minutes after midnight in the owner's timezone
  is accepted.
- **AC-051** Overdue job
  Given open, unflagged todos with a due date / When the scheduled job runs
  (every 15 minutes) / Then each run checks all of them, so todos missed during
  downtime or a failed run are caught. Those meeting AC-050 are flagged overdue.
  A flag is only written if the todo is still open at write time, so a todo
  completed at the same moment is never flagged. Flagging changes no version
  (R6).
- **AC-052** Job failure isolation
  Given the job is processing users / When updating one user's todos fails /
  Then that user's changes roll back, an error is logged with its trace, and the
  run continues with the other users. The next run retries.
- **AC-053** Job is idempotent
  Given the job runs twice in a row, or overlaps with a previous run / Then the
  flags end up the same as after a single run.

### Settings and personal data
- **AC-060** Timezone setting
  Given a signed-in user on Settings / When they pick a timezone and save with a
  current settings version / Then their timezone is stored, and their todos'
  overdue flags are recomputed in the same transaction (AC-050). With JS, a
  "Use <zone>" button selects the browser's timezone
  (`Intl.DateTimeFormat().resolvedOptions().timeZone`) when it is one of the
  options; it only fills the select, and Save still stores it. The button is
  hidden when the browser's zone is already the saved one. Without JS there
  is only the select. Settings has a "Back to lists" link to the overview, and
  its hint says when existing overdue badges change.
  Options: the canonical zone names the Node runtime reports
  (`Intl.supportedValuesOf('timeZone')`). Default for a new user:
  `APP_DEFAULT_TZ`. Value on a fresh install: `UTC`.
- **AC-061** Invalid timezone
  Given the Settings form / When a value not in that list (including aliases such
  as `US/Eastern`) is submitted / Then the form shows "Choose a timezone from
  the list." and the stored timezone doesn't change.
- **AC-062** Delete my data
  Given a signed-in user on Settings / When they choose "Delete my data" /
  Then a confirmation step lists what will be removed (all lists, todos and
  settings), and Cancel returns to Settings unchanged. On Confirm, all of the
  user's app data and all of their app sessions in every browser are deleted
  in one transaction. No version check applies. They are then signed out of
  Keycloak as in AC-005 and land on the signed-out page with "Your data was
  deleted." Other browsers' next request redirects to sign-in. Their Keycloak
  account remains. If they sign in again, they start fresh (AC-003).
- **AC-063** No content in telemetry
  Given any request or job run / When logs and traces are emitted / Then they
  contain only ids (internal user, list and todo ids, and the Keycloak subject),
  never list names, todo titles, display names, emails or tokens.
- **AC-064** Operator deletes an orphaned user
  Given a user whose Keycloak account was deleted / When the operator runs the
  documented command with that Keycloak subject / Then all of that user's app
  data and sessions are deleted in one transaction, with exit code 0. If the
  subject still exists in Keycloak, the command refuses with exit code 1 and
  deletes nothing. If the subject has no app data, it reports "no data" with
  exit code 0. The README documents the command.
- **AC-065** Invalid default timezone
  Given `APP_DEFAULT_TZ` is set to a value not in the AC-060 list / When the app
  starts / Then it logs an error naming the variable and exits without serving
  requests.

### Isolation
- **AC-070** Other users' data
  Given user A, and a list or todo belonging to user B / When A requests,
  submits to or reorders it by id / Then nothing changes and A gets 404 Not
  Found, the same response as for an id that doesn't exist.

### Operations
- **AC-080** Liveness
  Given the app process is running / When `GET /health/live` is called /
  Then it returns 200 without checking any dependency.
- **AC-081** Readiness
  Given the app is running / When `GET /health/ready` is called / Then it
  returns 200 if Postgres is reachable, and 503 otherwise. Keycloak is not
  checked.
- **AC-082** Traces
  Given the local Compose stack / When a user loads a page or submits a form,
  or the overdue job runs / Then a trace for it appears in the OpenTelemetry
  collector, with spans for the HTTP request (or job run) and its database
  calls.
- **AC-083** Logs
  Given the local Compose stack / When the app logs / Then the log records reach
  the OpenTelemetry collector, correlated to the active trace id where one
  exists.

## Actions

| Action | Changes | Undo | Bulk form | On failure | Related data | Who else sees it | ACs |
|---|---|---|---|---|---|---|---|
| Register | Keycloak account; the app user on first sign-in | Not in the app (account stays) | none | Keycloak shows the error; no app user | none | nobody | AC-002, AC-003 |
| Sign in | App session; name and email updated | Sign out | none | Stays signed out; Keycloak shows the error | First sign-in creates the app user | nobody | AC-001, AC-003 |
| Sign out | Ends this browser's app session, then the Keycloak session | Sign in again | none | App session still cleared; "You may still be signed in to Keycloak." with "Try signing out again" | Other browsers' sessions: only via back-channel | nobody | AC-005 |
| Back-channel logout (system) | Ends the app session tied to that Keycloak session | Sign in again | none | Logged as an error; nothing changes | none | nobody | AC-006 |
| Token refresh (system) | Session tokens | n/a | none | Treated as expired → sign-in | none | nobody | AC-007, AC-008 |
| Create list | New list at the bottom | Delete the list | none | Nothing saved; form re-renders with input kept (R7) | none | nobody; lists are personal | AC-011–013, AC-028 |
| Rename list | List name | Rename again | none | Nothing saved; stale version → R6 | Todos unchanged | nobody | AC-014 |
| Delete list | Removes the list and its todos | Confirm first; not reversible | none | All or nothing; stale → re-confirm | All its todos deleted | nobody | AC-015 |
| Reorder list | List position | Move back | none | Order unchanged; stale → R6 | none | nobody | AC-040, AC-041 |
| Create todo | New todo at the bottom; overdue flag if past | Delete it | none | Nothing saved; form re-renders with input kept (R7) | Overview counts | nobody | AC-021–023, AC-028 |
| Edit todo | Title and/or due date; overdue re-evaluated | Edit again | none | Nothing saved; stale → R6 | Overview counts | nobody | AC-024 |
| Complete / uncomplete | Done state (target state); overdue re-evaluated | Complete: Undo in the next flash (AC-029); otherwise toggle again | Mark all done (complete only) | Unchanged; stale → R6 | Overview counts | nobody | AC-025 |
| Delete todo | Removes the todo | Undo in the next flash, until any other action or page load (AC-029); no confirmation | Clear completed (done only) | Nothing deleted; stale → R6 | Overview counts | nobody | AC-026, AC-029 |
| Reorder todo | Todo position within its group (open, or shown completed) | Move back | none | Order unchanged; stale → R6 | The other group keeps its positions | nobody | AC-040, AC-041 |
| Show/hide completed | Nothing stored (URL only) | Reload without the parameter | none | n/a | none | nobody | AC-027 |
| Mark all done | All open todos in a list → done | Confirm first; then uncomplete one by one | Is the bulk form (all, per list) | All or nothing; stale → re-confirm | Overdue flags cleared | nobody | AC-030, AC-031 |
| Clear completed | Deletes all done todos in a list | Confirm first; not reversible | Is the bulk form (all, per list) | All or nothing; stale → re-confirm | none | nobody | AC-032, AC-033 |
| Change timezone | User timezone | Change again | none | Nothing saved; stale → R6 | Overdue flags recomputed in the same transaction | nobody | AC-060, AC-061 |
| Delete my data | Deletes all the user's app data and sessions | Confirm first (Cancel → Settings); not reversible | Is the bulk form | All or nothing | Lists, todos and settings deleted; signed out everywhere | The user's other browsers: sign-in on next request | AC-062 |
| Overdue job (system) | Sets overdue flags (no version change) | n/a (re-evaluated each run) | All open, unflagged todos with a due date | Per-user rollback, logged; next run retries | none | The owner, on next page load | AC-050–053 |
| Operator purge | Deletes an orphaned user's app data and sessions | Not reversible | One user per run | All or nothing; refuses if the Keycloak account still exists | All their data | nobody | AC-064 |

## Quality scenarios
- **QS-001** performance
  Stimulus: a signed-in user loads a page or submits a form · Environment: local
  Compose stack, 100 users, each with 50 lists × 500 todos · Response: served
  without degradation · Measure: server-side p95 < 300 ms over 1,000 requests.
- **QS-002** performance
  Stimulus: the overdue job runs · Environment: the QS-001 data volume ·
  Response: it finishes before the next run · Measure: run duration < 60 s.
- **QS-003** security
  Stimulus: user A requests or submits to user B's list or todo ids ·
  Environment: any · Response: 404 per AC-070 · Measure: 0 of B's records read
  or changed, in an automated test that covers every route.
- **QS-004** security
  Stimulus: a POST without a valid session, or from a cross-site origin ·
  Environment: any · Response: rejected, nothing changed · Measure: 100% of
  state-changing routes covered by a test.
- **QS-005** accessibility
  Stimulus: every page, in each state the e2e tests cover · Environment: the
  supported browsers, at 360 px and 1280 px wide · Response: meets WCAG 2.2 AA ·
  Measure: 0 serious or critical axe violations in e2e.
- **QS-006** reliability
  Stimulus: JavaScript disabled · Environment: any supported browser ·
  Response: every AC except AC-041 passes · Measure: the e2e suite runs a no-JS
  project with 100% of those ACs passing.
- **QS-007** observability
  Stimulus: any user request or job run · Environment: local Compose stack ·
  Response: a trace and logs reach the collector · Measure: visible within 10 s.
- **QS-008** privacy
  Stimulus: an e2e run that creates lists and todos with marker text ·
  Environment: local Compose stack · Response: no content in telemetry
  (AC-063) · Measure: 0 occurrences of the marker text in the collector's
  exported logs and spans.

## Constraints
- Tier 1: a Next.js modulith (from the brief).
- Identity: Keycloak over OIDC. Local Keycloak runs in Docker Compose, with
  self-registration enabled in the realm.
- Self-hosted with Docker Compose. Telemetry goes to a local OpenTelemetry
  collector.
- Public GitHub repo: no secrets, real personal data or third-party assets
  committed.
- Deadline: none. The pilot is done when every phase has run once.

## Data and privacy
- Stored: the Keycloak subject id; username, display name and email (email
  optional; all refreshed from the ID token on every sign-in); timezone; and the
  user's lists and todos.
- Who may see it: only the user, through the app. Operators with database
  access.
- Retention: kept until the user chooses "Delete my data" (AC-062), or an
  operator purges an orphaned user (AC-064). There is no automatic purge. A
  deleted todo is kept only while its Undo is still possible (AC-029), and
  "Delete my data" removes it too.
- Logs and traces carry ids only (AC-063).
- No money or safety-critical data.

## Open questions
| # | Question | Owner | Blocks |
|---|---|---|---|
| — | none open | | |

Answered during the spec interview (2026-12-07): Q1 deadline → none. Q2 → ids
only in telemetry. Q3 → `UTC`. Q4 → 404. Q5 → Postgres only. Q6 → current
session, cleared locally first. Q7 → immediate recompute. Q8 → per-user
transactions. Q9 → version check on all bulk confirms. Q10 → target state, no
de-dupe. Q11 → optimistic versioning on every write. Q12 → flag on write.
Q13 → 1900–9999, past allowed. Q14 → the form's page. Q15 → same page + flash.
Q16 → done todos collapsed. Q17 → refresh each sign-in, name shown. Q18 →
manual operator step. Q19 → duplicate todo titles allowed.

Answered after spec-critic round 2 (2026-12-07):
- the overdue flag is derived and changes no version
- your own deleted item redirects when the parent list is yours, otherwise 404
- PRG on success only
- a stale text field keeps the input, with the current value shown
- Delete my data ends all sessions
- a stale bulk confirm with N = 0 redirects with a flash
- confirm and edit steps return to the list, keeping `showDone`
- JavaScript enhancement does full page loads
- a move exchanges only the two visible slots
- return-to accepts relative paths only
- the 50 and 500 limits are hard
- the purge refuses while the Keycloak account exists
- an invalid `APP_DEFAULT_TZ` stops startup
- Delete my data shows a message, has Cancel and no version check
- moves change only order versions
- the badge shows the stored flag
- the job re-checks all open todos
- the username is stored

## Changelog
- 2026-12-09 (approved by the product owner): gate 2 answers. R5: return to the
  item's fragment with the flash above it. R7: "Try again" re-post and a
  trace-id reference on the error page. AC-028: Cancel disabled in flight on
  confirmations. AC-060: hide "Use <zone>" when it equals the saved zone, "Back
  to lists" link, badge-timing hint. Copy: human dates in date errors, "List
  renamed to <name>", the stale-panel sentence.
- 2026-12-07: created from `prompt.md` and the spec interview.
- 2026-12-07: answered Q1–Q19 and the spec-critic round 1 findings; added R1–R8,
  AC-004, AC-008, AC-027, AC-028, AC-063, AC-064 and QS-008.
- 2026-12-07: answered the spec-critic round 2 findings; resolved the R3/R6 and
  R4/R2 contradictions; added R9 and AC-065.
- 2026-12-07: approved.
- 2026-12-08: gate 1 (UI) answers: delete gets Undo (AC-026, new AC-029, Actions
  row); shown done todos form a separate group that can be reordered (AC-027,
  AC-040, Actions row); retention note for undoable deletes.
- 2026-12-08: gate 2 (UI) answers: the header shows initials linking to
  Settings, with the name as the accessible name (AC-004); a list with every
  todo done shows a message in its open area (AC-020).
- 2026-12-08: UI review round 1 answers (Owner accepted all ten): a failed form
  save re-renders the form with the input kept (R7); "Try signing out again"
  when Keycloak is unreachable (AC-005); Undo after completing a single todo
  (AC-025, AC-029); limits shown with the form disabled before typing
  (AC-012, AC-022); "Use <zone>" browser-timezone button with JS (AC-060);
  "List created: <name>" (AC-011); Actions rows updated.
