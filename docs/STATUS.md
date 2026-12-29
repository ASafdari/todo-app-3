# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep everything but the Slices table under ~30 lines. Claude updates it
     when phase, decisions or next step change. It holds the current state,
     not the history: an answer goes into the spec, the design or the rounds
     file, and here it leaves one line. -->

- **Phase:** design
- **State:** approved 2026-12-29 (design, ADRs 0001–0006 Accepted)
- **Feature:** todo-app-3 · spec `docs/spec.md` · design `docs/design.md`
- **Approvals:** Spec 2026-12-07 · UI foundation 2026-12-17 · Design approved 2026-12-29
- **Slice:** -
- **Repo setup:** bare
  <!-- bare: `factory` wrote the first files. full: the /repo-setup pass ran
       (commands, settings, Stop hook, CI); /build runs it when this isn't full. -->
- **Next command:** `/ui-design 0`
  <!-- read by `factory`: the slash command the next session starts with.
       Leave it on the current phase until that phase is approved. `none` when
       the next step is mine (merging PRs, a decision). -->
- **Next step:** `/ui-design 0` (Signed out and Generic error pages), then `/build 0`

## Slices
<!-- One row per slice of docs/design.md's slice map, written by /design. A
     cell holds a date, `-` (not yet) or `n/a`. Build: the PR and open |
     merged, with the reviewer's verdict while open. Open slice PRs are
     stacked: merge in order, `/build restack` after each merge. -->
| # | Slice | Screens | Design | Build | Test | Deployed |
|---|---|---|---|---|---|---|
| 0 | Walking skeleton | shell, signed out, generic error | - | - | - | - |
| 1 | Lists and todos | overview, list, not found, error page (R7 named action) | - | - | - | - |
| 2 | Timezone and overdue job | settings | - | - | - | - |
| 3 | Edit, delete and Undo | edit todo, list (+undo, +500) | - | - | - | - |
| 4 | Manage lists | rename list, confirm delete list, overview (+50, +deleted) | - | - | - | - |
| 5 | Ordering | overview, list (+move, +drag) | - | - | - | - |
| 6 | Bulk actions | confirm mark done, confirm clear | - | - | - | - |
| 7 | Delete my data and purge | confirm delete data, signed out (+data deleted) | - | - | - | - |

## Open decisions
- Spec text edits pending (product owner, via `/spec`): AC-004 initials, AC-060 `UTC`, AC-005/AC-007 sign-out, R7 generic error page, AC-064 exit code 2, R8 `/auth/login` (design Open questions 1–4, 8)

## Late questions
<!-- One line each, also once answered: add the date and the file that holds
     the answer. `/retro` reads them and then removes the answered ones. -->
- Undo refused at 500 (AC-022): the spec text names neither the failed Undo nor the todo, and gives no way out; UX critic proposes "Couldn't restore '<title>': a list can hold at most 500 todos." + a Clear completed link (product owner). Phase that should have caught it: spec
- Keycloak sign-in/registration theme: owner wants it themed (gate 1, 2026-12-13); spec has no AC for it. Spec change needed: scope, which pages, and how the theme is deployed (product owner). Phase that should have caught it: spec
- Initials rule (AC-004): answered 2026-12-17, `docs/design.md` Decisions; spec edit pending. Phase that should have caught it: spec
- `UTC` missing from Node's timezone list (AC-060/AC-065): answered 2026-12-17, `docs/design.md` Decisions; spec edit pending. Phase that should have caught it: spec
- Sign out with no live session (AC-005/AC-007): answered 2026-12-17, revised the same day, `docs/design.md` Decisions; spec edit pending. Phase that should have caught it: spec

## Notes that must survive
<!-- Delete a note, a blocker or an open decision when it no longer holds. -->
- Branch: docs/design-todo-pilot on main
- Stale `.git/config.lock` blocks writing upstream config; `git push -u` may fail on it
