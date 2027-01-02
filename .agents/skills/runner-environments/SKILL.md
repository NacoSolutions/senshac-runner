---
name: runner-environments
description: Build, smoke-test, and Act-validate the rootless Podman runner image and its producer/consumer handoff with a clean web checkout.
---

# Runner Environments

Preserve the rootless Podman boundary used by CI when building, smoke-testing,
or validating the runner image.

## Commands

```bash
CONTAINER_RUNTIME=podman scripts/verify-ci-runner-local senshac-runner:local
SENSHAC_WEB_REPO=/path/to/clean/web/checkout scripts/act-ci
```

Run `scripts/verify-ci-runner-local` after runner image changes. Use
`scripts/act-ci` with a clean web checkout to validate the producer/consumer
handoff. Keep the runner image reference immutable when a consumer records a
published image.

## Acceptance checks

- The local runner build and smoke test exits zero when image tooling is in scope.
- Act validates the clean web checkout with the selected runner image when CI integration is in scope.
