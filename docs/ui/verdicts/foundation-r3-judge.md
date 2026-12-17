# ui-judge · foundation · round 3

MUST PASS
1. primary job first: pass. On phone and tablet the tick circles lead every row above the fold, and the add form is docked to the bottom: "New todo" field, lime Add, "Due date" disclosure (list-390.png ≈y 1310–1480 displayed; list-768.png ≈y 1515–1715). At 1440 the add form now sits right under the open todos as a solid outlined card (list-1440.png ≈y 1440–1610). Stories are on budget per round.json: tick-off 1/1, add-todo 3/3, undo 1/1. The story frames show the right result: stories/tick-off/00 shows "Done: Water the plants · Undo" in place, add-todo/02 shows "Added: Buy oat milk" with the new row at the end, and undo/01 shows "Restored: Water the plants".
2. direction and tokens: fail. Direction A is "colourful outlined cards, the display face leading". On every list-*.png and list-states-*.png the todos are still white (light) or plum-grey (dark) full-width bars with a 1 px outline. They have no pastel tint, no soft shadow and no tilt. This is the third round with no change. Pastel only appears in the band, and the dribble card treatment still exists only in components-1440.png "List note", which belongs to the overview screen. No new off-direction colour, face or radius has appeared, and the dashed 1440 form frame is gone. The token files and directions/notes.md are still not in the folder, so I couldn't check token values.
3. every state designed: fail. States 2–19 are present and look designed:
   - completed shown, empty, all done, no completed
   - Done/Deleted flash, restored, Undo expired, Undo refused at 500
   - title error, date error, save failed, 500 limit, in flight
   - stale, no longer exists, move up/down at the edges, after Move up
   The empty state is now a display-face line, "Nothing on this list yet / Add your first todo below." (list-states-1-390.png state 3). State 20, "Drag in progress", is missing at every width and mode. list-states-6-390.png, list-states-6-768.png, list-states-6-1440.png and list-states-6-1440-dark.png all end at the state 20 caption, which is itself cut off mid-sentence ("…reloads with "Moved:"). No dragged row and no drop marker are visible.
4. legible: pass. Row titles are ≈16 px at 390 (list-390.png), and meta is ≈13 px. Lines at 1440 run well under 80 characters (column ≈685 CSS px, and the long drawer title wraps at ≈75 characters). Overdue red on white, salmon on plum and maroon on the pastel bands all read clearly by eye. Not measured.
5. responsive: pass. Every round 2 collision is fixed:
   - list-states-4-390.png state 12: the save error is on its own row above the form.
   - list-states-6-390.png state 18: the arrows open on a second line, and the title keeps its width.
   - list-states-6-768.png state 19: "Due 15 Dec" now has ≈12 px of gap to the arrow pill.
   - list-768.png: the docked form's left edge lines up with the row column at x≈78.
   One new weakness, under SHOULD FIX: the inset dark band orphans buttons at 390.
6. the bar: fail. Against dribble-4.webp, middle phone:
   - whitespace: worse. The 16 px row step and ≈40 px group gaps hold, but the list is still 7–8 equal bars in a column. dribble-4 has 4 cards in air under a large title.
   - display-type confidence: as good. "Home", the stepped-down peach long title (shell-768.png) and the "Nothing on this list yet" empty heading all hold the condensed face.
   - outlined-card craft: worse, unchanged. Rows have the 1 px outline and ≈20 px radius only: no fill, no soft shadow, no tilt or overlap. Below the band the page still reads as Direction B.
7. one product: n/a (no reference-screen folder)

QUALITY
1. reference bar: 2/5
   - dribble-4.webp middle phone (list page): display type as good; card craft and density worse (MUST PASS 6).
   - dribble-4.webp right phone (confirmations): components-1440.png "Confirmation panel" has the full-width lime Confirm with Cancel as text. That looks close, but the sheet is 28k px tall and I can't check detail at this resolution.
2. distinctiveness: 3/5. The pastel band with the condensed title is specific to this brief. Below it, outlined row, circle, handle and kebab is the stock checklist: any todo app's logo would fit unchanged. Dark mode is a plum ground, one lime accent and a full-strength pastel slab, with nothing that comes from the subject.
3. hierarchy and rhythm: 3/5.
   - Better than round 2: the 768 form now shares the row column, and the 1440 add form uses the same solid card as the rows. The open handle gets a tinted square, so the open state reads.
   - Still weak: every row has equal weight, so overdue is carried only by red meta.
   - In dark mode the inset band card is wider than the row column (list-1440-dark.png band ≈x 441–1541 against rows ≈x 496–1486; shell-1440-dark.png band ≈x 208–727 against content ≈x 234–701). That gives two edges ≈30–55 px apart that line up with nothing. At 768 dark the band text starts at x≈118, while the rows' outer edge is at x≈78 and their text at x≈203.
4. restraint: 4/5. Lime is kept for Add, ticks and focus, and red for destructive and overdue. The only decorative device left is the band's rounded bottom edge (light). The board still has no memorable element below the band.
5. copy: 4/5. These are specific and active:
   - "Done: Water the plants · Undo", "Deleted: Replace the hallway bulb", "Restored: …", "Moved: Pay council tax" and "Added: Buy oat milk"
   - "This can no longer be undone." and "A list can hold at most 500 todos."
   - "Enter 1–200 characters." and "Enter a date between 1 Jan 1900 and 31 Dec 9999."
   - "Someone changed this in another tab. Compare with the current values below, then save again."
   The empty state now points to the form. The flash copy is still marked "proposal: see QUESTIONS" (list-states-2 state 7).
6. usability at a glance: 4/5. Good:
   - "Delete list" is red-outlined and separate.
   - The handle dots are quieter than the More dots, and the open handle gets a tinted target.
   - The arrow pill no longer collides with anything.
   - The disabled 500-limit field and Add keep their outlines (list-states-5-390.png ≈y 1160–1215).
   Weak: handle and More still sit ≈36 px apart on phone (list-390.png ≈x 498 and 572 displayed).

AWWWARDS ESTIMATE
n/a

PREVIOUS FINDINGS
- Todo rows are white or plum outlined bars, so the page reads as Direction B: not fixed (third round with no visible change)
- list-states-4 state 12, "Due date" overlapping the error box and clipped: fixed
- list-states-6 state 19, "Due 15 Dec" touching the arrow pill: fixed
- list-states-6-390 state 18, arrows squeezing the title to one word per line: fixed (arrows on a second line)
- Dark bands are full-strength pastel slabs: partly fixed. They are now inset outlined cards with side margins, but still full-strength pastel on plum and the brightest thing on the page. The inset edge also doesn't line up with the row column (QUALITY 3).
- list-768.png docked form left edge out of line with the rows: fixed
- Empty state is two small lines in a void: fixed (display-face heading, "Add your first todo below.")
- Handle and More icons at equal weight: fixed (handle quieter)
- Dashed 1440 add-form frame: fixed (solid outlined card)
- 1440 band buttons lighter than the rows: not fixed. They are still ≈46 CSS px against ≈64 px rows, which is acceptable as a target. Dropped.
- Nit, components sheets unreadable: not fixed (components-390.png is 46,150 px tall; components-1440.png is 28,402 px)
- Nit, "Todos 1–6 as in the default" placeholders: not fixed (still in states 10–14, 17 and 18)
- Nit, 500-limit disabled control grey on grey: fixed
- Nit, token files and directions/notes.md missing: not fixed

BLOCKING
- list.html and every list-states-*.png, all widths and modes, todo rows: the rows are still plain white or plum bars, so below the band the page is Direction B, and it falls short of dribble-4.webp on card craft and whitespace. Carry the card treatment onto the rows:
  - fill each row with the list's note colour at ≈30–40% (lilac list, lilac rows); in dark mode use a deep tone of the same hue
  - add the soft drop shadow that components "List note" already has
  - keep the 1 px outline and ≈20 px radius
  - optionally add a ±1° alternating tilt while the handle is closed
  This is the last foundation round in the brief's budget (3). If it isn't changed, take it to the gate as an explicit decision: approve a Direction B list under a Direction A band, or rework.
- list-states-6-*.png, all six shots, state 20 "Drag in progress": the state isn't in the capture. The shot ends at the caption, which is cut off mid-sentence. Extend the gallery or give state 20 its own file, so the lifted row, the pointer offset and the drop bar between rows 2 and 3 are visible at 390, 768 and 1440, light and dark.

SHOULD FIX
- list-390-dark.png and list-states-4-390-dark.png, band actions (≈y 460–720 displayed): the inset band narrows the row of actions, so they wrap 1–2–1. "Mark all done" and "Delete list" each sit alone on a line, while light mode is 2–2. Reduce the band's inner padding at 390 (≈16 px instead of ≈32 px), or drop the side inset below 600 px, so the actions keep the 2×2 grid.
- list-1440-dark.png, list-768-dark.png and shell-1440-dark.png, band edge against the row column: the inset band overhangs the rows by ≈30–55 px each side. Its text starts at the rows' outer edge at 1440, but 40 px inside it at 768. Make the band card the same width as the row column, with its text on the rows' text line (x≈585 at 1440, ≈203 at 768).
- shell-*-dark.png and list-*-dark.png, bands: they are still full-strength pastel on plum and glare against everything else. Use a deep tone of the band hue with light text in dark mode, as the rows will get once they are tinted.
- list-390.png, handle and More (≈x 498 and 572 displayed): ≈36 px apart on phone. Widen the gap to ≥48 px between centres, or fold the handle into the row's left edge.

NITS
- components-390.png and components-1440.png: they are still 28–46k px single sheets, so I can't review the components at legible size. Shoot them in sections.
- list-states-4-*.png, list-states-5-*.png and list-states-6-*.png: the "Todos 1–6 as in the default" and "Todos 4–6" placeholders hide what these states look like with a full list.
- stories/add-todo/02-press-enter.png, input focus ring (≈x 28–465, y 1325–1410): a ≈4 px black double ring, heavier than any other outline on the page. Use the lime focus ring the initials use in dark mode, or a 2 px ring.
- The folder still lacks directions/notes.md and the token files.

VERDICT: changes required
