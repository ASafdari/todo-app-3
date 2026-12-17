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
