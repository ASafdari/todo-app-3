# 0004. Serve the app and Keycloak over HTTPS through Caddy on *.localhost

- Status: Accepted 2026-12-29
- Date: 2026-12-17
- Supersedes: none

## Context and problem
The session cookie is `__Host-session`, which requires `Secure` and HTTPS
(`nextjs-tier1.md`). Keycloak's issuer URL has to be the same for the
browser (redirects) and for the app container (discovery, token and JWKS
calls). The tier 1 template puts a reverse proxy in front for request-size
limits. The deployment is local only (ADR 0005), and the e2e suite runs
WebKit, Firefox and Chromium (QS-005).

## Considered options
1. Caddy 2.11.9 in front of both. `https://app.localhost` and
   `https://auth.localhost` use Caddy's internal CA. The app container
   resolves `auth.localhost` to Caddy through a Compose network alias and
   trusts Caddy's root with `NODE_EXTRA_CA_CERTS`.
2. Plain HTTP on `localhost:3000` and `localhost:8080`, with a non-`__Host-`
   cookie when the origin isn't HTTPS. Local and e2e would then differ
   from a real deployment, and the issuer hostname needs a workaround.

## Decision
Chosen: **option 1** (product owner, 2026-12-17).
- Caddy sets `request_body max_size 64KB` and passes `X-Forwarded-*`. The
  `Host` header stays as sent, so Next's Server Action Origin check needs no
  `allowedOrigins`.
- Keycloak runs with `KC_HOSTNAME=https://auth.localhost` and
  `KC_PROXY_HEADERS=xforwarded`.
- Keycloak calls the back-channel logout endpoint directly on the internal
  network (`http://app:3000/auth/backchannel-logout`), not through Caddy.
  Caddy answers 404 for that path, so it isn't reachable from outside.
- Browsers resolve `*.localhost` to loopback themselves. That's why the e2e
  and visual-test containers use `network_mode: host`, and Caddy publishes
  443 on 127.0.0.1 only.

## Consequences
- Good: cookies, redirects and the issuer behave as they would on a real
  domain, in every browser.
- Bad / accepted trade-off:
  - A person opening the app locally sees a certificate warning unless
    they trust Caddy's root. The README says how.
  - E2E sets `ignoreHTTPSErrors`.
  - There's no rate limiting: core Caddy has none, and no AC asks for it.
- Revisit when: the app is deployed beyond one machine. Then a real domain
  and an ACME certificate replace the internal CA, and rate limiting gets
  decided.
