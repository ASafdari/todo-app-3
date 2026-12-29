# Todo pilot: Design

Status: Approved 2026-12-29 · Spec: [spec](spec.md) (Approved 2026-12-07) · UI: [map](ui/map.md),
[brief](ui/brief.md) (Foundation approved 2026-12-17) · ADRs:
[0001](adr/0001-tier-1-nextjs-modulith.md),
[0002](adr/0002-forms-submit-natively.md),
[0003](adr/0003-module-boundaries-and-user-deletion.md),
[0004](adr/0004-caddy-https-local-hostnames.md),
[0005](adr/0005-local-only-deployment.md),
[0006](adr/0006-manual-order-and-undo-storage.md)

## Context
```mermaid
flowchart LR
  user[Browser] -->|HTTPS app.localhost| caddy[Caddy 2.11]
  user -->|HTTPS auth.localhost| caddy
  caddy --> app[app: Next.js 16<br/>pages, Server Actions,<br/>auth routes, health]
  caddy --> kc[Keycloak 26<br/>realm todo]
  app -->|OIDC via alias auth.localhost| caddy
  kc -->|back-channel logout<br/>http://app:3000| app
  app --> pg[(Postgres 18<br/>db todo, db keycloak)]
  worker[worker: pg-boss<br/>overdue.sweep] --> pg
  migrator[migrator: one-shot<br/>SQL + pg-boss schema] --> pg
  kc --> pg
  app -->|OTLP/HTTP traces, metrics| otel[OTel collector]
  worker -->|OTLP/HTTP| otel
  otel -.->|filelog: container stdout| app
  otel -.-> worker
  operator[Operator] -->|scripts/deploy.sh,<br/>purge-user| migrator
```
One instance of each container on one machine (ADR 0005). Only Caddy publishes a
port (443, on 127.0.0.1).

