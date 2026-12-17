# ui-judge · foundation · round 2

MUST PASS
1. primary job first: pass. Below 1024 px the add form is now docked to the viewport bottom: a "New todo" field, the lime Add button and a "Due date" disclosure (list-390.png ≈y 1305–1480 displayed; list-768.png ≈y 1515–1715). Tick circles lead every row above the fold. The tick-off story takes 1/1 inputs, add-todo 3/3 and undo 1/1 (round.json). At 1440 the add form sits under the 8 rows (list-1440.png ≈y 1420). The brief makes desktop the tidying context, so that is acceptable.
2. direction and tokens: fail. Direction A is "colourful outlined cards, the display face leading". On every list-*.png and list-states-*.png the todos are still plain white (dark: plum-grey) full-width outlined bars. Colour lives only in the band, the lime tick and the Add button. The pastel, tilted, shadowed cards appear only in components-1440.png "List note", which belongs to the overview screen. This is unchanged from round 1. No new off-direction colour, face or radius is visible. The dashed border on the 1440 add form (list-1440.png ≈x 490–1467, y 1420–1640) is a new device the direction doesn't show. The token files are still not in the folder.
3. every state designed: pass. All 20 map.md states are present across list.html and list-states-1…6:
   - default, completed shown (2), empty (3), all done (4) and no completed (17)
   - Done/Deleted flashes with Undo (5, 6), restored (7), Undo expired (8) and Undo refused at 500 (9)
   - title and date create errors (10, 11), save failed (12), the 500-todo limit (13) and in flight (14)
   - stale (15), no longer exists (16), move up/down at the group edges (18), after Move up (19) and drag (20)
   The dark versions exist for each. Weak spots: the "Todos 1–6 as in the default" and "Todos 4–8" dashed placeholders are gallery scaffolding, and the empty state (list-states-1-390.png, state 3) is two lines of small text in a large void.
4. legible: pass. Row titles are ≈16 px at 390 (list-390.png "Water the plants", 26 displayed px ÷ 1.67), meta ≈13 px, and lines are well under 80 characters at 1440 (the column is ≈660 CSS px). The band "1 overdue" is now a deep maroon on lilac, peach and sky (shell-390.png ≈y 865, 2345), which reads clearly. Dark mode uses a salmon tone on rows (list-768-dark.png "Due 9 Dec") with fair contrast.
5. responsive: fail.
   - list-states-4-390.png, state 12 "Save failed", docked form (≈x 17–315, y 2430–2475 displayed): the "> Due date" disclosure sits inside the top-right of the red "Couldn't save. Try again." box and runs into the viewport's right edge ("Due date" is clipped at x≈315 of 331). The same happens in list-states-4-768-dark.png ≈x 655–735, y 2405–2460.
   - list-states-6-768.png, state 19, "Pay council tax" row (≈x 320–440, y 1140): "Due 15 Dec" butts against the open ↑↓ arrow pill with no gap. The same happens in list-states-6-1440-dark.png ≈x 523–632, y 1118.
   - list-states-6-390.png, state 18, first row (≈y 245–310): the open ↓ arrow squeezes "Book the boiler service" to one word per line, and the Overdue badge drops to a fourth line.
   - list-768.png: the docked form's left edge (x≈47) doesn't line up with the row column (x≈78), so the two edges sit side by side and don't match.
6. the bar: fail. Against dribble-4.webp, middle phone:
   - whitespace: worse, though improved. Row gaps are now ≈16 px (list-390.png 885→913 displayed ≈ 17 CSS px) and groups are separated by ≈40 px. That is still 7–8 equal bars in a column, against 4 cards in air under a large title.
   - display-type confidence: as good. "Home" and the stepped-down long title (shell-390.png peach band) hold the condensed face well. The "Todo" wordmark now uses it too.
   - outlined-card craft: worse, unchanged. The rows have the 1 px outline and ≈20 px radius only: no pastel fill, no soft shadow, no tilt or overlap. Next to the dribble cards, the list page reads as Direction B.
7. one product: n/a (no reference-screen folder)

QUALITY
1. reference bar: 2/5
   - dribble-4.webp middle phone (list page): display type as good; card craft and density worse (see MUST PASS 6).
   - dribble-4.webp right phone (confirmations): components-1440.png "Confirmation panel" (≈y 1760–1910 displayed) now has a full-width Confirm block with Cancel as text below it. That is close to the bar. I can't read the detail at the sheet's resolution.
2. distinctiveness: 3/5. The band, with its condensed display title on a pastel, is specific to this brief. Below it, outlined row, circle, handle and kebab is the stock checklist that any todo app's logo would fit. Dark mode is still plum with one lime accent and a full-strength pastel slab on top, with nothing that comes from the subject.
3. hierarchy and rhythm: 3/5. Better than round 1: there is a 16 px row step and ≈40 px between groups, and done rows get a grey fill and strikethrough (list-states-1-390.png state 2). Still weak:
   - Every row has the same weight, so the overdue item stands out only by its red meta.
   - The docked form at 768 has its own left edge (see MUST PASS 5).
   - At 1440 the band buttons are ≈40 px tall but the rows are ≈88 px, so the band reads lighter than the list it controls.
   - The 768 "Due date" toggle sits top-right; the 1440 one sits under the field.
