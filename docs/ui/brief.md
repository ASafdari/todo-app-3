# UI brief: Todo pilot

Status: Direction approved
Direction approved 2026-12-13: A · Sticky board
Spec: docs/spec.md · Track: product

<!-- Lines marked `ask` are asked in one AskUserQuestion batch. A gap stays
     `TBD (owner)`, never invented. -->

## Product
- What it is, in one sentence of the user's own words: a self-hosted app for
  keeping personal todo lists (spec, "Problem").
- Primary job of this UI: open a list and tick off or add todos, quickly.
- Audience: people keeping personal todo lists. Phone-first: many short visits
  a day (add, tick off); desktop sometimes, for tidying lists (owner,
  2026-12-13).
- Subject-matter vocabulary: lists, todos, due dates, overdue, done,
  completed, moving items up and down; the reference's sticky-note cards,
  tags as chips, tick marks.

## Feel
- Three adjectives it must feel like: playful, warm, tidy (owner).
- Three it must not feel like: corporate, clinical, cluttered (owner).
- Products whose UI the audience already knows and trusts: TBD (owner);
  gathered in `flows.md` per job.
- Existing brand assets: none; nothing to respect (owner).
- Product name: "Todo" for now, shown in the header (owner, 2026-12-13).

## Platforms and constraints
- Platforms: web (Next.js), responsive from 360 px (spec)
- Dark mode: yes, following the system setting; no in-app switch (owner, 2026-12-13)
- Flutter colour: n/a
- Languages and scripts: English (the spec's copy); others TBD (owner)
- Accessibility beyond WCAG 2.2 AA: none named; AA is measured by axe in e2e
  (QS-005)
- Every form works without JavaScript (R4); JS adds only drag to reorder and
  disabled submit buttons, so no in-place updates or client-side transitions
- Fonts: licence must allow commercial self-hosting (OFL or similar)

## Scope (from the spec)
See `map.md`: every screen with its states, AC ids, jobs and slice.

## References
- Mine: `references/dribble-1…5` (one Dribbble shot: stills plus an MP4).
  What the owner likes: "very playful and nice to look at". Notes per file in
  `references/sources.md`.
- Clusters (step 5): the references form one cluster. The owner chose to vary
  that one cluster into three directions (2026-12-13):
  - A: faithful: colourful outlined cards, the display face leading
  - B: calm: a single-column list, pastel only for lists and overdue
  - C: outline and lime: near-monochrome, colour kept for state
See `references/sources.md`. Per reference: file, URL, what it's for, mine or
gathered. At least 2 come from real products doing the same job.

## Budget
- Review rounds (ui-judge and ux-critic together): 3 for the foundation, 2 per
  slice (owner, default)
- Motion: none (owner)
- Stop rule: both reviewers approve, or the budget runs out; the rest goes to
  the gate as decisions

## Direction (after gate 1)
- Chosen: <name>
- Palette, type, layout idea and principle: see `directions/notes.md`
- What I changed in it:

## Motion spec (after the screens pass)
| Element | Trigger | Property | Duration token | Easing token | Reduced motion |
|---|---|---|---|---|---|
