# Tasks: align-skill-proof-and-ci-cache

## 1. Align the two declarations

- [ ] 1.1 Change the `ethos.prove.skills` capability command in
      `.agents/skills/data-department-work/package.toml` to
      `["ethos", "prove", "--host", "--execute", "--gate", "skills", "--json"]`. Met when the
      capability's `command` array equals the activation `post_checks` entry word for word and
      `ethos prove --host --execute --gate skills --json` passes on the worktree.
- [ ] 1.2 Key `MISE_CACHE_DIR` in `.config/ci/verification.toml` by `$CI_RUNNER_ID` beside
      `$CI_CONCURRENT_ID` and state in its comment that each Runner and slot has its own store.
      Met when the parameter reads `$CI_BUILDS_DIR/mise-cache-$CI_RUNNER_ID-$CI_CONCURRENT_ID`
      and the comment above it names the Runner identity.
- [ ] 1.3 Regenerate `.gitlab-ci.yml` with `ethos lane project` and record both changes under
      `Unreleased` in `CHANGELOG.md`. Met when `ethos lane project --check --json` reports both
      projections conforming, the two generated jobs carry the new `MISE_CACHE_DIR` line and no
      other generated line changes, and `Unreleased` has an entry for each change.

## 2. Review and check

- [ ] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Met when the findings and their answers are recorded with the reviewer's
      report.
- [ ] 2.2 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing.

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
publication to each Forge once the pending ETHOS repair allows it, and the Lane's retirement.
