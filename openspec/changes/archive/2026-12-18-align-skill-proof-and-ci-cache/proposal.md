# Proposal: align-skill-proof-and-ci-cache

## Why

Two declarations disagree with the behavior they claim to state.

1. `.agents/skills/data-department-work/package.toml` declares the Skill's `ethos.prove.skills`
   capability command as `ethos prove --gate skills --json`. Without `--host --execute`, installed
   ETHOS only previews the proof plan: run on 2026-12-18, it ran no gate and named
   `ethos prove --execute` as the next step. `.agents/skills/activation.toml` states the executing
   form, `ethos prove --host --execute --gate skills --json`, as the post-check, so the same
   command has two statements and only one of them runs the gate.
2. `.config/ci/verification.toml` sets GitLab's `MISE_CACHE_DIR` to
   `$CI_BUILDS_DIR/mise-cache-$CI_CONCURRENT_ID`. `CI_CONCURRENT_ID` numbers the slots of one
   runner, so a review runner and a protected runner that share a builds directory on one host
   compute one path, while
   [Review and protected CI are isolated](../../../specs/verification/spec.md)
   requires their caches to be distinct.

## What Changes

- `.agents/skills/data-department-work/package.toml`: the `ethos.prove.skills` capability
  `command` becomes `["ethos", "prove", "--host", "--execute", "--gate", "skills", "--json"]`,
  the same command as the activation post-check.
- `.config/ci/verification.toml`: `MISE_CACHE_DIR` names the Runner's ID beside its concurrent
  slot (`$CI_RUNNER_ID-$CI_CONCURRENT_ID`), and the comment above it says why. `.gitlab-ci.yml`
  is regenerated from the parameter; only the two jobs' `MISE_CACHE_DIR` line changes.
- `CHANGELOG.md` records both under `Unreleased`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. Searched `openspec/specs/` for every behavior these edits touch: `verification` states the
cache isolation the CI parameters now meet and the full-proof promise under which the `skills`
gate runs; `guidance-discovery` requires the Skill only to route and carry no rule, which the
command edit leaves intact; `publication` states release and publication obligations these edits
do not touch. No requirement is contradicted or narrowed (`skip_specs: true`).

## Work duties

None. The change alters no duty of a member or an Agent. Searched `docs/` for any statement about
the Skill package manifest, its capability command, or the CI cache directory and found none, so
the charter and its topics state no rule on these files. One rule these edits act under is the
width declared in `.editorconfig` and stated by
[Make a change](../../../../CONTRIBUTING.md#make-a-change) step 4; it is obeyed and not restated.
Other rules on the same acts, named as examples, are Make a change step 5 (`Unreleased` Changelog
entries), [Check](../../../../CONTRIBUTING.md#check) and
[CI and runners](../../../../CONTRIBUTING.md#ci-and-runners), and the verification requirement the
cache edit serves.

## Impact

A reader who runs the package's capability command executes the `skills` gate instead of
previewing it, and the manifest and the activation post-check name one command. On GitLab, each
Runner gets its own MISE cache store, so review and protected jobs no longer share one when they
share a host and builds directory. The first job on each Runner after this change starts with an
empty cache directory.

Compatibility: no breaking change. No installed consumer executes the package's capability
command, which the skills gate only records; `SKILL.md` and its `expected_digest` are unchanged,
and the CI jobs keep their names, rules and scripts, with only the cache path moving.

Out of scope: a check that compares the two command strings, the gate-registry workaround in
`system/gates.toml`, the activation post-check, and GitHub's workflow.
