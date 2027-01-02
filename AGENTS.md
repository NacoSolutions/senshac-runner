# Senshac Runner

This is the focused CI and local-runner repository. It owns the rootless,
distroless OCI runner image, which packages CI tools directly, plus Podman/Act
execution and image publishing. The separate devenv environment supports
developer shells and tooling. This repository does not own the Astro
application, Tina content, or media processing.

The live web repository remains the checkout supplied to the runner. Validate
runner changes against a clean web checkout before changing image tags or
workflow ownership. This repository also owns Bun-based tooling used by the
container images and CI runner builds.

## Agent guidance

Apply [Senshac Agent Principles](.agents/skills/senshac-agent-principles/SKILL.md)
to every focused change. The principles are direct execution, instruction
specificity, positive phrasing, defense in depth, gentle coding, and token
economy.

Use these focused role skills for their corresponding work:

- [Runner Environments](.agents/skills/runner-environments/SKILL.md) for
  rootless Podman image builds, smoke tests, and Act producer/consumer validation.
- [Runner Dependencies](.agents/skills/runner-dependencies/SKILL.md) for
  flake, developer-shell manifest, and runner contract checks.

## Checks and delivery

- Before completion, run `python3 -m unittest discover -s tests -v` and
  `for script in scripts/*; do bash -n "$script"; done`; both must exit zero.
- Keep `.warren/config.yaml` free of `agentImage`; Warren instances own the agent image.

## Seeds and Mulch

This repository uses the pinned devenv tools `seeds` (Seeds) and `mulch` (Mulch).

- Run `seeds prime` at session start or after context compaction; use `seeds ready`
  to find unblocked work. Track work with Seeds rather than ad hoc task files.
- Run `mulch prime` at session start to load relevant project expertise. Before
  finishing a task, use `mulch record` for durable conventions, decisions, or
  failures that future agents should know.
- Keep `.seeds/`, `.mulch/`, and their merge-union entries in `.gitattributes`
  under version control. Run the commands through the project devenv environment
  (`devenv seeds ...` / `devenv mulch ...`) when the host does not provide them directly.
- On a fresh checkout, bootstrap with `seeds init` and `mulch init`, then create or
  claim work with `seeds create`/`seeds update`; validate both stores with `seeds doctor`
  and `mulch validate` before committing tracker changes.
- Runner-image work must preserve the producer/consumer boundary: this repo
  produces the image, while the web checkout consumes an immutable image digest.

## Portable rules and CLI skills

Load `.agents/rules/` for Caveman ultra, direct execution, positive phrasing,
defense in depth, gentle coding, token economy, and llm-shorthand. Load
`instruction-specificity.md` when authoring agent guidance. Run the checks under
"Checks and delivery" before completion. Load role-specific skills for the implementation surface.

## Agent skills

### Issue tracker

Issues, specs, and plans are tracked git-natively in Seeds (`seeds`, `.seeds/`), analyzed and prioritized across dependency graphs with Terrarium (`terrarium`), and paired with Mulch (`mulch`, `.mulch/`) for structured expertise, decisions, and outcomes. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role triage label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) applied via `seeds label` and ranked with `terrarium triage` / `terrarium priority`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root), paired with Mulch (`mulch prime` / `mulch query` / `mulch record`) for structured conventions and decisions. See `docs/agents/domain.md`.
