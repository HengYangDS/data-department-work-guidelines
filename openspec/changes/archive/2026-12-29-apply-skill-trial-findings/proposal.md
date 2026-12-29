## Why

On 2026-12-29 the owner asked for every applicable review Skill and tool to be run against this
repository and for a recommendation list of what remained. The trials (ponytail-review,
writing-runbooks, writing-clearly-and-concisely, simplify, review-router, config-doctor,
worktree-guardian, agent-swarm, knowledge-base, owner-intent, security-review, and the configured
OpenCodeReview scan) left defects in the last Change, guide prose that needs tightening, repeated statements,
and no maintained procedure for the review cycle itself.

## What Changes

- Fix the three defects ponytail-review found in the last Change: the Skill README's upgrade
  command needs `--force` when content differs, `CONTRIBUTING.md` line 33 wraps past the declared
  width, and the rewritten-history map omits the `id` field of `github_runs` and
  `gitlab_pipelines`.
- Rewrite `admit-a-runner.md` and `retire-superseded-downloads.md` as numbered procedures with
  scope, completion evidence, the `API_PATH` placeholder and the irreversibility of removal;
  complete `land-and-publish.md` with the closeout and publish commands, move the cancelled-run
  rerun note to the observe step, remove an em dash and fix the closing sentence; split
  `CONTRIBUTING.md` step 4 into paragraphs and add version checks to its setup.
- Remove repeated statements: retire-command duplication in `publish-a-release.md`, runner links
  in `CONTRIBUTING.md`, and the tree URL in the Skill README prose.
- Add the maintainer guide `docs/guides/review-and-improve.md`, which states the review cycle:
  survey, independent read-only lenses, verify findings, fix at the owner, land a batch, re-review,
  and stop when a fresh pass finds no repository change.
- Record both under `Unreleased`.

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None.

## Impact

`.agents/skills/README.md`, `CONTRIBUTING.md`, `docs/guides/README.md`,
`docs/guides/admit-a-runner.md`, `docs/guides/retire-superseded-downloads.md`,
`docs/guides/land-and-publish.md`, `docs/guides/publish-a-release.md`,
`docs/guides/review-and-improve.md`, `docs/reference/rewrite-map.md`, `CHANGELOG.md`.