4. restraint: 4/5. Lime is kept for Add, ticks and focus, and red for destructive and overdue. Decorative devices that carry no information: the band's rounded bottom edge, and the dashed add-form frame at 1440. The board still has no memorable element below the band.
5. copy: 4/5. These are specific and active:
   - "Done: Water the plants" / Undo, "Deleted: Replace the hallway bulb" and "Restored: Water the plants"
   - "This can no longer be undone." and "Someone changed this in another tab. Compare with the current values below, then save again."
   - "Enter 1–200 characters." and "Enter a date between 1 Jan 1900 and 31 Dec 9999."
   - "All done. Nice."
   The empty state, "Nothing on this list yet / Add your first todo. A due date is optional.", is plain but doesn't point to where the form is (it's at the bottom on phone). The flash copy is marked "proposal: see QUESTIONS" (list-states-2 state 7).
6. usability at a glance: 3/5. Good: "Delete list" is red-outlined and separate, the initials now link to Settings with hover and focus states (shell-390.png states 2–3), and the reorder handle has a visible open state. Weak:
   - The arrow pill collides with the due date (MUST PASS 5).
   - The handle (⋮⋮) and More (···) icons sit 30 px apart with the same visual weight, so they are easy to mis-tap on phone (list-390.png ≈x 498 and 572).
   - The disabled Add in the 500-limit state is grey on grey (list-states-5-390.png ≈y 1187) and reads as broken rather than disabled. The message under it carries the meaning, which is acceptable.

AWWWARDS ESTIMATE
n/a

PREVIOUS FINDINGS
- list-*.png delivered as unreadable 47–50k px sheets: fixed. They are now split into list.html plus list-states-1…6.
- Add form below the fold on phone: fixed. It is docked to the viewport bottom below 1024 px.
- Todo rows look like Direction B (white outlined bars): not fixed.
- Row gap ≈8 px, groups not separated: fixed. Rows are ≈16 px apart and groups ≈40 px.
- shell-390.png long name runs 18 lines of display type: fixed. It steps down to note size and runs 5 lines.
- Dark-mode bands glare at full pastel and full bleed: not fixed (shell-*-dark.png, list-*-dark.png).
- 768 is a widened phone layout: partly fixed. Due date and badge now sit on the right of each row and the band actions fit one line. Margins, display step and structure are still the phone's.
- Dark red "N overdue" on pastel bands: fixed, as far as I can tell by eye. It is now a deep maroon. Not measured.
- Confirm button not full width: fixed, judged from components-1440.png at low resolution.
- Initials circle has no stated action: fixed. It links to Settings, with hover and focus shown.
- Nit, "Todo" wordmark in body weight: fixed. It is set in the display face.
- Nit, components unreadable at 390: not fixed. components-390.png is 43,496 px tall and shows at 46 px wide.
- Nit, token files missing: not fixed.

BLOCKING
- list.html, every list-states-*.png at all widths, todo rows: they are still white or plum outlined bars, so the page reads as Direction B next to dribble-4.webp. Carry the card treatment onto the rows. Tint each row with the list's note colour at roughly 30–40% (the band is lilac, so the rows get a lilac tint), add the soft drop shadow the dribble cards and components "List note" already have, and keep the 1 px outline and ≈20 px radius. For dark mode, use a deep tone of the same hue. A clear step towards A would also be a small alternating tilt (±1°) on rows when the reorder handle is closed.
- list-states-4-390.png and list-states-4-768-dark.png, state 12, docked form: the "Due date" disclosure overlaps the error box and is clipped at the right edge. Put the error box on its own row above the "New todo / Due date" line. Or move "Due date" below the field, as the 1440 form does.
- list-states-6-768.png and list-states-6-1440-dark.png, state 19, "Pay council tax" row: "Due 15 Dec" touches the ↑↓ pill. Give the pill a ≥12 px gap, or hide the due date while the handle is open.
- list-states-6-390.png, state 18, first row: the open arrow squeezes the title to one word per line. On phones, open the arrows on a second line under the title, or replace the More button with the arrows while open, so the title keeps its width.

SHOULD FIX
- shell-*-dark.png and list-*-dark.png, all bands: they are still full-strength pastel slabs on #1D1726-ish, the brightest thing on the page by far. Use a deep tone of the band hue with light text in dark mode. Or inset the band as an outlined card with 16–24 px side margins, as the rows are.
- list-768.png, docked form: its left edge is x≈47 against the row column's x≈78. Align the form's inner padding with the 32 px column margin the rows use.
- list-states-1-390.png, state 3 (empty list): two small text lines float in ≈150 px of void, far from the docked form. Set "Nothing on this list yet" in the display face at a step below the title, and point to the form ("Type it below and press Add."). Or move the form up into the open area when the list is empty.
- list-390.png, handle and More icons (≈x 498 and 572 displayed): equal weight and 30 px apart. Make the handle quieter (a muted colour) so More reads as the menu.
- list-1440.png, add form (≈y 1420–1640): the dashed frame is a device the direction doesn't have, and it differs from the docked form. Use the same solid outlined card as the rows, or no frame.
- list-1440.png, band buttons (≈40 px) next to rows (≈88 px): the band actions look like the lighter tier. Raise them to the 44–48 px target the docked Add uses.

NITS
- components-390.png and components-1440.png: they are still single sheets of 26–43k px, so I can't review the components themselves. Shoot them in sections, as the screens now are.
- list-states-1-390.png states 3, 4 and 17, and others: the "Todos 4–8" and "Todos 1–6 as in the default" placeholders are fine in a gallery, but they hide what long lists look like at these states.
- list-states-5-390.png state 13: the disabled field and Add are grey on grey. Keep the outline at full strength and dim only the fill, so the control reads as disabled rather than missing.
- The folder still lacks directions/notes.md and the token files, so I couldn't check token values.

VERDICT: changes required
