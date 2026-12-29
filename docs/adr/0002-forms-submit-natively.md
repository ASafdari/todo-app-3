# 0002. Submit every form natively to a Server Action, with JS on or off

- Status: Accepted 2026-12-29
- Date: 2026-12-17
- Supersedes: none

## Context and problem
R4 requires every action to work as a plain HTML form post. With JavaScript
on, every action still does a full POST and page load, and nothing updates
in place. Validation, limit, stale-version and stale-confirmation errors
re-render in the POST response with the input kept. Success redirects
(PRG). AC-028 adds disabled submit buttons while a submit is in flight.

Next.js Server Actions meet R4 without JS: the browser posts the form,
`$ACTION_ID` included, to the page URL, and Next runs the action. A
`redirect()` becomes a 303, and otherwise the page re-renders in the POST
response with the `useActionState` state. Once React has hydrated, though,
React intercepts the submit event, sends the action with `fetch` and
updates the page in place. That is what R4 rules out.

## Considered options
1. Server Actions with `useActionState`, submitted natively. One inline
   script (nonce'd, about 20 lines, no React) is a capture listener on
   `window` for `submit`. It stops the event before React's root listener
   sees it, so the browser does its own submission, and it disables the
   form's buttons on the next tick. Links are plain `<a>`, never
   `next/link`, so every navigation is a document load too.
2. Server Actions as Next ships them: soft navigation with JS. Least code,
   but it breaks R4, so the spec needs a change.
3. Plain forms posting to `route.ts` handlers. Errors would be stashed and
   redirected back, so they no longer render in the POST response (a
   change to R4). It also needs our own CSRF check and departs from
   `rules/web.md`.

## Decision
Chosen: **option 1** (product owner, 2026-12-17). It keeps one code path
for JS on and off, which is the path QS-006 tests. It keeps the Origin
check Next does for Server Actions (QS-004). R4 holds without a spec
change. The flash, the Undo expiry and the entry motion all rely on a real
page load. Option 1 also gives that.

## Consequences
- Good: the JS and no-JS projects in e2e exercise the same requests. With
  no `next/link`, nothing prefetches, so no GET consumes a flash or
  expires an Undo behind the user's back.
- Bad / accepted trade-off: it depends on React delegating events to the
  root and leaving the server-rendered `action`/`$ACTION_ID` markup in
  place on hydration. Slice 0 proves it with a Playwright test: with JS on,
  a submit fires a document `load`, and the request is a multipart POST.
  Every React or Next upgrade runs that test.
- Revisit when: that test fails after an upgrade. The fallback is option 3,
  together with a spec change to R4.
