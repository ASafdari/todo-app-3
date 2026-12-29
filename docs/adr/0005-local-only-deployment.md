# 0005. Deploy locally from source; CI proves the images and the stack

- Status: Accepted 2026-12-29
- Date: 2026-12-17
- Supersedes: none

## Context and problem
The spec names Docker Compose, self-hosted, single instance, and no
production host. Slice 0 has to include the deploy pipeline.

## Considered options
1. Publish images to GHCR on merge. The operator pulls and starts them.
2. CI deploys over SSH to a named host (host, domain and secrets not in
   the spec).
3. Local only: no registry. `scripts/deploy.sh` builds the images from a
   commit and starts the stack on the operator's machine. CI proves that
   the images build and that the stack starts and passes e2e.

## Decision
Chosen: **option 3** (product owner, 2026-12-17).
- `scripts/deploy.sh <git-ref>` builds the `app`, `worker` and `migrator`
  targets tagged `todo-*:<sha>` and runs the `migrator` to completion. It
  then starts `app` and `worker` with `APP_VERSION=<sha>` and waits for
  `/health/ready`.
- Secrets live in an untracked `.env`, written once by
  `scripts/init-secrets.sh`. `.env.example` is committed.
- Rollback is `scripts/deploy.sh <previous sha>`. The image is still there
  locally, or gets rebuilt from the commit. Migrations are expand-only, so
  the previous image runs against the newer schema.

## Consequences
- Good: no registry, server credentials or deploy secrets in CI.
- Bad / accepted trade-off: "deployed" means running on one machine. There
  are no immutable published artefacts, so a rebuild of an old commit can
  pick up different base layers unless the digests pin them, and they
  do.
- Revisit when: the app has to run somewhere other than the operator's
  machine. Option 1 is the next step.
