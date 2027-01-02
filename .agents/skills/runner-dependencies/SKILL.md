---
name: runner-dependencies
description: Check runner dependency manifests (flake.nix, flake.lock, .den/den.toml) and the repository contract tests before and after a dependency change.
---

# Runner Dependencies

Keep the runner image's Nix inputs, the developer shell manifest, and the
runner contract tests in agreement.

## Commands

```bash
python3 -m unittest discover -s tests -v
for script in scripts/*; do bash -n "$script"; done
```

Image tools change in `flake.nix` (`runtimePackages` and `runtime_tools`
metadata), with `flake.lock` committed alongside. Developer-only tools change in
`.den/den.toml`; they do not reach the runner image. After an image tool change,
verify with `scripts/verify-ci-runner-local` (see Runner Environments).

## Acceptance checks

- Both commands above exit zero.
- The dependency diff stays limited to the intended package update and its lock resolution.
