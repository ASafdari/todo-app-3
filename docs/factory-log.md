# Factory log

## 2026-12-13 · /ui-design
- [blocked] `git switch -c docs/ui-design-todo-pilot origin/main` created the
  branch but didn't switch to it: `.git/config.lock` exists and the sandbox
  keeps `.git/config` read-only, so the upstream couldn't be written. A plain
  `git switch` worked. Avoided by: phase.md branching without `-c ... origin/<base>`
  tracking (e.g. `--no-track`).
- [rework] The first commit swept in the staged `docs/spec.md`; redone with
  a soft reset (unpushed). Avoided by: phase.md telling to unstage before the
  bare-files commit when the spec was staged by an earlier phase.
- [asked] The approved spec was never committed and had no PR; the spec phase
  End step hadn't run.

## 2026-12-17 · /ui-design (foundation, gate 2 and motion)
- [rework] A literal `<title>` in a mockup caption was parsed as an element and swallowed a state; `checks` passed it. Avoided by: `checks` flagging raw-text elements (`title`, `textarea`, `script`) inside `body` content.
- [budget] Foundation review ran 4 rounds (3 + 1 extra the product owner asked for); both reviewers still asked for changes at round 4, fixed without a round 5.
- [gap] Full-page captures draw fixed elements (the add dock) at the scroll position, and the components sheets are 29–49k px tall. Avoided by: capturing fixed elements once at the viewport, and splitting components.html sheets per section.
- [gap] `capture.cjs motion` only scrolls: page-load motion in one state needed a URL fragment, lost the first frames at 1440, and can't emulate reduced motion or dark mode. Avoided by: a `motion --load` mode that starts recording before navigation, with `--reduced-motion` and `--dark`.

## 2026-12-17 · /design
- [blocked] `git switch -c docs/design-todo-pilot origin/main` created the branch but didn't switch (`.git/config.lock` again); a plain `git switch` worked. Same fix as 2026-12-13, still not in phase.md.
- [blocked] Docker is unreachable from the sandbox, so the runtime-prerequisite check against the pinned Node image couldn't run; checked on local Node 26.15.0 instead and asked the product owner to run it.
- [gap] The runtime check found a spec contradiction: `Intl.supportedValuesOf('timeZone')` has no `UTC`, so AC-060's fresh-install value fails AC-065. Avoided by: /spec checking runtime-defined option lists against the runtime when the spec names one.
- [gap] QS-005 needs axe, which `tier1-versions.json` doesn't list; proposed `@axe-core/playwright` in the Dependencies table. Avoided by: adding it to the tier 1 list.
- [asked] Signed out page had no approved design but is in slice 0; `/ui-design 0` added before `/build 0`.
- [rework] Design-critic round 1: changes required (1 BLOCKING, 6 MAJOR, 9 MINOR). The blocking one, the overdue flag racing a timezone change, came from the sweep and the user writes each reading the zone without a lock. Avoided by: principles.md's concurrent-edits entry naming background jobs that write the same rows as users.
- [rework] The tier 1 template refreshes tokens under `SELECT … FOR UPDATE`, which holds a pool connection across a Keycloak call; the critic flagged it and the design deviates. Avoided by: nextjs-tier1.md refreshing without a lock when the realm keeps refresh-token rotation off.
- [asked] Sign out with no app session: the first answer (land on signed-out) left the Keycloak session alive on a shared computer; re-asked after the critic, now "still end Keycloak".
- [rework] Design-critic round 2: changes required. The one BLOCKING finding (per-deploy pg_dump with no retention) was already gone, because the product owner dropped the backup before the verdict came back. Fixed both MAJORs (sweep sizing, an overdue rule that covers every write) and the MINORs. Round 2 was the last round.
- [asked] Design-critic round 2 brought up Postgres-down behaviour for slice 0 (failed sign-in callback, Sign out). Open question 4 was widened, and the product owner chose a generic error page, a new slice 0 screen for `/ui-design 0`.
