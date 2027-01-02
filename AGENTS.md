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

Use [Bounded Warren Task](.agents/skills/bounded-warren-task/SKILL.md) for
focused autonomous changes. Apply positive phrasing, specific instructions,
defense in depth, gentle coding, direct execution, and token economy. Inspect
the smallest relevant surface, preserve adjacent behavior, and keep edits
limited to the named objective and files. Use repository tools and local
conventions, run a focused quality gate, and commit the completed change;
Warren delivers the branch and pull request.

Use these focused role skills for their corresponding work:

- [Terrarium Triage](.agents/skills/terrarium-triage/SKILL.md) for selecting one owned, unblocked Seed from the canonical Senshac graph.
- [Runner Environments](.agents/skills/runner-environments/SKILL.md) for
  rootless Podman image builds, smoke tests, and Act producer/consumer validation.
- [Runner Dependencies](.agents/skills/runner-dependencies/SKILL.md) for
  flake, developer-shell manifest, and runner contract checks.

## Checks and delivery

- Before completion, run `python3 -m unittest discover -s tests -v` and
  `for script in scripts/*; do bash -n "$script"; done`; both must exit zero.
- Keep `.warren/config.yaml` free of `agentImage`; Warren instances own the agent image.
- Warren delivers the branch and opens the pull request for runs it dispatches.
  This is an exception to push-by-default: agents commit locally and do not push
  or open a PR for Warren-dispatched work.

## Seeds and Mulch

This repository uses the pinned devenv tools `sd` (Seeds) and `ml` (Mulch).

- Run `sd prime` at session start or after context compaction; use `sd ready`
  to find unblocked work. Track work with Seeds rather than ad hoc task files.
- Run `ml prime` at session start to load relevant project expertise. Before
  finishing a task, use `ml record` for durable conventions, decisions, or
  failures that future agents should know.
- Keep `.seeds/`, `.mulch/`, and their merge-union entries in `.gitattributes`
  under version control. Run the commands through the project devenv environment
  (`devenv sd ...` / `devenv ml ...`) when the host does not provide them directly.
- On a fresh checkout, bootstrap with `sd init` and `ml init`, then create or
  claim work with `sd create`/`sd update`; validate both stores with `sd doctor`
  and `ml validate` before committing tracker changes.
- Runner-image work must preserve the producer/consumer boundary: this repo
  produces the image, while the web checkout consumes an immutable image digest.

## Portable rules and CLI skills

Load `.agents/rules/` for Caveman ultra, direct execution, positive phrasing,
defense in depth, gentle coding, token economy, and llm-shorthand. Load
`instruction-specificity.md` when authoring agent guidance. Use the local
`seeds-cli`, `mulch-cli`, and `warren-operations` skills for tracker, expertise,
and Warren work; run the checks under "Checks and delivery" before completion. Load role-specific skills for the implementation surface.

## Agent skills

### Issue tracker

Issues, specs, and plans are tracked git-natively in Seeds (`sd`, `.seeds/`), analyzed and prioritized across dependency graphs with Terrarium (`tr` / `terrarium`), and paired with Mulch (`ml`, `.mulch/`) for structured expertise, decisions, and outcomes. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role triage label vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) applied via `sd label` and ranked with `tr triage` / `tr priority`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` + `docs/adr/` at the repo root), paired with Mulch (`ml prime` / `ml query` / `ml record`) for structured conventions and decisions. See `docs/agents/domain.md`.
