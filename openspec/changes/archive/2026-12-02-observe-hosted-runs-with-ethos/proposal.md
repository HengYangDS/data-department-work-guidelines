# Proposal

## Why

`CONTRIBUTING.md` asks a maintainer to observe a Forge's ref and source jobs before calling a
change or a release delivered there, but names no means, so maintainers have written their own
scripts to wait on GitHub and GitLab runs. Installed ETHOS 0.2.0-beta.12 already reads them:
`ethos publish --observe-hosted --json` returns the runs of the checkout's head on every CI peer
with each peer's state. Read at `dbceb14f` on 2026-12-02, it listed GitLab pipelines 20270 and 20267
and GitHub runs 46867397717 and 46866721615, all passed.

Of the 85 GitHub runs created from 2026-11-25, the day CI moved to ARM macOS alone, to 2026-12-02
20:47 (`gh run list --limit 200 --json databaseId,attempt,createdAt`), six had a first attempt that
GitHub cancelled with no runner and no step, 15 to 16 minutes after it was created: runs
45679852270, 46641839379, 46688928322, 46847689184, 46850644736 and 46861185296 (the jobs of each
run's attempt 1). Each rerun passed. GitHub's annotations on each job say it "was not acquired by
Runner of type hosted even after multiple attempts" and that macOS arm64 runners face capacity
constraints. The guide does not say that such a run tested nothing.

## What Changes

- The "Prove and land" section of Contributing reads a Forge's runs of the head with
  `ethos publish --observe-hosted --json` before calling the Forge delivered, and says that a GitHub
  run cancelled because no hosted runner took it is rerun once.
- Step 3 of "Publish a release" reads the selected peer's state the same way before tagging.
- The Changelog records it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. Searched `openspec/specs` for source jobs, hosted runs, runners and
delivery: the publication requirements ask that a peer's source jobs be observed before its
completion is claimed and do not name the means; the verification requirements govern runner
identities, which this change leaves alone.

## Duties

- **Altered:** none; Contributing binds maintainers, not members' work.

## Impact

- `CONTRIBUTING.md`, `CHANGELOG.md`.
- ETHOS requests 14 (a run that no runner took reported apart from a failure, and `--peer` for the
  observation) would replace the rerun sentence and the reading of one peer's state; nothing is
  built for them here.
