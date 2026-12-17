MUST PASS
1. primary job first: pass. The motion never hides the list or the add form for long. In motion-390/frames/003.png (133 ms) and motion-1440/frames/002.png (67 ms) the restored row "Water the plants" is already readable at about 50–80% opacity, and it is fully settled by 004.png (200 ms). One thing the evidence muddies: in motion-390/frames/002–004.png the docked "New todo" form is not visible, and it only appears in 005.png, after the recorder scrolls about 160 px (see SHOULD FIX).
2. direction and tokens: pass. Measured at 390, both elements settle between frames 003 and 004 (133–200 ms), which matches `duration.base` 200 ms within the ±67 ms frame step. Directions follow the spec:
   - Flash "Open again: Water the plants": y about 161 → 163 → 164 (390). At 1440 it reaches 121 → 124, so it drops into place.
   - Restored row: y about 223 → 220 (390) and 184 → 180 (1440), so it rises into place.
   - The offset is about 4 px at 67 ms, half of the 8 px travel, which fits a decelerating `ease.standard`.
   - Nothing else animates and there is no height animation. In 001.png at both widths the gap for the two entering elements is reserved at first paint (390: y about 510–630; 1440: y about 367–487), so nothing below moves when they appear.
3. every state designed: fail. The motion spec defines a reduced-motion state for every element ("appears at once"), but the folder has no recording with `prefers-reduced-motion: reduce`. Also missing:
   - `final-390.png` and `final-1440.png`, which scope.md lists as evidence.
   - Any dark-mode recording. That matters here because a lilac row at partial opacity on the ink-plum ground is a different picture from light mode.
   - The "added row" trigger. It uses the same class, so this one is acceptable, but it is unrecorded.
4. legible: pass. Text is fully opaque by 200 ms. No frame shows blurred or clipped text apart from the font swap noted below.
5. responsive: pass. The motion is the same at 390 and 1440. At 1440 only 67 ms of the burst was caught, but that frame (002.png) matches 390's 002.png exactly in opacity and offset.
6. the bar: pass. Against dribble-5, burst 2 (sources.md: motion timing), frames 008–010:
   - Character: as good. The reference cards fade and rise with a decelerating settle. This round does the same.
   - Scale: it is deliberately smaller. The rise is 8 px against about 40 px in the reference (card top y 565 → 523 in 008 → 010), and it takes 200 ms against about 470 ms. That is right for one element on a frequent action rather than a four-card stagger on first open.
7. one product: n/a (no reference-screen folder)

QUALITY
1. reference bar: 4/5. dribble-5 burst 2: as good. The fade and rise and the easing feel are the same, scaled down to suit a repeated confirmation. What is lost is the reference's sequencing, because the flash and the row start in the same frame (see NITS).
2. distinctiveness: 4/5. Fade plus 8 px translate is the stock entry, but the flash dropping while the row rises, so both close on the seam between them, is a considered detail. The brief deliberately asks for quiet motion, so the stock vocabulary is a choice here, not a default.
3. hierarchy and rhythm: 4/5. Both elements share one duration and easing, so they read as one event. Cause and effect (message, then the row it refers to) is not staged: in 390/002.png both are at the same opacity.
4. restraint: 5/5. There is one element pair, 8 px of travel, 200 ms, no exit motion and no layout animation. It reads as a confirmation, not a show.
5. copy: 4/5. "Open again: Water the plants" names the todo and the action, and it now carries the undo glyph rather than the checkbox. No other copy changed this round.
6. usability at a glance: 4/5. At 200 ms it is fast enough not to block a quick add-then-add-again rhythm, and slow enough for the eye to find the row. In 390/001.png the font swap reflows the rows under the entering row, which undercuts the "nothing shifts" promise (SHOULD FIX).

AWWWARDS ESTIMATE
n/a

PREVIOUS FINDINGS
The round 4 findings are all layout. Layout was approved at gate 2, so they are not judged again here. Status as seen in these frames:
- Flash row used the done checkbox and the row outline: fixed. motion-390/frames/004.png shows an undo arrow glyph, no outline and the ground fill.
- Row trash neutral while the band delete is red: fixed. The row trash is red in every frame.
- Row icon cluster squeezing titles at 390: unchanged ("Sort out the drawer…" still runs 6 lines in 390/004.png). Out of scope, approved at gate 2.
- Band actions wrapping at 390 dark: not visible in this evidence (light mode only).
- Rows identical pale lilac, dark band glare, "485 more" annotation, focus ring, components captures, band alignment nits: out of scope this round, not judged.

BLOCKING
- Folder as a whole, reduced motion: there is no evidence that `.flash` and `.todo.is-entering` appear at once with `prefers-reduced-motion: reduce`. Change: record list-states-2.html state 7 at 390 with reduced motion emulated (Playwright `reducedMotion: 'reduce'`). Frame 001 must already equal the settled state: flash at full opacity in place, row at full opacity in place, no reserved gap. In CSS, the `@media (prefers-reduced-motion: reduce)` rule should set `animation: none` on both selectors, not just a shorter duration, because with `fill-mode: both` a near-zero duration still paints one frame at opacity 0.

SHOULD FIX
- motion-390/frames/001.png compared with 002.png (and motion-1440/frames/001.png): the first paint uses the fallback sans, not Urbanist or Sofia Sans.
  - At 390, "Book the boiler service" wraps to two lines (y about 441–465) and then reflows to one line (002, y about 85). The band actions also reflow.
  - This happens during the entry, so rows shift under the entering row, which contradicts the spec's "layout is final at first paint, so nothing below shifts".
  - Change: add `<link rel="preload" as="font" type="font/woff2" crossorigin>` for the Urbanist and Sofia Sans Extra Condensed woff2 files, and use `font-display: optional` (or a size-adjusted fallback `@font-face` with `size-adjust` and `ascent-override` matched to Urbanist).
  - If this is only the recorder loading fonts from file://, re-record after `document.fonts.ready` and say so.
- motion-390/frames/002–005.png: the recorder scrolls during the burst (content jumps about 160 px between 004 and 005), and the docked "New todo" form is missing in 002–004 but present in 005. Change: re-record with the viewport positioned on state 7 before navigation, so no scroll happens during the 200 ms. Confirm that the docked form is present from the first frame. If it really does pop in, that is unspecified motion and must be removed.
- motion-1440/: only 67 ms of the 200 ms burst was caught. Change: start recording before the page paints (start the recorder, then navigate), so all 3–4 frames of the entry are captured at 1440.
- Missing from the folder: `final-390.png`, `final-1440.png` (named in scope.md), and a dark-mode recording at 390. Change: add them. The dark one should confirm that the half-opaque row on #1e1626 does not flash darker than its settled tint.

NITS
- motion-390/frames/002.png, flash at y about 161 and row at y about 223: both start at the same instant, so the message and the row it refers to arrive together. Change, if an existing shorter duration token exists (for example `duration.fast`): put it as `animation-delay` on `.todo.is-entering`, so the flash leads and the row follows. Keep `fill-mode: both` so the row stays hidden during the delay. If no such token exists, leave it, because the spec forbids new tokens.

VERDICT: changes required

The motion itself matches the spec: about 200 ms, 8 px in opposite directions, a decelerating curve, layout reserved, no exit motion. It reads as a quiet confirmation in keeping with dribble-5. The only blocker is the missing reduced-motion evidence. Once that recording is added, and the font swap and re-recording items are resolved, it should approve.
