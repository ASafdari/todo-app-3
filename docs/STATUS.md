# Status

<!-- Injected into every session (and after compaction) by the SessionStart hook.
     Keep everything but the Slices table under ~30 lines. Claude updates it
     when phase, decisions or next step change. It holds the current state,
     not the history: an answer goes into the spec, the design or the rounds
     file, and here it leaves one line. -->

- **Phase:** ui-design
- **State:** in progress
- **Feature:** todo-app-3 · spec `docs/spec.md` · design `docs/design.md`
- **Approvals:** Spec 2026-12-07 · UI foundation pending · Design pending
- **Slice:** -
- **Repo setup:** bare
  <!-- bare: `factory` wrote the first files. full: the /repo-setup pass ran
       (commands, settings, Stop hook, CI); /build runs it when this isn't full. -->
- **Next command:** `/ui-design`
  <!-- read by `factory`: the slash command the next session starts with.
       Leave it on the current phase until that phase is approved. `none` when
       the next step is mine (merging PRs, a decision). -->
- **Next step:** foundation (steps 8–12): tokens from direction A, components, shell, reference screen

## Slices
<!-- One row per slice of docs/design.md's slice map, written by /design. A
     cell holds a date, `-` (not yet) or `n/a`. Build: the PR and open |
     merged, with the reviewer's verdict while open. Open slice PRs are
     stacked: merge in order, `/build restack` after each merge. -->
| # | Slice | Screens | Design | Build | Test | Deployed |
|---|---|---|---|---|---|---|

## Open decisions
- none

## Late questions
<!-- One line each, also once answered: add the date and the file that holds
     the answer. `/retro` reads them and then removes the answered ones. -->
- Keycloak sign-in/registration theme: owner wants it themed (gate 1, 2026-12-13); spec has no AC for it. Spec change needed: scope, which pages, and how the theme is deployed (product owner). Phase that should have caught it: spec

## Notes that must survive
<!-- Delete a note, a blocker or an open decision when it no longer holds. -->
- Branch: docs/ui-design-todo-pilot on main (not pushed; spec commits are its first two)
- Stale `.git/config.lock` blocks writing upstream config; `git push -u` may fail on it
