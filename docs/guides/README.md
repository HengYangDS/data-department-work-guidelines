---
subject: data-department-work-guidelines:guides
role: index
state: canonical
relations: {}
---

# Maintainer Guides

Purpose: find the maintainer procedure for landing and publishing a change, publishing a release,
retiring superseded downloads, admitting a runner and reviewing the repository.

See also: the [contributor route](../../CONTRIBUTING.md) for the change, check and land
procedure, and the [task map](../README.md) for the current rules.

- [Land and publish](land-and-publish.md): prove the commit, land it on the accepted branch,
  publish it to each Forge, observe each delivered run, and archive the Change.
- [Publish a release](publish-a-release.md): prove and accept the source, tag the edition, write
  its release notes and verify each Forge.
- [Retire superseded downloads](retire-superseded-downloads.md): remove the packages a
  superseding release retires and keep the ones a rollback or current CI needs.
- [Admit a runner](admit-a-runner.md): check a runner's identity, resources, isolation and clone
  path before a job runs on it.
- [Review and improve the repository](review-and-improve.md): survey the installed Skills and
  tools, run read-only review lenses, verify findings, fix at the owner and re-review.

## Reader contract

Each guide is a procedure for a maintainer. Its opening states who runs it and when, what must
already hold before the first step, and the state that ends the procedure, so a reader can tell
from the opening alone whether the guide is theirs and when to stop.

## Identifiers

The guides and CONTRIBUTING use these placeholders for values the reader supplies. A command that
introduces a new uppercase value adds its bullet here in the same edit:

- `OID` is the current `git rev-parse HEAD`.
- `PEER` is a peer that the [release declaration](../../.ethos/release.toml) lists: its `id` for
  `ethos publish --peer` and its `git_remote` for `git ls-remote`, the same name for each peer
  here.
- `CHANGE_ID` is the OpenSpec Change's id; `LANE` is the Work Lane's name; `BRANCH` is the
  branch whose run or pipeline is read.
- `ACCEPTED` and `RELEASE` are `accepted_branch` and `release_branch` in the
  [verification parameters](../../.config/ci/verification.toml).
- `OWNER/REPO` is the GitHub repository that `gh repo view --json nameWithOwner` names;
  `GITLAB_REPOSITORY_URL` is the full GitLab repository URL with its scheme and API port.
- `RELEASE_NOTES_FILE` is a temporary file holding one peer's release notes.
- `TREE_URL` is the Forge's tree URL of the tagged Skill directory, for example
  `https://github.com/OWNER/REPO/tree/vX.Y.Z/.agents/skills/data-department-work`.
- `WORKTREE` is the root of the Work Lane's checkout; `PATHS` are the files a command names;
  `ARTIFACT` is the OpenSpec artifact whose instructions `openspec instructions` prints.
- `PATH` is a receipt file in the retire command and the corrections file in the repair command;
  `DIGEST` is the receipt's `sha256` field including the `sha256:` prefix, and `RUN_ID` the GitHub
  run id.
- `MAIN` is the checkout of the accepted branch, and `ACCEPTED_HEAD` is that branch's current
  head `git rev-parse ACCEPTED`.
- `API_PATH` is the API path of the item a delete command removes, for example
  `repos/OWNER/REPO/releases/assets/ASSET_ID`.
