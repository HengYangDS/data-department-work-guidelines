# Design: align-skill-proof-and-ci-cache

## Context

Two configuration files each state a fact another owner already states differently; the proposal
gives both defects. Each edit changes one setting. They share a Change because one architecture
review of 2026-12-18 found both and neither depends on the other.

## Goals / Non-Goals

- Goals: one executing statement of the `skills` proof command across the Skill's two manifests;
  a GitLab MISE cache path that follows the Runner identity, as the verification specification
  requires.
- Non-Goals: no change to `system/gates.toml` or to the gate-registry workaround the same review
  listed as another candidate; no change to the activation post-check; no change to the
  `expected_digest` field and its copy step in
  [CONTRIBUTING](../../../../CONTRIBUTING.md#make-a-change), which the installed `skills` gate
  requires; no change to GitHub's workflow, which uses no shared cache.

## Decisions

- The package capability command mirrors the executing host form that `activation.toml` states
  as the Skill's activation post-check. The activation post-check owns the obligation; the package
  capability mirrors it. Installed ETHOS's skills gate accepts a `command_proof` whose command
  starts with `ethos prove` and records the command string; it does not execute it
  (`ethos/assistants/skills/capabilities.py`, `ethos/assistants/skills/portfolio.py` in the
  installed 0.2.0-beta.16). Choosing the same string as the post-check means a reader who runs
  either gets the same gate result, and the two files no longer differ. `--host` is kept because
  the post-check uses the host graph and the command is a check a maintainer runs, not a proof
  Attestation.
- `MISE_CACHE_DIR` adds `$CI_RUNNER_ID` beside `$CI_CONCURRENT_ID`. `CI_CONCURRENT_ID` numbers
  the slots of one executor; `CI_RUNNER_ID` is the Runner's own numeric ID. The verification
  specification requires review and protected jobs to have distinct Runner identities, accounts,
  execution roots, caches, and credential reachability, so keying the path by the Runner's ID
  gives distinct caches whenever the identities are distinct, including two Runners that share a
  host and builds directory. The numeric ID is chosen over `CI_RUNNER_SHORT_TOKEN` because it is
  a plain identifier, not part of a runner token. Both variables are predefined GitLab job-only
  variables (GitLab predefined-variables documentation, read 2026-12-18), the same kind the line
  already uses.
- `.gitlab-ci.yml` is regenerated with the repository's native projection after the parameter
  changes; it is not edited by hand.

## Risks / Trade-offs

- The next job on each GitLab Runner starts with an empty MISE cache directory and repopulates it
  once. `MISE_DATA_DIR` and `MISE_CONFIG_DIR` stay inside the project directory and do not move.
- If a Runner is re-registered it gets a new `CI_RUNNER_ID`, and its cache starts empty once more;
  no old cache is shared.
- The old `$CI_BUILDS_DIR/mise-cache-$CI_CONCURRENT_ID` directories stay on the Runner host,
  unread by any job. They are harmless; the Runner's owner may remove them.
- The `skills` gate does not execute the package's capability command, so a wrong command string
  is caught only by a reader running it, not by the gate. This Change aligns the string with the
  command the post-check states; a check that compares the two strings is outside this Change.

## Migration Plan

None. Both edits are in place. The generated pipeline is committed in the same Change, and the
repository's own check proves it on the committed head.