## Decisions
| Decision | Choice | ADR |
|---|---|---|
| Backend tier | 1: one Next.js modulith. No tier 2 trigger holds (web UI is the only client; two small aggregates; one 15-minute job; OIDC only) | [0001](adr/0001-tier-1-nextjs-modulith.md) |
| Client API style | None public. HTML pages plus Server Actions, which are the only write path. No REST/OpenAPI: a public or third-party API is a spec non-goal | [0002](adr/0002-forms-submit-natively.md) |
| Forms and navigation | Server Actions with `useActionState`, submitted natively (full POST and page load with JS on), plain `<a>` links | [0002](adr/0002-forms-submit-natively.md) |
| Service-to-service calls | None. One process serves everything; the worker shares only the database. gRPC has nothing to connect | - |
| Modules and data ownership | `identity` and `todos`. User-data deletion cascades from one cross-module FK | [0003](adr/0003-module-boundaries-and-user-deletion.md) |
| Proxy and TLS | Caddy with its internal CA on `app.localhost` and `auth.localhost`; Keycloak behind it | [0004](adr/0004-caddy-https-local-hostnames.md) |
| Deployment | Local only: built from source by `scripts/deploy.sh`; CI proves images, stack and e2e | [0005](adr/0005-local-only-deployment.md) |
| Ordering and Undo | Integer positions swapped in place; one Undo snapshot slot per user | [0006](adr/0006-manual-order-and-undo-storage.md) |
| Async work | pg-boss in the worker container. One scheduled queue (`overdue.sweep`); no transactional enqueue, because no AC needs one | - |
| Fonts (brief TBD) | `next/font/local` with the two self-hosted woff2 files: preloaded, `display: swap`, and a size-adjusted fallback (`adjustFontFallback`) so the swap barely reflows the entry motion. Product owner, 2026-12-17 | - |
| Entering row (brief TBD) | The flash carries `enteringTodoId`. Only the render that takes the flash marks that row `is-entering`; a reload has no flash, so no motion | - |
| Timezone options | `'UTC'` first, then `Intl.supportedValuesOf('timeZone')`. Node 26 omits `UTC`, which would break AC-060's fresh-install value under AC-065. Product owner, 2026-12-17; spec edit pending (Open questions 1) | - |
| Initials (AC-004) | First letter of the first and the last word of the display name ("Sam Nakamura" → SN; "Mary Ann Lee" → ML); a one-word name, or no display name, gives the first two characters of that name or of the username. Split on Unicode whitespace, count by grapheme, uppercase with the default locale. Product owner, 2026-12-17; spec edit pending (Open questions 2) | - |
| Sign out with no live session | Never detours through sign-in (an exception to AC-007's "any request"). The app clears the cookie and still ends the Keycloak session: it redirects to end-session with `client_id` and `post_logout_redirect_uri` but no `id_token_hint`, so Keycloak shows its own "Do you want to log out?" confirmation. If Keycloak is unreachable, the page shows "You may still be signed in to Keycloak.", as in AC-005. Covers a session deleted by AC-062 in another browser, by a failed refresh or by a key rotation. Product owner, 2026-12-17 (revised after design-critic round 1); spec edit pending (Open questions 3) | - |

### Principles that apply
| Principle | Applies because | Followed / deviation |
|---|---|---|
| Two people editing the same thing | Several tabs edit one user's data (R6); the sweep and the user write the same todos | Followed: an integer version per item plus the two collection versions, compared in the `UPDATE … WHERE version = $v`. Moves bump only collection versions; the overdue flag bumps none. Every flag write reads the owner's timezone under `FOR SHARE`, so it serializes with a timezone change (Data model, "Overdue") |
| Whose data is it | Every row belongs to one user (R3) | Followed: every `todos` function takes `OwnerId` first, and every query filters on `owner_id`. A missing row and another user's row give the same result, and the same 404. QS-003 test over every route |
| Time | Due dates, the overdue rule, timezones | Followed: `due_date` is a `date`, instants are `timestamptz`. "Today in the owner's zone" is computed in Node from an injected `Clock`, so tests set the time and Postgres needs no tz rules |
| Calling another system | Keycloak (discovery, token, refresh, JWKS, end-session, admin lookup) | Followed: every call has a timeout (token/refresh 5 s, sign-out probe 2 s, admin lookup 5 s), is traced by the undici instrumentation, and has a defined failure. No transaction or row lock is held across a call: refresh runs unlocked, because the realm keeps refresh-token rotation off, so two concurrent refreshes both succeed (last write wins). `invalid_grant` ends the session (AC-007); a timeout or 5xx keeps the row and sends the user to sign-in without deleting it. No retries |
| Incoming webhooks | Keycloak's back-channel logout (a signed event) | Deviation, inline and not stored: the token is verified, then `DELETE … WHERE idp_sid = $sid` runs. The delete is idempotent, so a replay or a Keycloak retry changes nothing, and there is no event store or seen-`jti` table, because nothing else would read it |
| Work that outlasts a request | The overdue sweep (AC-051) | Followed: a scheduled job in the worker, per-user transactions, idempotent update. The Keycloak calls stay in the request: the user needs their result to continue (the principle's "Not when") |
| Anything that arrives twice | Double submits, an overlapping sweep | Partly: creates are deliberately not de-duplicated (AC-028). Versions reject a stale replay of every other write; the sweep is idempotent (AC-053) |
| New infrastructure | Queue, sessions, flash | Followed: all in Postgres. No Redis |
| Caching | - | Followed: none. Every page depends on the user, and Cache Components stays off |
| Lists that grow | Lists and todos | Does not apply: hard caps of 50 lists and 500 todos per list (AC-012, AC-022). No pagination |

## Components and responsibilities
Module code lives in `src/server/<module>/`, behind `index.ts`, with
`import 'server-only'`. ESLint `no-restricted-imports` blocks imports of another
module's internals.

| Module / part | Owns | Exposes |
|---|---|---|
| `identity` | `app_user`, `auth_session` (incl. the flash) | `requireSession`, `getSession`, login (begin/complete), sign-out, back-channel logout, flash put/take, `deleteUser`, `initials` |
| `todos` | `todo_owner` (timezone, settings and lists-order versions), `todo_list`, `todo`, `todo_undo` | `ensureOwner` (slice 0); list/todo reads and writes, settings, sweep (slices 1–7) |
| `src/server/lib/` | no data | `env`, `db`, `logger`, `Clock`, `TimeZone`, `ReturnTo` (R9), `defineFormAction` and `FormState` |
| `src/app/` | no data | pages, Server Actions (`actions.ts` per segment), route handlers (auth, health) |
| `src/worker/` | the pg-boss schedule | runs the `todos` sweep (slice 2) and `identity.deleteExpiredSessions` daily (slice 0) |
| `src/migrate/` | the SQL migrations and the pg-boss schema and queues | - |
| `src/ops/purge-user.ts` | no data | AC-064 command (slice 7). It looks the subject up through the Keycloak admin API with the service-account client `todo-ops` (realm-management `view-users` only; `KC_OPS_CLIENT_SECRET` in `.env`, read only by this command). It deletes only on a definite 404 from an authenticated lookup. 200 → refuse, exit 1. Any other result (timeout, 401, 403, 5xx) → exit 2, nothing deleted. No app data → "no data", exit 0 |

Module calls: `app → identity`, `app → todos`, `worker → todos`,
`worker → identity`, `ops → identity`. `identity` and `todos` import nothing from each other; the
only link is the FK `todo_owner.owner_id → app_user.id` (ADR 0003). No cycles.

## Main flow
Sign-in, then a form submit with JS on or off (the same requests either way,
ADR 0002):
```mermaid
sequenceDiagram
  participant B as Browser
  participant C as Caddy
  participant A as app (Next.js)
  participant K as Keycloak
  participant D as Postgres
  B->>C: GET https://app.localhost/lists/42
  C->>A: GET /lists/42 (X-Forwarded-*)
  A->>D: session by cookie hash (none)
  A-->>B: 303 /auth/login?returnTo=/lists/42
  B->>A: GET /auth/login
  A-->>B: 303 Keycloak authorize (PKCE, state, nonce), Set-Cookie __Host-login (sealed)
  B->>K: sign in or register
  K-->>B: 303 /auth/callback?code&state
  B->>A: GET /auth/callback
  A->>K: token request (5 s timeout, via auth.localhost alias)
  A->>D: upsert app_user from ID token (identity)
  A->>D: ensureOwner(userId, APP_DEFAULT_TZ) (todos)
  A->>D: insert auth_session (identity)
  A-->>B: 303 /lists/42, Set-Cookie __Host-session
  B->>A: POST /lists/42 (multipart, $ACTION_ID, returnTo, version)
  A->>D: session (memoised per request); refresh tokens if access expired, no lock held
  A->>D: one transaction in one module (write + version check)
  A->>D: put flash on the session row
  A-->>B: 303 /lists/42#todo-7
  B->>A: GET /lists/42
  A->>D: take flash (UPDATE … RETURNING), expire Undo, read page data
  A-->>B: 200 HTML, flash above #todo-7
```

## API contract
No JSON API. The contract is the set of routes and the form fields each Server
Action accepts.

**Routes.** Each slice's file adds its exact fields.
| Route | Kind | Public (R8) | Slice |
|---|---|---|---|
| `GET /health/live`, `GET /health/ready` | route handler | yes | 0 |
| `GET /auth/login?returnTo=` | route handler | yes (starts sign-in) | 0 |
| `GET /auth/callback` | route handler | yes | 0 |
| `POST /auth/backchannel-logout` | route handler (form-encoded `logout_token`) | yes. Caddy answers 404 for this path; Keycloak calls `app:3000` directly | 0 |
| `GET /signed-out` | page + retry action. The state ("may still be signed in", "data deleted") comes from a sealed `__Host-signed-out` cookie that only the server sets (Max-Age 60), never from the URL | yes | 0 (data deleted: 7) |
| `GET /` (overview) | page + actions | no | 0 (shell placeholder), 1 |
| `GET /lists/[listId]?showDone=1` | page + actions | no | 1 |
| `GET /lists/[listId]/todos/[todoId]/edit` | page + action | no | 3 |
| `GET /lists/[listId]/rename`, `/lists/[listId]/delete` | page + action | no | 4 |
| `GET /lists/[listId]/mark-done`, `/lists/[listId]/clear` | page + action | no | 6 |
| `GET /settings` | page + action | no | 2 |
| `GET /settings/delete-data` | page + action | no | 7 |

**Every form** carries `returnTo` (R9), and every write carries the version R6
names. Ids are UUIDs (v7, from Postgres 18 `uuidv7()`); a malformed id is a 404,
like a missing one.

**Action results.** An action returns a `FormState`, or redirects with 303:
| Outcome | Response |
|---|---|
| success | flash stored on the session, `redirect(returnTo + fragment)` (R5) |
| `invalid` | page re-renders in the POST response with input kept and field errors (R1, R2, AC-023, AC-061) |
| `limit` | same, with the AC-012 / AC-022 message |
| `stale` | same, with the R6 message and `current` values; confirmations use "This list changed. Review and confirm again." |
| `gone` | redirect to the list or overview with "That item no longer exists." (R6) |
| `not_found` | `notFound()`: the same 404 for missing and foreign ids (R3) |
| `save_failed` | input forms: form re-renders with input and "Couldn't save. Try again." (R7) |
| `failed` | forms without input: the R7 error page names the action and the item, with "Try again" (the same fields re-posted) and "Reference: <trace id>" |
| no session | 303 to `/auth/login?returnTo=<form's returnTo>`; nothing is saved (AC-007) |

**Codes.** Messages are chosen by a code `<area>.<reason>`, never by free text:
`text.control_chars`, `text.length`, `date.range`, `tz.unknown`,
`lists.limit`, `todos.limit`, `version.stale`, `confirm.stale`, `item.gone`,
`undo.expired`, `save.failed`. Log events use the same scheme.

**Errors outside actions.** A missing or foreign id calls `notFound()` (Not
found screen). An error a page can't handle (for example Postgres down while
loading the session) renders `error.tsx`. That screen is not designed yet:
see Open questions 4.

## Slice map
Built in this order, one PR each. A slice's program design is written by
`/design <n>` just before it is built, in `design/slice-<n>.md`.
| # | Slice | AC / QS ids | Screens | Depends on | Design |
|---|---|---|---|---|---|
| 0 | Walking skeleton: sign in, sign out, back-channel logout, refresh, health, telemetry, Compose, CI, deploy | AC-001, AC-002, AC-003, AC-004, AC-005, AC-006, AC-007, AC-008, AC-065, AC-080, AC-081, AC-082, AC-083; QS-004, QS-005, QS-006, QS-007 | shell, signed out, generic error | - | below |
| 1 | Lists and todos: overview, create list, view list, create todo, complete, collapsed done, isolation | AC-010, AC-011, AC-013, AC-020, AC-021, AC-023, AC-025, AC-027, AC-028, AC-050, AC-063, AC-070; QS-001, QS-003, QS-008 | overview, list, not found, error page | 0 | - |
| 2 | Timezone and the overdue job | AC-051, AC-052, AC-053, AC-060, AC-061; QS-002 | settings | 1 | - |
| 3 | Edit, delete and Undo | AC-022, AC-024, AC-026, AC-029 | edit todo, list (+undo states, +500 limit) | 1 | - |
| 4 | Manage lists | AC-012, AC-014, AC-015 | rename list, confirm delete list, overview (+50 limit, +deleted flash) | 1 | - |
| 5 | Ordering | AC-040, AC-041 | overview (+move, +drag), list (+move, +drag) | 1 | - |
| 6 | Bulk actions | AC-030, AC-031, AC-032, AC-033 | confirm mark done, confirm clear | 1 | - |
| 7 | Delete my data and operator purge | AC-062, AC-064 | confirm delete data, signed out (+data deleted) | 2 | - |

Notes:
- The primary job (keep a list, add and tick off todos) works after slice 1.
  Every later slice adds one job on top.
- **AC-025's Undo clause** is tested in slice 3, with AC-029. Slice 1 builds
  complete and uncomplete without the Undo offer.
- **AC-050** goes to slice 1: create and complete re-evaluate the flag on
  write. Before slice 2 everyone has `APP_DEFAULT_TZ`. Slice 2 adds the sweep
  and the timezone write.
- **AC-063 and QS-008** go to slice 1, the first slice that has content; slice
  0 already proves the callback URL redaction.
- **QS-004, QS-005 and QS-006** start in slice 0 and grow with every slice.
  Each slice adds its routes and states to the same suites.
- Slices 2–6 depend only on slice 1, so they can be reordered.
- Slice 2 comes early, so the initials link (AC-004) reaches a real Settings
  page soon. Until then, `/settings` is the Not found page.
- **Not in any slice:** the Keycloak themed sign-in and registration pages.
  The spec change is pending (STATUS, Late questions).

## Slice 0: walking skeleton
The system running end to end in its production images: sign-in through
Keycloak, the app shell with the initials and "Sign out", both logouts, refresh,
health, traces and logs in the collector, the worker with one scheduled no-op
queue, the migrator, Compose with Caddy, CI and `scripts/deploy.sh`. No todo
feature: `/` renders the shell with an empty main region ("Your lists"
heading only; the overview is slice 1).

Order of work: `nextjs-tier1.md` "Walking skeleton", steps 1–8.
`scaffold-next new .` first, with its output committed alone.

- **Types and signatures:**
  ```ts
  // src/server/lib/env.ts: zod-validated, read once per process
  export interface AppEnv {
    APP_ORIGIN: URL;                    // https://app.localhost
    APP_DATABASE_URL: string;           // role todo_app: DML only
    OIDC_ISSUER: URL;                   // https://auth.localhost/realms/todo
    OIDC_CLIENT_ID: string;
    OIDC_CLIENT_SECRET: string;
    SESSION_TOKEN_KEY: Buffer;          // 32 bytes (base64), AES-256-GCM for tokens at rest
    COOKIE_SEAL_KEY: Buffer;            // 32 bytes (base64), seals __Host-login and __Host-logout
    APP_DEFAULT_TZ: TimeZone;           // AC-065
    APP_VERSION: string;                // git sha
    OTEL_EXPORTER_OTLP_ENDPOINT: URL;
  }
  export function appEnv(): AppEnv;     // throws EnvError naming the variable
  export class EnvError extends Error { readonly variable: string }

  // src/server/lib/time.ts
  export type TimeZone = string & { readonly __brand: 'TimeZone' };
  export const TIME_ZONES: readonly TimeZone[];   // de-duplicated ['UTC', ...Intl.supportedValuesOf('timeZone')]
  export function parseTimeZone(value: string): TimeZone | null;  // exact match only; aliases rejected
  export interface Clock { now(): Date }
  export const systemClock: Clock;

  // src/server/lib/return-to.ts (R9)
  export type ReturnTo = string & { readonly __brand: 'ReturnTo' };
  export function parseReturnTo(value: unknown): ReturnTo;  // '/' + not '//' or '/\', no scheme/host, no control chars; else '/'

  // src/server/lib/form-action.ts: every Server Action is built with this
  export type FormState<F extends string = string> =
    | { status: 'idle' }
    | { status: 'invalid' | 'limit'; values: Partial<Record<F, string>>; errors: Partial<Record<F | 'form', ErrorCode>> }
    | { status: 'stale'; values: Partial<Record<F, string>>; current: Partial<Record<F, string>> }
    | { status: 'save_failed'; values: Partial<Record<F, string>> }
    | { status: 'failed'; action: ActionName; item: string | null; traceId: string; replay: Record<string, string> };
  export type ActionOutcome<F extends string> =
    | { kind: 'redirect'; to: ReturnTo; fragment?: string; flash?: Flash }
    | { kind: 'state'; state: FormState<F> }
    | { kind: 'not_found' };
  export interface ActionContext { user: SessionUser; returnTo: ReturnTo; traceId: string }
  export function defineFormAction<S extends z.ZodType, F extends string>(def: {
    name: ActionName;                         // for logs and the R7 error page
    input: S;
    hasUserInput: boolean;                    // R7: save_failed vs failed
    run(input: z.output<S>, ctx: ActionContext): Promise<ActionOutcome<F>>;
  }): (prev: FormState<F>, form: FormData) => Promise<FormState<F>>;
  // Order: parse returnTo → requireSession (no session: redirect to login with returnTo,
  // AC-007) → parse input → run → on a DB or timeout error: save_failed | failed (R7)
  // with the active trace id. Deviation from rules/web.md (parse before session):
  // AC-007 sends any expired request to sign-in before validation runs.

  // src/server/lib/public-action.ts: the only other way to write an action
  export function definePublicAction<S extends z.ZodType>(def: {
    name: 'signOut' | 'retryIdpSignOut';      // closed list; the lint rule allows only these
    input: S;
    run(input: z.output<S>): Promise<never>;  // always redirects
  }): (form: FormData) => Promise<never>;
  // No session load, no refresh, never redirects to sign-in. Next's Origin check still
  // applies; QS-004 covers both.

  // src/server/identity/index.ts
  export type UserId = string & { readonly __brand: 'UserId' };
  export interface SessionUser {
    userId: UserId; keycloakSub: string; username: string; displayName: string | null;
  }
  export function requireSession(opts?: { returnTo?: ReturnTo }): Promise<SessionUser>;
    // Deviation from nextjs-tier1.md (refresh under SELECT … FOR UPDATE): no lock is held across
    // the Keycloak call, so a slow Keycloak can't pin pool connections (design-critic round 1).
    // React cache(): one load and at most one refresh per request. Every page and action calls it
    // itself; the layout's call doesn't guard the page (they render in parallel).
    // cookie → hash → row; access expired → refresh, no lock (AC-008).
    // missing row or refresh_expires_at passed → redirect /auth/login (AC-001, AC-007);
    // invalid_grant → delete row, redirect; timeout/5xx → keep row, redirect
  export function getSession(): Promise<SessionUser | null>;   // no redirect, no refresh
  export function beginLogin(returnTo: ReturnTo): Promise<{ authorizeUrl: URL; loginCookie: LoginCookie }>;
    // one cookie per flow: __Host-login-<first 16 chars of state>, so tabs signing in at once
    // each complete; at most 5 kept (oldest dropped)
  export type LoginFailure = 'state_unknown' | 'idp_error' | 'idp_unreachable';
  export function completeLogin(callbackUrl: URL, cookies: ReadonlyMap<string, string>):
    Promise<{ ok: true; user: SessionUser; returnTo: ReturnTo; pending: PendingSession }
          | { ok: false; reason: LoginFailure; returnTo: ReturnTo }>;
    // code exchange (PKCE, state, nonce), upsert app_user from the ID token (AC-003).
    // state_unknown (expired, used or missing cookie) and idp_error (error= from Keycloak)
    // → 303 /auth/login?returnTo once more; a failure on a retried state (marked in state), or
    // idp_unreachable (token request timeout) → error.tsx with the trace id (Open questions 4)
  export function startSession(pending: PendingSession): Promise<{ sessionCookie: string }>;
  export type SignOutResult =
    | { kind: 'idp_logout'; endSessionUrl: URL }               // Keycloak reachable (2 s probe); with no
                                                               // row the URL has client_id, no id_token_hint
    | { kind: 'idp_unreachable'; logoutCookie: string };       // sealed id_token (none with no row), 10 min
  export function signOut(): Promise<SignOutResult>;           // getSession (no refresh); deletes this browser's row first (AC-005)
  export function retryIdpSignOut(logoutCookie: string | undefined): Promise<SignOutResult>;
  export function handleBackchannelLogout(logoutToken: string): Promise<'ended' | 'invalid'>; // AC-006
  export function initials(user: Pick<SessionUser, 'username' | 'displayName'>): string;     // AC-004
  export function deleteExpiredSessions(olderThan: Date): Promise<number>;  // worker, daily
  // slice 1: putFlash(flash), takeFlash(); slice 7: deleteUser(userId), findUserBySub(sub)

  // src/server/todos/index.ts (slice 0 part)
  export type OwnerId = UserId;
  export function ensureOwner(owner: OwnerId, defaultTz: TimeZone): Promise<void>; // INSERT … ON CONFLICT DO NOTHING

  // src/server/jobs/queues.ts: shared by the migrator (creates) and the worker (works)
  export const QUEUES: readonly QueueDef[];   // [{ name: 'overdue.sweep', cron: '*/15 * * * *',
                                              //    retryLimit: 0, expireInSeconds: 300,
                                              //    deadLetter: 'overdue.sweep.dead' },
                                              //  { name: 'auth.session_cleanup', cron: '17 3 * * *',
                                              //    retryLimit: 0, deadLetter: 'auth.session_cleanup.dead' }]
  // Dead-letter queues follow nextjs-tier1.md; nothing reads them except the operator (psql).
  ```
- **Where it lives:**
  - `src/server/lib/{env,time,return-to,form-action,db,logger}.ts`
  - `src/server/identity/{index,oidc,session,cookies,crypto,initials}.ts`
  - `src/server/todos/index.ts`
  - `src/server/db-types.ts` (generated by kysely-codegen)
  - `src/server/jobs/queues.ts`, `src/worker/main.ts`, `src/migrate/main.ts`
  - `src/instrumentation.ts` + `src/instrumentation.node.ts`: OTel, and the
    startup check of `appEnv()` (AC-065)
  - `src/proxy.ts`: CSP nonce, `x-request-path` header; no auth decisions
  - `src/app/(app)/layout.tsx` (`requireSession` + shell),
    `src/app/(app)/page.tsx`, `src/app/(app)/actions.ts` (`signOut`)
  - `src/app/signed-out/{page,actions}.tsx`
  - `src/app/auth/{login,callback,backchannel-logout}/route.ts`
  - `src/app/health/{live,ready}/route.ts`
  - `src/components/ui/` (Base UI wrappers the shell needs),
    `src/components/shell/`, `src/components/native-submit.tsx` (the inline
    script, ADR 0002)
  - `src/styles/tokens.css` (generated) and `src/styles/fonts/`
  - `migrations/0001_identity.sql`, `0002_todo_owner.sql`,
    `0003_auth_session_sid_index.sql` (`-- no-transaction`,
    `CREATE INDEX CONCURRENTLY`)
  - `docker/` (Caddyfile, postgres init script, Keycloak realm template,
    collector config), `Dockerfile`, `compose.yaml`, `compose.e2e.yaml`
  - `scripts/{init-secrets,deploy,e2e}.sh`, `tools/tokens.py`
  - `.github/workflows/ci.yaml`
- **Call flow (main path):**
  ```
  GET /  → proxy.ts (nonce, x-request-path) → (app)/layout.tsx
         → identity.requireSession()   (cache()d; page calls it too)
             no cookie/row → redirect('/auth/login?returnTo=/')
             access expired → openid-client refresh (5 s, no lock, no transaction);
                              UPDATE tokens; invalid_grant → delete row → login;
                              timeout/5xx → keep row → login
         → render shell: initials(user), Sign-out form (returnTo hidden field)
  GET /auth/callback → identity.completeLogin(url, __Host-login-<state>)
         → todos.ensureOwner(user.userId, env.APP_DEFAULT_TZ)
         → identity.startSession(pending) → 303 returnTo, Set-Cookie __Host-session,
           delete __Host-login
  POST / (signOut, definePublicAction) → identity.signOut()   (getSession: no refresh)
         idp_logout      → 303 Keycloak end-session (id_token_hint if a row existed,
                           else client_id; post_logout_redirect_uri=/signed-out)
         idp_unreachable → Set-Cookie __Host-logout, __Host-signed-out; 303 /signed-out
  POST /auth/backchannel-logout → jose verify (JWKS, iss, aud, events, sid, iat ≤ 2 min)
         → DELETE auth_session WHERE idp_sid = sid → 200; invalid → log error, 400
  worker: schedule('overdue.sweep') → handler logs 'overdue.sweep_noop'
          (slice 2 gives it work)
          schedule('auth.session_cleanup') → identity.deleteExpiredSessions(now − 1 day)
  ```
- **Seams:**
  - `Clock`: tests set the time. The sweep and the overdue rule (slices 1–2)
    need it.
  - The session loader at the `identity` boundary: Server Action tests fake
    it (`nextjs-tier1.md` Tests).
  - The OIDC client behind `identity/oidc.ts`: integration tests point it at
    the e2e Keycloak or a local stub issuer (jose-signed tokens) for
    back-channel and refresh failures.
  - No other interfaces. There is one implementation of everything else.
- **Proven by:**
  | Piece | Test |
  |---|---|
  | Native submit (ADR 0002) | Playwright, JS on: submitting Sign out fires a document `load`, and the request is a multipart POST |
  | No-JS path (QS-006) | the Playwright no-JS project runs the slice 0 e2e specs |
  | AC-001 sign-in and return to the GET target | e2e |
  | AC-002 registration | e2e: register a new user, land on `/` with an empty main; app_user created only after success |
  | AC-003 user upsert | integration: insert, then update of username/display name/email on the second sign-in; owner row created with `APP_DEFAULT_TZ` |
  | AC-004 initials | unit (`initials`, table of names incl. one-word, no display name, accented, emoji); e2e checks the accessible name and the link to `/settings` |
  | AC-005 sign out | e2e; with Keycloak stopped (`scripts/e2e.sh` stops the container for the `@idp-down` tests) and the access token already expired, Sign out lands on the page with "You may still be signed in to Keycloak." without a refresh or a sign-in detour, and the retry works once Keycloak is back. A crafted `/signed-out` URL shows no state. Sign out with no row reaches Keycloak's logout confirmation |
  | AC-006 back-channel | e2e: `kcadm` logs the user out, and the next request redirects to sign-in. Integration: invalid tokens (bad signature, wrong aud, missing events, no sid) give 400, log an error and change nothing |
  | AC-007 expired | e2e: the session's refresh expiry is set to the past (psql in the e2e stack); a GET returns to its target; Sign out follows the Decisions row; an expired POST from a form goes to sign-in, then to its `returnTo` (integration of `defineFormAction` with a test schema) |
  | AC-008 refresh | e2e: the access expiry is set to the past, the page loads without a redirect, and the row has new tokens. Integration (stub issuer): two concurrent refreshes both succeed; `invalid_grant` deletes the row; a timeout keeps it |
  | Sign-in edge cases | e2e: three tabs start sign-in, then each completes and lands on its own page. Integration: unknown state restarts sign-in once; Keycloak `error=` restarts once; a token timeout renders the error page |
  | Session cleanup | integration: `deleteExpiredSessions` removes rows past `refresh_expires_at` + 1 day only |
  | AC-065 | integration: start the app with `APP_DEFAULT_TZ=US/Eastern`; it exits 1, and the log names the variable. `UTC` starts |
  | AC-080/081 | integration (route handlers) and the Compose healthcheck; ready returns 503 with Postgres stopped |
  | AC-082/083, QS-007 | e2e: after a page load, the trace id from the response header `traceparent` (and the log line with it) appears in the collector's file export within 10 s |
  | AC-063 (partial) | e2e: the collector export has no `code=` or `state=` from the callback URL |
  | QS-004 | e2e: Sign out with a cross-site `Origin` is rejected and the session survives; the back-channel route rejects unsigned tokens |
  | QS-005 | e2e: axe at 360 and 1280 px on the shell and the signed-out states: 0 serious or critical |
  | Dead-lettered job | integration: a handler that throws lands in `overdue.sweep.dead` |
  | Migrations | integration: the migrator runs `0001`–`0003` twice; the second run does nothing. `0003` exists to prove the `-- no-transaction` path (`nextjs-tier1.md` step 8): it runs `DROP INDEX CONCURRENTLY IF EXISTS` first, so a rerun replaces an INVALID index left by a failed build |
  | Shell visual | `@visual` at 390, 768 and 1440, light and dark, against `docs/ui/screens/shell.html`, and the signed-out page against its approved screen (`/ui-design 0`) |
- **Build readiness:**
  - Values:
    - `APP_DEFAULT_TZ`: `UTC` in `.env.example` (AC-060 fresh install),
      validated against `TIME_ZONES` (Decisions).
    - Session lifetimes come from the realm: SSO idle 30 min and max 10 h
      (AC-007), access token 5 min (Keycloak default). The app keeps
      `refresh_expires_at` from `refresh_expires_in`, and a request after it
      is AC-007.
    - Cookies:
      - `__Host-session`: random 32 bytes, base64url, `HttpOnly; Secure;
        SameSite=Lax; Path=/`, no Max-Age (session cookie)
      - `__Host-login-<state prefix>`: sealed state, nonce, verifier and
        returnTo, Max-Age 600, one per flow, at most 5
      - `__Host-logout`: sealed id_token (absent when no row existed), Max-Age 600
      - `__Host-signed-out`: sealed state for the signed-out page, Max-Age
        600, cleared on first read, so it survives a wait on Keycloak's
        confirmation page
      - All four: `HttpOnly; Secure; SameSite=Lax; Path=/`. Lax, because
        every return from `auth.localhost` (another site) is a top-level GET;
        Strict would drop them
    - Sign-in retry: the restart after a failed callback marks the new
      `state` with a `.r` suffix. The callback reads the mark from the URL,
      so it holds even when the cookie is lost: a failure on a marked state
      goes to the error page, which ends a lost-cookie redirect loop. A
      forged mark only reaches the error page sooner
    - Timeouts: Keycloak token and refresh 5 s, sign-out probe 2 s, DB
      statement 5 s in the app, 30 s in the worker (one owner's sweep),
      `/health/ready` `SELECT 1` 1 s.
    - Body limits: Caddy 64 KB, Next `serverActions.bodySizeLimit` 64 KB.
    - Pools: app `pg.Pool` max 10, worker max 4, migrator 1; Postgres
      `max_connections` 100 leaves room for Keycloak. No connection is held
      across a Keycloak call.
    - Realm (template `docker/keycloak/realm.json`): SSO idle 30 min, max
      10 h, access token 5 min, "Revoke refresh token" off, client `todo-app`
      confidential with PKCE S256, exact redirect and post-logout URIs,
      back-channel URL `http://app:3000/auth/backchannel-logout` with
      "session required" on, registration on; client `todo-ops` (service
      account, `view-users`) for AC-064.
    - Initials rule: Decisions.
  - Screens ↔ data: the shell shows initials and "Signed in as <display name
    or username>" from `SessionUser`. The signed-out page's states come from
    `status`. The Signed out page is not designed yet: `/ui-design 0` comes
    before `/build 0` (product owner, 2026-12-17).
  - Request path: browser → Caddy (TLS, 64 KB limit, `X-Forwarded-For/Proto/Host`,
    `Host` unchanged) → app:3000. Next's Server Action Origin check compares
    `Origin` with `X-Forwarded-Host`/`Host`, so there's no `allowedOrigins`.
    Nothing rate-limits or audits by IP. Caddy answers 404 for
    `/auth/backchannel-logout`.
    - Keycloak → `http://app:3000/auth/backchannel-logout` directly.
    - app → `https://auth.localhost` through the Compose alias on Caddy, with
      `NODE_EXTRA_CA_CERTS` set to Caddy's root (a shared read-only volume).
    - CSP (from `proxy.ts`): `default-src 'self'; script-src 'self'
      'nonce-…' 'strict-dynamic'; style-src 'self' 'nonce-…';
      style-src-attr 'unsafe-inline' (React, Base UI positioning and the
      entry delay set `style` attributes); img-src
      'self' data:; form-action 'self' https://auth.localhost;
      frame-ancestors 'none'; base-uri 'none'`, plus HSTS. `form-action`
      names Keycloak because Sign out redirects to it after a POST.
  - Runtime prerequisites:
    - Node's own ICU and tz data serve both `Intl.supportedValuesOf` and
      `Intl.DateTimeFormat` with a `timeZone`. The OS needs no tzdata and
      Postgres no tz rules.
    - Fonts are bundled at build by `next/font/local`.
    - sharp is not used: no images. `allowBuilds: sharp: false`.
    - Checked in the pinned image `node:26.14.0-bookworm-slim@sha256:c54438ba…`
      (run by the product owner, 2026-12-29): 418 zones, ICU 78.3, tz 2026e,
      `UTC` not listed (hence the Decisions row). Local Node 26.15.0 gave the
      same list with tz 2026a.

## Dependencies
For slice 0 and what every slice shares. Approving this design approves this
table, and `/build` installs these exact versions.
- npm facts are from the registry on 2026-12-17.
- Advisories: `scaffold-next check` passed ("42 pinned versions hold
  (registry, licence, age, OSV)"), and OSV has none for `@axe-core/playwright`
  4.14.1 or `axe-core` 4.14.1.
- Single maintainer on security-critical code: `openid-client`, `jose` (one
  long-standing maintainer, both widely used; no alternative in the tier 1
  stack) and `pg`. Flagged, accepted as in `tiers.md`.

| Package / tool / image | Version | Licence | Last release | Maintainers | Advisories | Why, and the alternative |
|---|---|---|---|---|---|---|
| next | 16.5.0 | MIT | 2026-12-02 | 4 | none | framework (tier 1) |
| react, react-dom | 19.3.1 | MIT | 2026-10-14 | 2 | none | framework |
| kysely | 0.29.9 | MIT | 2026-11-12 | 2 | none | typed queries, Migrator; alt: raw `pg` (no types) |
| pg | 8.23.1 | MIT | 2026-09-30 | 1 ⚠ | none | Postgres driver; no maintained alternative Kysely supports as well |
| openid-client | 6.9.1 | MIT | 2026-11-20 | 1 ⚠ | none | OIDC code flow + PKCE, refresh, end-session; alt: hand-written OIDC (security risk) |
| jose | 6.3.0 | MIT | 2026-12-05 | 1 ⚠ | none | back-channel logout token verification; AES-GCM sealing uses `node:crypto` |
| pg-boss | 12.41.0 | MIT | 2026-12-04 | 1 | none | scheduled job in Postgres; alt: `setInterval` in the app (no overlap control, no dead letter) |
| zod | 4.6.7 | MIT | 2026-10-12 | 1 | none | env and action input validation |
| pino | 10.4.0 | MIT | 2026-10-02 | 4 | none | JSON logs to stdout |
| @opentelemetry/api | 1.10.0 | Apache-2.0 | 2026-10-20 | 6 | none | traces, trace id for R7 |
| @opentelemetry/sdk-node, exporter-trace-otlp-http, exporter-metrics-otlp-http, instrumentation-http | 0.302.0 | Apache-2.0 | 2026-12-02 | 6 | none | SDK, OTLP export, HTTP spans |
| @opentelemetry/sdk-metrics, resources | 3.1.2 | Apache-2.0 | 2026-12-02 | 6 | none | metrics, service resource |
| @opentelemetry/semantic-conventions | 1.45.0 | Apache-2.0 | 2026-11-06 | 6 | none | attribute names |
| @opentelemetry/instrumentation-undici | 0.36.1 | Apache-2.0 | 2026-12-03 | 6 | none | spans for Keycloak calls (fetch) |
| @opentelemetry/instrumentation-pg | 0.79.1 | Apache-2.0 | 2026-12-03 | 6 | none | DB spans (AC-082); values not recorded |
| @opentelemetry/instrumentation-pino | 0.72.1 | Apache-2.0 | 2026-12-03 | 6 | none | trace_id in logs (AC-083) |
| @base-ui/react | 1.9.0 | MIT | 2026-10-09 | 8 | none | headless components (`rules/web.md`) |
| typescript (dev) | 5.9.3 | Apache-2.0 | 2025-09-30 | 7 | none | type-check |
| @types/node (dev) | 26.6.11 | MIT | 2026-11-26 | 1 | none | types |
| @types/react (dev) | 19.3.3 | MIT | 2026-11-25 | 1 | none | types |
| @types/react-dom (dev) | 19.3.0 | MIT | 2026-09-09 | 1 | none | types |
| @types/pg (dev) | 8.23.1 | MIT | 2026-08-17 | 1 | none | types |
| tailwindcss (dev) | 4.3.3 | MIT | 2026-07-16 | 3 | none | styles from the tokens |
| @tailwindcss/turbopack (dev) | 4.3.3 | MIT | 2026-07-31 | 3 | none | Tailwind in Turbopack |
| eslint (dev) | 10.16.0 | MIT | 2026-11-27 | 2 | none | lint, module-boundary rules |
| eslint-config-next (dev) | 16.5.0 | MIT | 2026-12-02 | 3 | none | Next lint rules (peer warnings expected) |
| kysely-codegen (dev) | 0.20.0 | MIT | 2026-02-16 | 1 | none | `db-types.ts` from the migrated DB |
| vitest (dev) | 5.1.2 | MIT | 2026-11-25 | 5 | none | unit and integration |
| jsdom (dev) | 31.0.1 | MIT | 2026-11-13 | 6 | none | client component tests |
| @vitejs/plugin-react (dev) | 6.3.1 | MIT | 2026-12-02 | 3 | none | JSX in Vitest |
| @testing-library/react, /dom (dev) | 16.3.3, 10.4.2 | MIT | 2026-08-27, 2026-09-13 | 18 | none | component tests |
| @testcontainers/postgresql (dev) | 12.2.2 | MIT | 2026-11-19 | 1 | none | real Postgres in integration tests |
| @playwright/test (dev) | 1.65.2 | Apache-2.0 | 2026-12-01 | 5 | none | e2e and visual |
| **@axe-core/playwright (dev), new** | 4.14.1 (pulls `axe-core` ~4.14.1) | MPL-2.0 (file-level copyleft; we don't modify or ship it) | 2026-11-24 (axe-core 2026-11-16) | 5 (axe-core 4) | none | QS-005 asks for axe in e2e; not in `tier1-versions.json`; alt: none that runs axe rules. Add to that file on approval |
| next-devtools-mcp (dev) | 0.4.2 | MIT | 2026-11-28 | 1 | none | dev-server diagnostics |
| create-next-app (scaffold only) | 16.5.0 | MIT | 2026-12-02 | 3 | none | run once by `scaffold-next` |
| Node | 26.14.0 | MIT | 2026-12-01 | - | - | runtime, `.nvmrc` |
| pnpm | 12.26.0 | MIT | 2026-12-02 | 2 | none | `packageManager` |
| image `node:26.14.0-bookworm-slim` | `sha256:c54438ba7af5c051f986abcbd084d07111a0c442343f3c27941806a4dddcb57c` | MIT (Node) / Debian | 2026-12-01 | Docker official | - | base for app, worker, migrator |
| image `postgres:18.6-bookworm` | `sha256:f1ea2a1a4fb7b68d4836be1fdcb8a6466a89b072158bf9d97663600538c294c5` | PostgreSQL | 2026-11-05 | Docker official | - | database; 18.7 (2026-12-16) is under the 3-day age, move after 2026-12-19. Same image in Testcontainers |
| image `quay.io/keycloak/keycloak:26.8.2` | `sha256:8671e6d0c04be1cbad611282a4f01180c548af08a2b028686b00245e90c24406` | Apache-2.0 | 2026-12-14 | Keycloak project | - | identity provider (spec); 26.8.3 (2026-12-15) is under the 3-day age |
| image `caddy:2.11.9-alpine` | `sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Apache-2.0 | 2026-11-13 | Caddy project | - | TLS proxy (ADR 0004); alt: nginx with mkcert certs (two tools) |
| image `otel/opentelemetry-collector-contrib:0.167.0` | `sha256:f563e1c93442c64c14b6922c9ec92ef611b74af509987e17014e685d64f2b8d0` | Apache-2.0 | 2026-12-11 | OTel project | - | collector; contrib for `filelog` and `file` exporter |
| image `mcr.microsoft.com/playwright:v1.65.2-noble` | `sha256:d25b33f3d4d72b7cdc149823ebe8ced8df5d9cd2ceb543cfc92e1bfac071d2e5` | Apache-2.0 | 2026-12-01 | Microsoft | - | pinned e2e and visual-test container |
| Actions (CI) | pinned by commit SHA in `/build 0` | - | - | - | - | `actions/checkout`, `actions/setup-node`, `pnpm/action-setup`; SHAs resolved when written |

## Test environment
| Level | Runs with | Data and auth |
|---|---|---|
| Unit | `pnpm test:unit` (Vitest, node and jsdom) | pure functions (initials, R1, R9, dates), `FormState` reducers. Fake `Clock`, fake session loader |
| Integration | `pnpm test:int` (Vitest + Testcontainers `postgres:18.6-bookworm@sha256:f1ea…`) | the real migrator, then a container snapshot restored between tests. Users and data are made with module functions. OIDC through a local stub issuer (jose keys) |
| E2E | `scripts/e2e.sh` | `compose.e2e.yaml` (the production images + Caddy + Keycloak + collector) and Playwright in `mcr.microsoft.com/playwright:v1.65.2-noble@sha256:d25b…` with host networking. A realm import from the template; test users are created per run with `kcadm` and random passwords, never committed. Session expiry is forced with `psql` in the e2e Postgres. `@idp-down` tests stop and restart Keycloak. Projects: chromium, firefox and webkit with JS, chromium without JS |
| Visual | `scripts/e2e.sh --visual` (same container) | `@visual` at 390, 768 and 1440 px, light and dark. Fixture user and data seeded per run; baselines only from that container |
| Load (slice 1) | `scripts/load.ts` (Node `fetch`, our own; k6 is AGPL) | 100 users × 50 lists × 500 todos, seeded by SQL, with one `auth_session` row each whose access and refresh expiry lie past the run, so no request refreshes (the app never uses the access token otherwise). p95 is read from the app's server spans in the collector export. QS-002 (slice 2) seeds the worst case: every todo open, unflagged and due yesterday, so the sweep flags all 2.5 M in one run |

CI (`.github/workflows/ci.yaml`): install `--frozen-lockfile`, lint,
type-check, `tools/tokens.py --verify`, unit, integration, codegen drift,
`docker build` of the three targets, then `scripts/e2e.sh` with the visual
tests.

## Data model and migrations
Database `todo`. Owner role `todo_migrator` (DDL); the app and worker use
`todo_app` (DML on `public` and `pgboss` through default privileges; the
worker needs `pgboss`, and the app has it only because the two share one
role, accepted to keep one role). Keycloak
uses its own database and role. All are created by `docker/postgres/init.sh`
from `.env`.

| Table | Module | Columns (keys that are hard to change in bold) | Slice |
|---|---|---|---|
| `app_user` | identity | **`id uuid PK default uuidv7()`**, **`keycloak_sub text unique not null`**, `username text not null`, `display_name text null`, `email text null`, `created_at`, `updated_at` | 0 |
| `auth_session` | identity | **`id_hash bytea PK`** (SHA-256 of the cookie value), `user_id → app_user ON DELETE CASCADE`, `idp_sid text null` (index, created CONCURRENTLY), `id_token_enc`, `access_token_enc`, `refresh_token_enc` (AES-256-GCM, `bytea`), `access_expires_at`, `refresh_expires_at timestamptz`, `flash jsonb null` (slice 1), `created_at` | 0 |
| `todo_owner` | todos | **`owner_id uuid PK → app_user ON DELETE CASCADE`** (the one cross-module FK), `timezone text not null`, `settings_version int`, `lists_order_version int` | 0 |
| `todo_list` | todos | **`id uuid PK`**, `owner_id → todo_owner CASCADE`, `name text`, `position int`, `version int`, `contents_version int`; `UNIQUE (owner_id, position) DEFERRABLE INITIALLY DEFERRED`; `UNIQUE (id, owner_id)` | 1 |
| `todo` | todos | **`id uuid PK`**, `(list_id, owner_id) → todo_list (id, owner_id) CASCADE`, `title text`, `due_date date null`, `done bool`, `overdue bool`, `position int`, `version int`; `UNIQUE (list_id, position) DEFERRABLE INITIALLY DEFERRED`; partial index `(owner_id, due_date) WHERE NOT done AND NOT overdue AND due_date IS NOT NULL` (slice 2) | 1 |
| `todo_undo` | todos | **`owner_id PK → todo_owner CASCADE`**, `token bytea`, `kind text check in ('delete','complete')`, `list_id`, `todo_id`, `snapshot jsonb null`, `shown bool` | 3 |

Rules every slice keeps:
- **Versions** start at 1 and go up by 1 on each write R6 names. Moves
  change only `contents_version` or `lists_order_version`. The overdue flag
  changes no version.
- **Limits** are checked under a lock. A list create locks `todo_owner FOR
  UPDATE` and counts; a todo create locks its `todo_list` row (AC-012,
  AC-022).
- **Overdue.** Every statement that sets `overdue` (create, edit,
  complete, reopen, Undo restore, Mark all done, the sweep and the timezone
  recompute) runs in a transaction that has first locked the owner row,
  then computes the flag from `localDate(clock, timezone)` read in that
  same statement (AC-050). Each slice inherits this rule.
- **Owner lock.** Every write transaction in `todos` starts with `SELECT
  timezone FROM todo_owner WHERE owner_id = $1`: `FOR NO KEY UPDATE` when
  it changes more than one todo row (the sweep, Mark all done, Clear
  completed, Delete list, moves, the timezone recompute), `FOR SHARE`
  otherwise. Multi-row writes of one owner therefore run one at a time,
  and a single-row write locks one todo, so no cycle and no deadlock. The
  sweep (slice 2) runs `UPDATE
  todo SET overdue = true WHERE owner_id = $1 AND NOT done AND NOT overdue
  AND due_date < $today` (AC-051–053). A timezone change takes the row lock
  (`UPDATE todo_owner`) and recomputes every flag of that owner. The share
  lock makes the two wait for each other, so the flag is always computed
  with the zone that is current at commit. Test: integration runs a sweep,
  a create, Mark all done, Delete list and a timezone change concurrently;
  no deadlock, and the flags match a serial run.
- **Sweep cost** (QS-002, < 60 s). Worst case: 100 owners × 25k todos all
  due yesterday, 2.5 M non-HOT updates (`overdue` is in an index
  predicate). Estimate, unmeasured: about 1 s per 25k-row owner, so ~100 s
  run one owner at a time. The sweep therefore runs 4 owners at once (the
  worker's pool of 4): ~25 s. One owner's transaction has a 30 s statement
  timeout, about 30× its estimate, so a single owner doesn't time out on
  every run (AC-052). The timezone recompute of one owner (~1 s for 25k)
  fits the app's 5 s. Slice 2 measures both against these budgets before
  merge; a miss is a design change at that slice's gate.
- **Overview counts** (slice 1): open and overdue counts per list come from
  one `GROUP BY list_id` over the index `todo (owner_id, list_id) WHERE NOT
  done`.
- **Sessions** past `refresh_expires_at` are deleted daily by the worker
  (one day of grace). Sessions hold the encrypted id token, which carries
  the name and email.
- **Undo** follows ADR 0006: every other write by the user deletes the slot.
  A render deletes it, unless that render is the one showing its flash
  (which sets `shown`).
- **Flash** is stored on the session row, not in a cookie, because a Server
  Component render can't clear a cookie. `takeFlash()` is `UPDATE …
  SET flash = NULL RETURNING flash`.
- **Migrations** are expand-only, run by `migrator` before the app starts.
  Contract steps ship in a later release with their own approval. There are
  no down-migrations.
- **pg-boss.** The migrator also runs `pg-boss migrate` and creates the
  queues in `QUEUES`. Creating a queue is DDL in pg-boss 12, and the app role
  can't run DDL.

## Security
**Permissions.** Every page and action in `(app)` calls `requireSession()`
(through the layout and `defineFormAction`). Every `todos` function takes the
`OwnerId` from the session, never from the form. Public routes are only
those in R8.

| Threat (STRIDE) | Where | Mitigation | Test |
|---|---|---|---|
| Spoofing: stolen or guessed session | `__Host-session` | 256-bit random id, only its SHA-256 stored; `HttpOnly; Secure; SameSite=Lax`; rotated at sign-in; tokens never reach the browser | integration (session), e2e cookie flags |
| Spoofing: login CSRF, code injection | `/auth/login`, `/auth/callback` | PKCE S256, `state`, `nonce` in a sealed single-use `__Host-login-<state>` cookie per flow; issuer and audience checked by openid-client | integration with a stub issuer: wrong state, replayed cookie, wrong nonce |
| Spoofing: forged back-channel logout | `/auth/backchannel-logout` | jose verifies against the realm JWKS: `iss`, `aud`, `events` contains the back-channel event, `sid` present, no `nonce`, `iat` within 2 min. Caddy doesn't expose the path | integration (AC-006 invalid cases) |
| Spoofing: next person on a shared computer | Sign out with no app row | end-session with `client_id` still ends the Keycloak session (Decisions) | e2e |
| Spoofing: crafted signed-out state | `/signed-out` | state only from a server-set sealed cookie | e2e |
| Tampering: cross-site POST | every Server Action | Next's Origin/Host check, `SameSite=Lax`, CSP `form-action` | QS-004 e2e over every state-changing route |
| Tampering: lost update | every write | versions (R6) | per slice |
| Tampering: open redirect | `returnTo` (R9), `post_logout_redirect_uri` | `parseReturnTo`; Keycloak client allows only the exact redirect URIs | unit: `//evil`, `/\evil`, `https://evil`, `%2F%2F`, control chars |
| Repudiation | writes | one log event per business event with user id and trace id | QS-007 e2e |
| Information disclosure: another user's data | every route | owner scoping at the `todos` seam, the same 404 for missing and foreign ids (R3) | QS-003 e2e over every route (slice 1 on) |
| Information disclosure: content or tokens in telemetry | logs, spans, anything on stdout | ids only. The pg instrumentation doesn't record parameter values; pino `redact` for token fields; the error serializer keeps a pg error's `code`, `constraint` and `table` and drops `detail`, `where` and `message` beyond the code; Next's unhandled-error output goes through the same logger (`onRequestError`); a span processor drops the query string of `/auth/*` URLs (`code`, `state`); Caddy access logs off | QS-008 marker e2e (slice 1), including a forced constraint error; callback query check (slice 0) |
| Information disclosure: tokens at rest | `auth_session` | AES-256-GCM with `SESSION_TOKEN_KEY` from `.env` (not committed) | integration: the row holds no plaintext token |
| Denial of service | Caddy, actions | 64 KB request bodies, list and todo caps, 5 s DB statement timeout. No rate limiting: accepted, local only (ADR 0004) | - |
| Elevation of privilege: a missing auth check | Server Actions | `defineFormAction` loads the session for every action. The only exceptions are the two `definePublicAction`s (`signOut`, `retryIdpSignOut`), which read no user data. A lint rule rejects `'use server'` exports built otherwise | QS-004 e2e (incl. both public actions); lint |
| Elevation of privilege: purge deletes a live user | `src/ops/purge-user.ts` | deletes only on an authenticated 404; anything else exits 2 | integration with a stub admin API: 200, 404, 401, 500, timeout |
| Elevation of privilege: SQL | DB | Kysely parameters; the app role has no DDL | lint (no `sql.raw`) |
| Secrets in the repo | `.env`, realm import | `scripts/init-secrets.sh` writes `.env` (gitignored); the realm file has `${ENV}` placeholders only | CI secret scan of the tree |

## Observability
- **Traces.** Next.js spans plus the http, undici and pg instrumentations
  go to the collector over OTLP/HTTP. The worker starts a root span per job
  run and per owner (slice 2). The trace id is the correlation id, shown on
  the R7 page.
- **Logs.** pino JSON on stdout with `trace_id` and `span_id`. Docker
  json-file logs carry the compose service label. The collector's `filelog`
  receiver reads `/var/lib/docker/containers` (read-only mount) and keeps
  `app` and `worker`.
  - Why filelog and not OTLP logs: it is the `nextjs-tier1.md` pattern,
    it needs no extra packages (`sdk-logs` and a log exporter), and it also
    catches what Next and Node write to stdout outside pino, which is
    exactly what QS-008 must see.
  - Works on rootful Docker Engine on Linux (the operator's machine and
    CI's `ubuntu` runners). Rootless Docker and Docker Desktop keep logs
    elsewhere and aren't supported; the README says so.
- **Collector export.** `otlphttp` in, then the `file` exporter (traces and
  logs as JSON lines under a volume, read by the e2e tests) and `debug`.
- **Log events (one per business event):**
  - `auth.signed_in`, `auth.signed_out`, `auth.idp_unreachable`
  - `auth.refreshed`, `auth.refresh_failed`
  - `auth.backchannel_ended`, `auth.backchannel_invalid` (error)
  - `app.config_invalid` (error, AC-065)
  - per later slice: `lists.created`, `todos.created`, … `overdue.sweep_done`,
    `overdue.owner_failed` (error)
- **Metrics:** no custom metrics. No AC or QS needs them: QS-001's p95
  and QS-002's duration are read from spans. `sdk-metrics` and the metrics
  exporter stay in the Dependencies table only because the tier 1 scaffold
  wires them; the HTTP duration histogram they export costs nothing and
  nothing depends on it.
- **Alerts:** none; alerting is a spec non-goal.
- **Health:** `/health/live` returns 200 with no checks. `/health/ready` runs
  `SELECT 1` within 1 s and returns 200 or 503 (AC-081). The template's
  "no pending migrations" check is left out: the spec defines readiness as
  Postgres reachable, and the app starts only after the migrator completes.

## Accessibility
WCAG 2.2 AA (QS-005), on top of the approved foundation in `docs/ui/`:
- **Flash after a full page load.** A `role="status"` region isn't announced
  on load, so the flash text is also prefixed to the document `<title>`
  ("List created: Groceries · Todo"), which screen readers read on load.
  Focus stays at the document start; the fragment scrolls the item into
  view.
- **Errors (R2).** Each field has `aria-invalid` and `aria-describedby` on
  its inline error; the first invalid field gets `autofocus` in the
  re-render. The R6 and R7 panels are `role="alert"`.
- **Shell.** The initials link has the accessible name "Signed in as …"
  (AC-004). Sign out is a real `<button>`.
- **Moves.** Move up and Move down are buttons, so drag has an alternative
  that needs no pointer (2.5.7). Targets are at least 24 × 24 px (2.5.8).
- **Motion.** The entry motion runs only under
  `prefers-reduced-motion: no-preference` (brief motion spec).
- **Disabled controls.** In-flight disabling (AC-028) uses `disabled` on
  the buttons only; inputs stay readable.
- **Checks:** axe in e2e at 360 and 1280 px for every state the e2e covers
  (QS-005), in light and dark.

## Rollout and rollback
- **No feature flags.** Each slice ships whole.
- **Deploy** (ADR 0005): `scripts/deploy.sh <ref>` builds three images tagged
  with the sha. Then it runs `migrator` (expand SQL, `pg-boss migrate`,
  queues), starts `app` and `worker`, and waits for `/health/ready`. It
  stops `worker` before `migrator` runs, so no old worker meets a newer
  `pgboss` schema; a cron run missed in that window is caught up by the
  next one (AC-053).
- **Rollback:** `scripts/deploy.sh <previous sha>`. The previous app runs on
  the newer schema, because migrations are expand-only.
- **pg-boss upgrades** that change its schema version ship as their own
  release, with "no rollback past this release" in the PR's rollback notes:
  an older pg-boss refuses the newer `pgboss` schema. There is no automated
  path back past one; the operator decides case by case (product owner,
  2026-12-29: no pre-migration backup).
- **Data:** there is no data rollback. A contract migration is a separate,
  approved release.
- **Secrets:** `scripts/init-secrets.sh` writes `.env` once. Rotating
  `SESSION_TOKEN_KEY` signs everyone out (their tokens can't be decrypted).
  The README says so.

## Traceability
The slice map says which slice covers each AC and QS; each slice's file
traces its ids to components and test levels. Slice 0's are in "Proven by"
above.

## Open questions
| # | Question | Owner |
|---|---|---|
| 1 | Spec edit for AC-060: the options become `'UTC'` plus Node's list (decided 2026-12-17; the text in `spec.md` still says Node's list only) | product owner |
| 2 | Spec edit for AC-004: the initials rule (decided 2026-12-17, see Decisions) | product owner |
| 3 | Spec edit for AC-005/AC-007: Sign out with no live session never detours through sign-in and still ends the Keycloak session (decided 2026-12-17, revised the same day) | product owner |
| 4 | R7 when Postgres is down, a failed sign-in callback, and Sign out with Postgres down. **Decided 2026-12-29 (product owner):** `error.tsx` shows a generic "Something went wrong. Try again." page with "Reference: <trace id>"; on Sign out the cookie stays and the user is still signed in. Screen in `/ui-design 0` (`docs/ui/map.md`, Generic error); spec line pending | product owner (spec edit) |
| 5 | Undo refused at 500 (AC-022/AC-029) copy and way out (STATUS, Late questions); blocks slice 3 | product owner |
| 6 | Keycloak sign-in and registration theme: scope and deployment (STATUS, Late questions); no slice until answered | product owner |
| 7 | A stored timezone that a later Node/ICU drops from the list: the overdue rule keeps working (Intl still accepts it as an alias), but what does Settings show? Proposed: keep it selected as an extra option until the user saves another. Proposal accepted 2026-12-29; `/design 2` details it | - |
| 8 | Spec edits the design needs: AC-064 gains exit code 2 ("Keycloak lookup failed, nothing deleted"); R8 adds `/auth/login` to the public routes. Accepted 2026-12-29; spec text edit pending | product owner (spec edit) |
| 9 | Template-wired items with no AC or QS behind them: the metrics SDK and exporter, and the dead-letter queues. **Decided 2026-12-29: keep**, as the tier 1 template wires them | - |
