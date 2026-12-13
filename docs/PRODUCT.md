<!-- Generated from docs/spec.md and docs/ui/brief.md by /ui-design; edit those, not this file. -->
# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
A Next.js modulith (spec, "Constraints", tier 1). Server-rendered pages and
plain HTML form posts; JavaScript is a progressive enhancement only.

## Users
People keeping personal todo lists, each with an account in the app's
Keycloak realm. Phone-first: many short visits a day to add a todo or tick one
off; desktop sometimes, for tidying lists. Users never see each other's data.
A second, non-UI audience is the team running the delivery "factory": the app
is a pilot that exercises every phase end to end.

## Product Purpose
A self-hosted todo app: lists, todos with optional due dates, an overdue flag
kept current by a background job, bulk actions, manual ordering and
per-user timezones. Success for the pilot: every phase runs once, every
acceptance criterion is traced to a test, and every form works without
JavaScript.

## Positioning
TBD (owner). The spec names no claim against other todo apps; the pilot's
point is the delivery process, not market position.

## Operating Context
- Self-hosted with Docker Compose: the app, Postgres, Keycloak and an
  OpenTelemetry collector; single instance.
- Sign-in, registration and sign-out go through Keycloak (OIDC); the app's
  own pages start after sign-in.
- Last 2 versions of Chrome, Firefox, Safari and Edge, desktop and mobile,
  from 360 px wide.

## Capabilities and Constraints
- Lists: create (max 50), rename, delete with confirmation, manual order.
- Todos: create (max 500 per list), edit title and due date, complete and
  uncomplete, delete with Undo, manual order within the open and the
  completed groups. Done todos collapse behind "Show N completed".
- Bulk: Mark all done and Clear completed, each with a confirmation step.
- Overdue: stored flag, set by writes and a 15-minute job; a todo due today
  is not overdue.
- Settings: timezone; Delete my data.
- Every action is a full form post and page load (POST/redirect/GET) with a
  one-time flash naming what happened; nothing updates in place. JavaScript
  adds only drag to reorder and disabling submit buttons in flight.
- Optimistic concurrency on every write: a stale form re-renders with the
  current values and a fixed message.
- Text: 1–200 code points, no line breaks; duplicates allowed.
- Not in scope: sharing, notifications, mobile apps, a public API.
- Languages other than English: TBD (owner).

## Brand Commitments
None. No logo, colours, typefaces or voice exist. The owner's binding feel:
playful, warm, tidy; never corporate, clinical or cluttered.

## Evidence on Hand
No real user content, testimonials or data. Mockups use the spec's copy and
plausible personal lists; nothing else may be presented as real.

## Product Principles
- The frequent job (open a list, tick off or add a todo) costs the fewest
  inputs, on a phone.
- Works fully without JavaScript; enhancement never changes what an action does.
- Every change says what happened, and the risky ones are confirmed or undoable.
- A user's data is theirs alone, and it leaves telemetry out.

## Accessibility & Inclusion
WCAG 2.2 AA on every page and state the e2e tests cover, at 360 px and
1280 px, with 0 serious or critical axe violations (QS-005).
