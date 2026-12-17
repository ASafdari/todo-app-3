<!-- Generated from docs/ui/ (tokens.json, tokens.dark.json, directions/notes.md, brief.md) by /ui-design; edit those, not this file. -->
---
name: Todo
description: A self-hosted app for keeping personal todo lists. Direction A, Sticky board.
colors:
  paper: "#FFFFFF"
  surface: "#FFFFFF"
  surface-muted: "#F4F4F4"
  ink: "#000000"
  ink-muted: "#3D3D3D"
  divider: "#9E9E9E"
  disabled-ink: "#636363"
  brand-lime: "#D4FF3F"
  note-lilac: "#CBA6F7"
  note-mint: "#A9F2A0"
  note-sky: "#BDE3F8"
  note-peach: "#FFD8A6"
  tint-lilac: "#E5D2FB"
  tint-mint: "#D4F8D0"
  tint-sky: "#DEF1FC"
  tint-peach: "#FFECD2"
  danger-alarm: "#B3261E"
  danger-on-note: "#7A1712"
  dark-paper-plum: "#1E1626"
  dark-surface-plum: "#2A2133"
  dark-surface-muted-plum: "#382D43"
  dark-tint-lilac: "#503C6F"
  dark-tint-mint: "#294C31"
  dark-tint-sky: "#2A495E"
  dark-tint-peach: "#584024"
  dark-ink: "#F6F1FA"
  dark-ink-muted: "#D2C8DC"
  dark-danger: "#FF9A8F"
typography:
  display:
    fontFamily: "Sofia Sans Extra Condensed, Arial Narrow, sans-serif"
    fontSize: "56px"
    fontWeight: 300
    lineHeight: 0.93
  display-lg:
    fontFamily: "Sofia Sans Extra Condensed, Arial Narrow, sans-serif"
    fontSize: "72px"
    fontWeight: 300
    lineHeight: 0.93
  note-title:
    fontFamily: "Sofia Sans Extra Condensed, Arial Narrow, sans-serif"
    fontSize: "40px"
    fontWeight: 300
    lineHeight: 0.93
  headline:
    fontFamily: "Urbanist, system-ui, sans-serif"
    fontSize: "23px"
    fontWeight: 600
    lineHeight: 1.4
  title:
    fontFamily: "Urbanist, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: "Urbanist, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "Urbanist, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  note: "24px"
  row: "16px"
  button: "12px"
  pill: "999px"
spacing:
  "1": "4px"
  "2": "8px"
  "3": "12px"
  "4": "16px"
  "5": "20px"
  "6": "24px"
  "8": "32px"
  "10": "40px"
  "12": "48px"
  "16": "64px"
components:
  button-primary:
    backgroundColor: "{colors.brand-lime}"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    height: "44px"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    height: "44px"
  button-disabled:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.disabled-ink}"
    rounded: "{rounded.button}"
  todo-row:
    backgroundColor: "{colors.tint-lilac}"
    textColor: "{colors.ink}"
    rounded: "{rounded.row}"
    height: "48px"
  todo-row-done:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.row}"
  list-note:
    backgroundColor: "{colors.note-lilac}"
    textColor: "{colors.ink}"
    rounded: "{rounded.note}"
  overdue-badge:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger-alarm}"
    rounded: "{rounded.pill}"
  input:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    height: "48px"
---

# Design System: Todo

## Overview

**Creative North Star: "The Sticky Board"**

Each list is a coloured note you pick up; the colour tells you where you are.
The overview is a board of slightly tilted pastel notes with black outlines.
Opening one carries its colour into the list page's header band, so the list
you opened is the colour you're in, and its rows carry a light tint of that
colour. Rows keep a black outline on white paper, flat and square to the page:
playful in the notes, tidy in the rows.

Airy, not dense: rows are tall, gaps are generous, and the display face is the
only loud voice. It must feel playful, warm and tidy, never corporate,
clinical or cluttered.

**Key Characteristics:**
- Pastel notes (lilac, mint, sky, peach, cycling per list) outlined in 1.5 px black
- One lime accent for the primary action and for done
- A condensed light display face for list titles; a round sans for everything else
- Radii step by hierarchy: note, row, button, pill
- Dark mode follows the system on an ink-plum ground; notes and lime stay

## Colors

White paper and black ink, four pastel notes for lists with a light tint of each for their rows, one lime for action and done, one alarm red for overdue.

### Primary
- **Lime** (brand): the primary button (Add, Save, Confirm) and the done fill of a todo's ring. Text on it is always black.

