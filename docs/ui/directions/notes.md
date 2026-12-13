# Directions: Todo pilot

All three are anchored to the owner's one reference cluster (`references/
dribble-1…5`, one Dribbble shot); the owner chose to vary it (2026-12-13).
They share its white ground, black outlines and pastel-plus-lime colour, and
differ in how the product is organised: the navigation model, where the add
form sits, how row actions are reached, and which data leads. Bar for all:
`dribble-4.webp`, middle phone (see `references/sources.md`).

Shared real content, the key screen: the List (todos) page for "Home", with
8 open todos, 1 overdue, 1 due today, 3 completed (collapsed); the user's
lists are Home, Groceries, Work, Weekend in Porto and Books to read. Today is
13 Dec 2026.

## A · Sticky board
Rationale: the reference taken at its word. Lists are pastel sticky notes
with black outlines, and the list page wears its note's colour.

- Principle: each list is a coloured note you pick up; the colour tells you where you are.
- Palette: Paper `#FFFFFF` (ground; dribble-4 canvas) · Ink `#000000` (text, 1.5 px outlines; dribble-2 card edges) · Lilac `#CBA6F7`, Mint `#A9F2A0`, Sky `#BDE3F8`, Peach `#FFD8A6` (one per list, cycling; dribble-3 cards) · Lime `#D4FF3F` (primary action and done fill; dribble-4 Confirm and active chip) · Alarm `#B3261E` (overdue text and badge outline; state colour, not from the reference)
- Type: Sofia Sans Extra Condensed 300 for display (list title 56/52 px phone, 72 px desktop; dribble-1 "Your Notes"), Urbanist 400/500/600 for everything else (16 px body, 14 px meta; dribble-3 card text). Scale 1.2 for UI steps; display is the only jump.
- Density and spacing: airy; rows 64 px min, 12 px gap between rows, 20 px page gutter on phone (dribble-4 middle phone's air).
- Shape language: outlined everything, 1.5 px black. Radii by hierarchy: note cards 24 px, rows 16 px, buttons 12 px, chips and badges pill. Soft long shadow only on the tilted notes (dribble-1).
- Layout idea: two pages, standard back navigation. Overview = a grid of tilted notes (2 columns phone, 4 at 1440), each with name, open count, overdue count. List page = full-bleed header band in the list's pastel with the display title, then open todos as outlined white rows, the add form at the end of the open group (where the new todo lands, AC-021), "Show 3 completed" below. Row actions (Edit, Delete, Move up, Move down) in a per-row "More" disclosure; list actions (Mark all done, Clear completed, Rename, Delete list) in one "List actions" disclosure in the band.
- Signature move: the list's note colour carries from the overview's tilted note into the list page's header band, so the list you opened is the colour you're in.
- Bar: equal dribble-4's middle phone in note craft (outline weight, radius, tilt no more than ±2°) and in its display-type confidence; the list page must keep its air with 8 real rows.

## B · Quiet column
Rationale: the reference's palette and type held back for a tool you open
twenty times a day. One column, no cards; colour only where it means something.

- Principle: the todos are the interface; colour marks a list and a state, never a container.
- Palette: Paper `#FFFFFF` · Ink `#000000` · Mist `#F5F0FC` (lilac-tinted second surface for the lists rail; from Lilac) · Lilac `#CBA6F7`, Mint `#A9F2A0`, Sky `#BDE3F8`, Peach `#FFD8A6` (list colour as a dot and the done ring fill; dribble-3) · Lime `#D4FF3F` (primary buttons only; dribble-4 Confirm) · Alarm `#B3261E` (overdue)
- Type: Urbanist only, 400/500/600/700 (dribble-3 card text), scale 1.2: 14 / 16 / 19 / 23 / 28 px; list title 28 px 700. The condensed display face is dropped on purpose: the column carries one voice.
- Density and spacing: medium; rows 56 px min, separated by space and a hairline, not boxes; 16 px gutter on phone.
- Shape language: almost no boxes. The done control is a 28 px outlined ring (inside a 44 px target); buttons 10 px radius with 1.5 px outline; badges pill.
- Layout idea: phone = overview page and list page, standard back link. 768 and up = two panes: a Mist rail with the lists (dot, name, open count, overdue count) on the left, the open list on the right, so switching lists is one tap. The add field leads the list, under the title (Google Tasks pattern); the open todos follow; "Show 3 completed" at the end. Tapping a todo's title opens Edit, which also holds Delete and Move; the done ring is the only control on the row besides the drag handle (desktop, JS).
- Signature move: the done ring fills with the list's own pastel and a black tick, so ticking off in Groceries is mint and in Home is lilac.
- Bar: equal dribble-4's whitespace and type crispness in a denser, cardless column; at 1440 the rail must read as calmly as the phone.

## C · Chip rail
Rationale: the reference's hashtag chips become the navigation: every list is
a chip, one tap apart, in black outline with lime for what's active.

- Principle: black line on white; lime means "this one", "now", or "done".
- Palette: Paper `#FFFFFF` · Ink `#000000` (2 px outlines; dribble-4 chips and + button) · Lime `#D4FF3F` (active chip, done fill, primary button; dribble-4) · Smoke `#F1F1F1` (filled chip ground for inactive counts; dribble-4 "Personal" select) · Peach `#FFD8A6` (due-date chip; dribble-3) · Alarm `#B3261E` (overdue)
- Type: Sofia Sans for text 400/500/700 (16 px body), Sofia Sans Extra Condensed 600 for the list title and chip labels (40 px title, 18 px chips); one superfamily, two widths (dribble-1's condensed display + a plainer grotesk than A's round face).
- Density and spacing: compact rows (52 px min, 44 px targets), 8 px gaps; chips 40 px tall.
- Shape language: thick 2 px outlines, pill chips, 12 px row radius, square-cornered 12 px "+" and Add buttons (dribble-4 "+"). No shadows.
- Layout idea: list page leads (the overview stays, but most visits switch lists from the rail). Top: header, then a horizontally scrolling rail of list chips with open counts (active list in Lime; overdue as a small Alarm count), then the list title with a "List actions" disclosure, the open todos, "Show 3 completed". The add form is a sticky bar at the bottom of the viewport on phone (CSS only, works without JS), inline at the top of the column at 1440. Row actions in a per-row "More" disclosure. At 1440 the rail wraps into rows above a 720 px column.
- Signature move: the lime chip rail: lists as hashtag-style chips with their open counts; the active one is filled lime, and a done todo's control fills with the same lime.
- Bar: equal dribble-4's chip row (outline weight, pill shape, lime fill on the active chip) and its "+" button, while every todo row stays a standard, readable row.
- AI-default check: white with lime, not dark with lime (default 2); its dark mode must not become near-black with acid green, so dark keeps lime for the active chip only and uses an ink-plum ground. Flagged for step 8.

## AI-default review (frontend-design)
- A risked the SaaS-card kit (identical rounded cards, one radius, grey
  shadow): notes are the only cards; radii step by hierarchy; rows are
  outlined, not shadowed; tilt and per-list colour make notes distinct.
- B risked "grey screen with one accent": the rail takes a committed lilac
  Mist and every list owns a pastel that the done ring carries.
- C risked default 2 (dark + acid green) in dark mode: noted above.
- None uses all-caps labels, eyebrow labels, middle-dot meta strings, mono
  labels or "→" links; the due date and overdue badge are plain words.
