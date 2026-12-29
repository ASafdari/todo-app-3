# 0003. Two domain modules; user data is deleted by cascade from the user row

- Status: Accepted 2026-12-29
- Date: 2026-12-17
- Supersedes: none

## Context and problem
Tier 1 modules own their tables, and a transaction never crosses modules.
The spec has writes that must be atomic across data that naturally belongs
to different capabilities:
- AC-060: changing the timezone recomputes overdue flags in the same
  transaction
- AC-015, AC-030, AC-032: a list's contents version, its todos and the
  500-todo limit change together
- AC-062, AC-064: all of a user's app data and all of their sessions are
  deleted in one transaction

## Considered options
1. `identity` (users, sessions, flash) and `todos` (settings incl. timezone,
   lists, todos, order versions, Undo). `todo_owner.owner_id REFERENCES
   app_user(id) ON DELETE CASCADE` is the one cross-module key, and every
   other `todos` table cascades from `todo_owner` (or from `todo_list`).
   Deleting the user row is one statement in `identity`, and the database
   deletes the rest in the same transaction.
2. Three modules (`identity`, `settings`, `todos`) with an orchestrator that
   passes one transaction into several modules. It breaks the
   one-module-per-transaction rule in code instead of in the schema.
3. One module for everything. No boundary left to keep movable.

## Decision
Chosen: **option 1**. Every atomic write the spec asks for stays inside one
module. The one cross-module link is a single foreign key with a cascade,
from `todo_owner` to `identity`'s user row.

## Consequences
- Good: AC-062 and AC-064 are a single `DELETE FROM app_user`. A table added
  later can't be forgotten by the delete, as long as it cascades from
  `todo_owner`. An integration test reads the catalogue and fails for any
  table with an `owner_id` column and no cascading FK.
- Bad / accepted trade-off: `todos`' schema depends on `identity`'s user
  table. Moving `todos` to its own database (tier 3) would turn the cascade
  into an event. Not planned.
- Revisit when: a module needs its own database, or a third module stores
  per-user data with its own atomic rules.