### Secondary
- **Note pastels** (Lilac, Mint, Sky, Peach): one per list, assigned in creation order and cycling. Used for the list's note on the overview and its header band on the list page. Text and outlines on a note are black in both modes.
- **Row tints** (Tint Lilac, Mint, Sky, Peach): about a 50% blend of each pastel into paper, the fill of every todo row on that list's page (in dark, a deep tone of the hue, lifted as far as AA allows). Ink, ink muted and Alarm all keep 4.5:1 on every tint in both modes. Rows keep the 1.5 px outline: no shadow, no tilt.

### Tertiary
- **Alarm** (danger): overdue text, the overdue badge outline, errors and destructive buttons (and a row's Delete icon, at rest) on paper and on row tints. On a pastel note or band, use **Deep Alarm** (danger-on-note) instead, which keeps 4.5:1 on every pastel.

### Neutral
- **Paper** and **Surface**: page ground, inputs, add forms, buttons. White in light; ink-plum in dark.
- **Surface muted**: hover, open disclosure, done rows, disabled fills.
- **Ink**: all text and every outline. **Ink muted**: meta text, placeholders, done titles, "Due today".
- **Divider**: the 1 px rule under the header, and nowhere else.

### Named Rules
**The Colour Means Place Rule.** A pastel, or its row tint, always means "this list". Never use one for state, decoration or a button.

**The One Lime Rule.** Lime marks the one primary action on a screen and the done state. No lime text, no lime backgrounds for sections.

## Typography

**Display Font:** Sofia Sans Extra Condensed 300 (with Arial Narrow)
**Body Font:** Urbanist 400, 500, 600 (with system-ui)

**Character:** A tall, light condensed display gives list titles the confidence of a hand-lettered note; the round geometric sans keeps rows warm and easy to scan.

### Hierarchy
- **Display** (300, 56 px phone and tablet, 72 px from 1024 px, 0.93): the list title in the header band, and "Your lists" on the overview.
- **Note title** (300, 40 px, 0.93): a list's name on its overview note.
- **Headline** (600, 23 px, 1.4): section headings such as "Completed".
- **Title** (600, 19 px, 1.4): dialog and form titles.
- **Body** (400, 16 px, 1.4): todo titles, inputs, buttons (buttons at 600).
- **Label** (500, 14 px, 1.4): due dates, counts, badge text (badges at 600).

### Named Rules
**The One Loud Voice Rule.** The display face appears once per screen, as its title. Everything else is Urbanist on a 1.2 scale.

## Layout

One centred column of at most 720 px, with a 20 px gutter below 1024 px and 40 px from 1024 px. The overview is a grid of notes: 2 columns on phone, 4 at 1440. The list page is the header on the page ground with a 1 px divider rule, then the band: an outlined card in the list's pastel, the row column's width, rounded on all four corners (light and dark), then the open todos as outlined rows with an 8 px gap, the add form at the end of the open group, and "Show N completed" below it, a plain link to `?showDone=1`. Rows are 48 px at one line; every target is at least 44 px. Spacing uses the 4 px scale (4 to 64 px).

## Elevation & Depth

Flat by default: depth comes from outlines and colour, not shadow. The only shadow is the soft long one under a tilted note on the overview.

### Shadow Vocabulary
- **Note** (`box-shadow: 10px 18px 28px -10px` black at 28 %; ink-plum at 80 % in dark): only under a tilted overview note.

### Named Rules
**The Outline Not Shadow Rule.** Rows, buttons, inputs and menus are separated by a 1.5 px outline, never a shadow.

## Shapes

Outlined everything at 1.5 px in ink (2 px on an invalid input, 3 px focus ring). Radii step by hierarchy: notes 24 px, rows 16 px, buttons and inputs 12 px, badges and chips pill. Overview notes tilt by at most ±2°; nothing else rotates.

## Components

### Buttons
- **Shape:** gently rounded (12 px), 1.5 px ink outline, at least 44 px tall, label in Urbanist 600.
- **Primary:** lime with black text.
- **Secondary:** surface with ink text; hover fills surface-muted.
- **Disabled:** surface-muted fill, disabled ink text and border, `not-allowed` cursor.
- **Focus:** 3 px ring in focus colour (black; lime in dark; black inside a band), offset 2 px.

### Flash
- Flat, so it never reads as a todo: no outline, the page ground, 48 px tall, its glyph on the rows' done column and its text on their text line. Its own glyph, never the done circle: an undo arrow for "Open again:" and "Restored:", an info mark for the rest, a warning triangle for errors (which keep a 2 px Alarm outline).

### Chips
- **Overdue badge:** pill, surface fill, 1.5 px alarm outline, alarm text, 14 px 600.

### Cards / Containers
- **List note:** 24 px radius, note pastel fill, 1.5 px black outline, note shadow, tilted ±2° at most. Holds the list name (note title), open count and overdue count.
- **Todo row:** 16 px radius, the list's row tint as fill, 1.5 px ink outline, no padding, 48 px at one line. Holds the done ring (28 px, in a 44 px target flush at the start), title (wraps, never truncates), one meta line under it (due date and overdue badge; from 768 on the right) and three 44 px icon buttons at a 44 px pitch with no gap, flush at the end (132 px): Delete (Alarm at rest, icon only), Edit, Move (the reorder handle with Move up / Move down arrows). Done rows: surface-muted fill, lime ring with a black tick, title struck through in ink muted.

### Inputs / Fields
- **Style:** 12 px radius, surface fill, 1.5 px ink outline, 48 px tall, placeholder in ink muted.
- **Error:** 2 px alarm outline, `aria-invalid`, an error line in alarm 14 px 600 below.
- **Focus:** one 3 px ring in the focus colour, offset 2 px, as on buttons.
- **Disabled:** surface-muted fill, disabled ink and border.
- **Due date (add form):** the browser's native date input, shown as a compact pill between the title field and Add: pill radius, 48 px tall, calendar icon at its start, accessible name "Due date". The browser's picker, value and clearing are used as they are; empty, the date mask is ink muted. Below 480 px of form width (every phone) the title field and Add share row 1, and the pill shows on row 2 only while the form has focus (`:focus-within`, CSS only), or always when it holds a value or an error (the server adds `.has-due`). From 480 px the three share one line and the pill always shows. Error (AC-023): value kept in alarm, 2 px alarm outline, message under the field line.

### Navigation
- **Header:** always on the page ground (paper, light and dark) with a 1 px divider rule under it, never in the list's colour. "Todo", or on the list page the back link "Your lists", on the left; the account on the right.

### Header band (signature)
Starts below the header: an inset card in the list's pastel, exactly the row column's width, 24 px radius on all four corners and a 1.5 px outline (black in light, light in dark), the same shape in both themes. Its vertical padding is 28 px in all from 768, which keeps the dark card's glare down. The display title in black with a Rename pencil beside it; then the counts line: counts on the left, the list actions right-aligned on the same line, or on the next line (still one line) where both don't fit, as on every phone. Its inner padding is equal on both sides, as on a card: 24 px, or 8 px below 480 px so the actions keep one line. Actions: New todo (secondary with a plus icon, a plain link to `#add`; shown only from 1024 px, where the add form is inline, since below that the docked form is always in view), Mark all done (secondary), Clear completed (text button), Delete list (a 48 px destructive trash icon button, named and titled "Delete list '<name>'"). Text on it is black in both modes; overdue text on it uses Deep Alarm.

## Motion
Two entrances, each on the one page load that follows the action, as CSS keyframes (`animation-fill-mode: both`, from-only keyframes), with no JS:
- **Flash:** opacity 0 to 1 and an 8 px drop into place (translateY -8 px to 0), `--duration-base` (200 ms), `--ease-standard`.
- **Added or restored row** (`.todo.is-entering`, set by the server after an add or an Undo restore): opacity 0 to 1 and an 8 px rise (translateY 8 px to 0), same duration and easing, delayed by `--duration-fast` (120 ms) so the flash leads and the row follows (fill-mode both keeps it hidden until then).
Layout is final at first paint, so nothing below moves. No exit or height animation; everything else (ticking off, moving, dragging, hover) is instant. With `prefers-reduced-motion: reduce` both appear at once.

## Do's and Don'ts

### Do:
- **Do** use only `docs/ui/tokens.css` variables for colour, type, spacing, radius, shadow and motion.
- **Do** keep every form working without JavaScript: disclosures are `<details>`, actions are form posts.
- **Do** carry the list's pastel from its note into its header band.
- **Do** write due dates as plain words ("Due today", "Due 15 Dec").

### Don't:
- **Don't** use a pastel or a row tint for anything but a list.
- **Don't** add shadows to rows, buttons or menus.
- **Don't** put a near-black ground under lime in dark mode; dark is ink-plum.
- **Don't** use all-caps labels, eyebrow labels, middle-dot meta strings or "→" links.
- **Don't** animate anything beyond the two entrances in Motion: no exit, height or hover motion; ticking off and dragging stay instant.
