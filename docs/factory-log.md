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
