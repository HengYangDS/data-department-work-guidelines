---
subject: data-department-work-guidelines:publish-a-release
role: how-to
state: canonical
relations: {}
---

# Publish a release

Read these steps afresh for each release, taking versions and identities from the current checkout.
They publish a new edition; the one recreation of earlier tags follows
[DR-0006](../decisions/dr-0006-decided-history-rewrite.md), as
[DR-0008](../decisions/dr-0008-release-before-the-rewrite.md) and
[DR-0010](../decisions/dr-0010-amend-the-rewrite-exception.md) update it and
[DR-0012](../decisions/dr-0012-remove-agent-co-author-lines.md) and
[DR-0013](../decisions/dr-0013-recreate-forge-projects.md) add to DR-0010, and the requirement
[Published history changes only by the recorded decision](../../openspec/specs/publication/spec.md).
An edition released before that recreation needs no commit map, and the first edition released after
it waits until the accepted branch tracks the map.

1. **Prepare.** Under the Change, judge the public rule, route, and contributor-command diff under
   [SemVer](../../openspec/specs/publication/spec.md),
   set [`VERSION`](../../VERSION), and keep the notes under `Unreleased`.
2. **Prove.** Prove and accept the source as in
   [Prove and land](../../CONTRIBUTING.md#prove-and-land).
3. **Cut and tag.** Move `Unreleased` into a section with the actual date and commit; one untagged
   dated heading is allowed only while that exact source is committed and proved before tagging.
   Prove again, preview the publication of the accepted and release branches to the selected peer
   with
   `ethos publish --peer PEER --ref refs/heads/ACCEPTED --ref refs/heads/RELEASE --probe-remote --expect-head OID --json`,
   and run the `next` command it returns. Once both branches on that peer are at this commit, each
   branch's own run at this commit has ended, and
   `ethos publish --observe-hosted --expect-head OID --json` reports that peer's state as `passed`,
   release that commit under a signed annotated `vX.Y.Z` tag with
   `ethos land --release --expect-head OID --release-head OID --json`, both heads `OID` since the
   release branch is now at this commit, and run the `next` command it returns; the command takes
   no tag, since the name derives from the committed [`VERSION`](../../VERSION). The installed
   Git-common hooks refuse a release tag that `git tag` makes. Run `git tag -v vX.Y.Z`, and publish
   the tag the same way with `--ref refs/tags/vX.Y.Z`. A later peer qualifies the same
   commit before it receives that same tag.
4. **Release.** Write the peer's notes to a temporary `RELEASE_NOTES_FILE`: a `History:` line that
   links that Forge's comparison of the previous tag with `vX.Y.Z` and, on GitLab, GitHub's as well,
   then the version's Changelog section without its heading, each relative link made absolute on
   that Forge at the tag. Re-read the peer's tag and its commit, and create the Release on that
   peer's Forge only, with
   `gh release create vX.Y.Z --verify-tag --title vX.Y.Z --notes-file RELEASE_NOTES_FILE --repo OWNER/REPO`
   or
   `glab release create vX.Y.Z --no-update --name vX.Y.Z --notes-file RELEASE_NOTES_FILE --repo GITLAB_REPOSITORY_URL`;
   a later peer's notes carry the same section. Attach no download or bundle; downloads withdrawn
   from earlier editions stay withdrawn.
5. **Verify.** Once the peer's tag exists, run
   `ethos prove --host --execute --gate external-links --expect-head OID --json` in the final
   checkout and keep its full report. The shipped policy counts a `503` as temporary; any other
   broken link fails that peer's release, except on the unselected peer's URL, whose failures stay
   pending in the Change. Observe the peer's refs, Release, and source jobs at the tag, then retire
   only the landed Work Lane and temporary refs through ETHOS, and read `git ls-remote --heads PEER`
   and `git ls-remote --tags PEER` once it is done: the peer then shows only the accepted and
   release branches and the edition's tags.

`OID` and `PEER` are as [Check](../../CONTRIBUTING.md#check) defines them; `ACCEPTED` and `RELEASE`
are `accepted_branch` and `release_branch` in the
[verification parameters](../../.config/ci/verification.toml). `OWNER/REPO` is the GitHub repository
that `gh repo view --json nameWithOwner` names. For GitLab, set `GITLAB_HOST` to the configured API
host and port, not the SSH port; check that `glab auth status` shows the API scheme and port and
that `glab repo view GITLAB_REPOSITORY_URL --output json` names this project's path and ID.
`GITLAB_REPOSITORY_URL` is the full repository URL with its scheme and API port. For unattended
calls, set `GH_PROMPT_DISABLED=1` or `GLAB_NO_PROMPT=1`, close stdin, set a deadline, and stop on
an authentication failure.
