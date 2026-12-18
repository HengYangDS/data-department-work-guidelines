# Tasks: align-skill-proof-and-ci-cache

## 1. Align the two declarations

- [x] 1.1 Change the `ethos.prove.skills` capability command in
      `.agents/skills/data-department-work/package.toml` to
      `["ethos", "prove", "--host", "--execute", "--gate", "skills", "--json"]`. Met when the
      capability's `command` array equals the activation `post_checks` entry word for word and
      `ethos prove --host --execute --gate skills --json` passes on the worktree. Met 2026-12-18:
      the array equals `post_checks` (commit `3aaca38b`); on `84ae56cf` the command exited 0 with
      `pass observed`, recorded in
      `build/evidence/align-skill-proof-and-ci-cache/skills-gate-84ae56cf.json`.
- [x] 1.2 Key `MISE_CACHE_DIR` in `.config/ci/verification.toml` by `$CI_RUNNER_ID` beside
      `$CI_CONCURRENT_ID` and state in its comment that each Runner and slot has its own store.
      Met when the parameter reads `$CI_BUILDS_DIR/mise-cache-$CI_RUNNER_ID-$CI_CONCURRENT_ID`
      and the comment above it names the Runner identity. Met 2026-12-18: both hold in
      `84ae56cf` (commit `3aaca38b`).
- [x] 1.3 Regenerate `.gitlab-ci.yml` with `ethos lane project` and record both changes under
      `Unreleased` in `CHANGELOG.md`. Met when `ethos lane project --check --json` reports both
      projections conforming, the two generated jobs carry the new `MISE_CACHE_DIR` line and no
      other generated line changes, and `Unreleased` has an entry for each change. Met 2026-12-18:
      on `84ae56cf` the check exited 0 with `pass conforming`
      (`build/evidence/align-skill-proof-and-ci-cache/project-check-84ae56cf.json`); the diff from
      `afcda906` changes only the two `MISE_CACHE_DIR` lines, and `Unreleased` has one entry per
      change (commit `3aaca38b`).

## 2. Review and check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Met when the findings and their answers are recorded with the reviewer's
      report. Met 2026-12-18: a fresh read-only reviewer of `84ae56cf` reported no must-fix, four
      should-fix and four nits; each is answered in the commit after it
      (`build/evidence/align-skill-proof-and-ci-cache/review-1.md`).
- [x] 2.2 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing. Met 2026-12-18: on `26f4038a`, exit 0, format `passed`,
      project `conforming`, host proof `observed`
      (`build/evidence/align-skill-proof-and-ci-cache/check-26f4038a.out`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full --change align-skill-proof-and-ci-cache --expect-head OID --json`) as the landing
precondition, landing on `dev`, publication to each Forge (which waits on the tagged ETHOS release
carrying the `lane repair-signature` fix, then the pending repair of `aa62305a`), and the Lane's
retirement.
