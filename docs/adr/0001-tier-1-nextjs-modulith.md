# 0001. Build the todo pilot as a tier 1 Next.js modulith

- Status: Accepted 2026-12-29
- Date: 2026-12-17
- Supersedes: none

## Context and problem
The spec's constraints name tier 1 (spec, "Constraints"). The tier 2 triggers
in `tiers.md` were checked against the spec:
- other clients: none. The web UI is the only client, and a public or
  third-party API is a non-goal
- complex domain: no. Two aggregates (list, todo), with invariants that sit
  inside one list or one user
- heavy background work: no. One job every 15 minutes, under 60 s at the
  QS-002 volume
- integrations needing .NET: no. Keycloak over OIDC only

## Considered options
1. Tier 1: one Next.js app (App Router, Node, pnpm) as a modular monolith,
   with the fixed tier 1 stack
2. Tier 2: Next.js BFF in front of a .NET modulith

## Decision
Chosen: **tier 1**, because no tier 2 trigger holds and the spec requires it.
The stack is the one in `nextjs-tier1.md`: Kysely with plain-SQL migrations,
`openid-client` with our own Postgres sessions, pg-boss in a separate worker,
zod, pino and OpenTelemetry.

## Consequences
- Good: one deployable plus a worker and a migrator, built from one image
  and one lockfile.
- Bad / accepted trade-off: no client API. A second client would mean
  moving to tier 2.
- Revisit when: a tier 2 trigger holds, for example a mobile app or a public
  API is added to the spec.
