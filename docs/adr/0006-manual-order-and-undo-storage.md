# 0006. Store manual order as integer positions, and Undo as one snapshot slot per user

- Status: Accepted 2026-12-29
- Date: 2026-12-17
- Supersedes: none

## Context and problem
- AC-040 says a move exchanges an item with its nearest neighbour in the
  same group. Open and done todos share one manual order (AC-027), and
  todos of the other group keep their positions. AC-041 says a drag
  equals repeated moves.
- AC-029 says a deleted todo comes back with its title, due date, done
  state and old position. Undo expires on any other change in any tab, or
  on another page load. A deleted todo is kept only while Undo is possible
  (spec, "Data and privacy").

## Considered options
Order:
1. An integer `position` per row, unique per parent
   (`DEFERRABLE INITIALLY DEFERRED`). A move swaps two values, and a drag
   rotates the values of the same-group items between source and target.
   A create takes `max + 1`.
2. Fractional or lexicographic keys. Cheaper long-distance moves, but
   nothing in the spec moves more than one group, and limits cap a list at
   500.

Undo of a delete:
1. The row is really deleted. A `todo_undo` table holds one slot per user
   (PK `owner_id`) with a random token, the action, and for a delete a
   snapshot of the row (id, list, title, due date, done, position).
2. A soft delete with `deleted_at`. Every query in the module would have
   to filter it, which is one more place for R3 and the limits to go
   wrong.

## Decision
Chosen: **integer positions** and **a per-user snapshot slot**.
- One slot per user makes "expires on any other change, in any tab" one
  rule: every other write by the user deletes the slot in its transaction.
- A page render deletes the slot unless it is the render that shows that
  Undo's flash.
- The snapshot is deleted with the slot, so the deleted todo goes too
  (retention), and the user cascade removes it (AC-062).

## Consequences
- Good: reads need no extra filters, and a restore reuses the old position,
  which nothing else can take while the slot is alive.
- Bad / accepted trade-off: each page load writes (one `DELETE` by primary
  key) to expire the slot.
- Revisit when: a QS-001 measurement shows that write in the p95, or the
  spec adds multi-step undo.
