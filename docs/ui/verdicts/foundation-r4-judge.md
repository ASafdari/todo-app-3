# ui-judge · foundation · round 4 (extra)

MUST PASS
1. primary job first: pass. In list-1440.png, list-768.png and list-390.png the list title, the open count and the open todos come first, and the add form is right there: inline from 1024 px, docked below that. Ticking off and adding are each one action. The tick-off 1/1, add-todo 3/3 and undo 1/1 stories are all on budget (round.json).
2. direction and tokens: pass. Rows now carry the lilac tint (#ede0fc light, about #3f2d5c dark) with the outline, no shadow and no tilt, as the product owner decided. The band uses note lilac #cba6f7, the title is Sofia Sans Extra Condensed 300, the text is Urbanist, Add is lime #d4ff3f, and the radii are 24/16/12/pill, all matching tokens.css. Direction A now reads at first glance. Within the approved decision, the full-strength dark band is still the loudest surface on the page (see SHOULD FIX).
3. every state designed: pass. Every state in map.md is drawn at 390/768/1440 in light and dark:
   - default, completed shown, empty, all done
   - the Done, Deleted and Open again flashes, Undo expired, refused at 500
   - title error, date error, save failed, 500-limit disabled, in flight
   - stale and gone
   - move at the edges, after a move, and drag. Drag (state 20) is now in list-states-6 at all widths and modes.
   - the no-completed variant, and the shell variants (display name, username-only KA, long name MW, each colour band, the new empty list)
   The 485/486 "more todos" stand-ins in states 9 and 13 are fair stand-ins for a 500-row list.
4. legible: pass. Body text is about 16 px at 390 and meta is 14 px. The dark overdue salmon and danger #ff9a8f can be read on plum. Lines at 1440 stay under about 80 characters. Ink on the lilac tint has plenty of contrast.
5. responsive: pass. Each width is designed, not just scaled:
   - 390: the add form is docked; the overlap in full-page captures is explained in scope.md.
   - 768: one column with meta inline.
   - 1440: a 720 px column with the add form inline.
   Nothing is clipped. One wrap defect is left: the delete icon is orphaned in the 390 dark band (SHOULD FIX).
6. the bar: fail. Against dribble-4.webp, middle phone (sources.md: whitespace, display-type confidence, outlined-card craft):
   - Display-type confidence: as good. "Home" in condensed 300 on the band is confident and to scale.
   - Whitespace: worse. At 390 the trash, pencil and handle take about 40% of each row (add-todo/01-type-title.png: icons at about x 246/293/341 CSS px, title column about 130 px wide). Titles wrap every 2–3 words: "Sort out the drawer…" runs 7 lines, and "Book the boiler service" plus its date and badge is about 105 CSS px tall. The reference gives its card content room. Here the content is squeezed by controls.
   - Outlined-card craft: worse. The cards in the reference use saturated pastels and each card has its own weight. These rows are 8 identical pale lilac bars of equal height, so the page reads as a striped table rather than a set of notes.
7. one product: n/a (no reference-screen folder).

QUALITY
1. reference bar: 3/5.
   - dribble-4: worse on whitespace and card craft (see 6), as good on display type.
   - dribble-1 to dribble-3: the band and condensed title match their confidence. The rows still lack those references' colour range.
   - dribble-5-sheet-1: the component discipline is comparable.
2. distinctiveness: 3/5. The tinted rows, the pastel band and the condensed title now read as direction A, which is a clear gain on round 3. The row itself (circle, title, trash, pencil, dots) is still a stock todo row, and dark mode is a generic plum with a lime accent.
3. hierarchy and rhythm: 3/5.
   - Band, rows and form step down clearly at 1440 and 768.
   - At 390, row heights jump from 64 to about 105 to about 150 px only because titles wrap against the icon cluster, so the vertical rhythm breaks (list-390.png, add-todo/01).
   - In list-states-2, the flash rows have the same height and outline as todo rows, so they don't step back in the hierarchy.
4. restraint: 4/5. One accent (lime), one note colour per list, no shadows on rows, no motion. Three always-visible icons on every row is the main source of noise, but that follows the product owner's decision.
5. copy: 4/5. The empty states are short and warm: "Nothing on this list yet / Add your first todo below.", "All done. Nice." The flash copy follows the decision. "485 more open todos, then the add form, disabled" is a designer's note left inside the mock and reads awkwardly.
6. usability at a glance: 3/5.
   - The "Open again: Water the plants" flash uses the same lime check circle as a done todo and sits right above the reopened open row (undo/01-tap-undo.png, list-states-2 state 7). It reads as "this todo is done", the opposite of what happened.
   - Destructive actions look different in different places. The row trash is a neutral ink icon with the same weight as edit. The band's delete-list icon is red-outlined.
   - At 390 the delete and edit targets sit about 48 px apart, next to each other, with no separation. The risk of tapping delete by mistake is mitigated by Undo, but the two still look the same.

AWWWARDS ESTIMATE
n/a (no quality-bar.md)

PREVIOUS FINDINGS
- Todo rows read as direction B (white, generic): fixed. Rows are tinted with the list colour and outlined, as the product owner decided.
- State 20, drag in progress, missing: fixed. list-states-6 at 390/768/1440 light and dark shows the lifted row with a 2 px outline and a drop bar with end dots between rows 2 and 3.
- Band actions wrapping in 390 dark: partly fixed. They were split 1/2/1 and are now 2/1, with the delete icon orphaned alone on a second line, right-aligned. Seen in list-390-dark.png, shell-390-dark.png and list-states-1 to 6-390-dark.png.
- Dark band overhanging the row column: fixed. In list-1440-dark.png the band and rows both span x about 491–1472, and the band text sits on the row text line (about x 580). The same holds in list-768-dark.png.
- Dark bands at full-strength pastel: not fixed. They are still #cba6f7 slabs on plum. The inset pastel card is the product owner's decision, so this is now only about glare (SHOULD FIX).
- Space between the handle and More: no longer applies, because the More menu was removed.
- Components sheets unreadable as single captures: not fixed. components-1440 is 29,328 px tall, components-390 is 49,108 px, components-768 is 32,576 px, and components-1440-dark is 29,488 px.
- "Todos 1–6" placeholders: mostly fixed. Only the 500-limit stand-ins remain (states 9 and 13), which is acceptable.
- Heavy focus ring on the add input: not fixed. It is about 4 px solid black in add-todo/00 and add-todo/01 (input at about y 1240–1318 displayed).
- Token files and direction notes missing from the folder: fixed.

BLOCKING
- add-todo/01-type-title.png and list-390.png, every row at 390: the trash, pencil and handle sit at about 48 px pitch and take about 40% of the row, so titles wrap every 2–3 words. "Sort out the drawer…" runs 7 lines and row heights swing from 64 to about 150 px. Change: put the three icons at a tight 44 px pitch with no gap between them, flush right (about 132 px in total). Also move the due date and Overdue badge onto one meta line under the title. Titles should then get about 190 px, and typical rows stay at 1–2 lines.
- undo/01-tap-undo.png at about y 870–950, and list-states-2 state 7 at every width: the "Open again: <title>" flash uses the lime check circle, which is the done checkbox, and has the full row outline. It reads as a completed todo sitting above the same todo shown open. Change: give flash rows their own glyph (an undo or info icon, never the checkbox circle) and a flatter shape, for example no outline, the ground fill and 48 px height, so they don't read as todos. Keep the lime check for "Done:" only, if at all.

SHOULD FIX
- list-390-dark.png, shell-390-dark.png and list-states-1 to 6-390-dark.png, band actions: the delete-list icon wraps alone onto a second line, while light 390 fits all three on one line. Change: use the same inset as the light band, or tighten the action gap from about 16 to 8 px, so that Mark all done, Clear completed and the 44 px delete fit on one row inside the inset card.
- list-1440.png and list-390.png, the row trash compared with the band delete-list icon: the row trash is a neutral ink icon with the same weight as edit, while the band delete is red-outlined. Change: show delete the same way everywhere. Either give the row trash danger #b3261e (dark #ff9a8f), or make the band icon neutral and show danger only on confirmation.
- list-1440.png and list-390.png, the row field: all 8 rows are the same pale #ede0fc with the same outline, which looks like table stripes and is weaker than dribble-4's saturated cards. Change: within the tinted-row decision, push the row fill one step toward the note colour (about a 50% blend of #cba6f7 into paper), or use the full note colour for the row under focus or being moved, so the column has some variation.
- list-1440-dark.png and shell-1440-dark.png, the band: the full-strength #cba6f7 card on #1e1626 is the brightest area on screen and pulls the eye away from the rows. Change: keep it a pastel inset card as decided, but lower the glare. For example, cut the card's height (pad 32 px instead of about 48), or drop the fill about 10% in lightness so it sits closer to the dark tints.
- list-states-3 state 9, the dashed "485 more open todos, then the add form, disabled" box: this is a designer's note shown as UI. Change: label it as an annotation outside the mock frame, or draw it as a collapsed "485 more" divider in the row style.

NITS
- add-todo/00-*.png and add-todo/01-type-title.png, the add input's focus ring: about 4 px solid black, heavier than the 3 px focus token and every other outline. Change: use the 3 px focus token, with a 2 px offset.
- components-1440.png, components-390.png, components-768.png and their dark versions: single captures 29k–49k px tall, which can't be reviewed at full size. Change: capture one image per component section.
- list-1440.png, the light band: its title lines up with the rows' outer edge (x about 496), while in dark mode it lines up with the row text (about 580). Change: line both modes up on the row text line.
- list-1440.png, the light band: its rounded bottom corners meet the viewport edges, which looks unintentional on a full-bleed element. Change: square bottom corners when full-bleed, or inset the band by the gutter.
- list-390.png, the light band: "Mark all done" starts at about x 43 while the title starts at about x 32. Change: line the action row up on the left with the title, or right-align it the same way at every width.

VERDICT: changes required
