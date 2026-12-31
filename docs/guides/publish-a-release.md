---
subject: data-department-work-guidelines:publish-a-release
role: how-to
state: canonical
relations: {}
---

# Publish a release

A maintainer runs these steps when the accepted source is proved and ready to become an edition,
reading them afresh for each release and taking versions and identities from the current
checkout. Cut an edition when the department head asks for one, or when a project citing the
guides needs a change that only a signed release tag can carry; Changes land on `dev` between
editions. They end when each Forge shows the edition's tag, Release and jobs and the landed Work
Lane and temporary refs are retired. They publish a new edition; the one recreation of earlier tags follows
[DR-0006](../decisions/dr-0006-decided-history-rewrite.md) and the decision records its
`updated_by` chain reaches, and the requirement
[Published history changes only by a recorded exception](../../openspec/specs/publication/spec.md).
An edition released before that recreation needs no commit map, and the first edition released after
it waits until the accepted branch tracks the map.

1. **Prepare.** Under the Change, judge the public rule, route, and contributor-command diff under
   [SemVer](../../openspec/specs/publication/spec.md),
   set [`VERSION`](../../VERSION), and keep the notes under `Unreleased`.
2. **Prove.** Prove and accept the source as in
   [land and publish](land-and-publish.md).
3. **Cut and tag.** Move `Unreleased` into a section with the actual date and commit; one untagged
   dated heading is allowed only while that exact source is committed and proved before tagging.
   Prove again, preview the publication of the accepted and release branches to the selected peer
   with
   `ethos publish --peer PEER --ref refs/heads/ACCEPTED --ref refs/heads/RELEASE --probe-remote --expect-head OID --json`,
   and run the `next` command it returns. GitHub's protected branches accept a push only once
   the required check has passed on that commit, so a commit with no successful run there is
   refused with `GH006`: publish a proposal ref for that head first, wait for its run to pass,
   then publish the accepted and release branches. Once both branches on that peer are at this
   commit and the observation of
   [land and publish](land-and-publish.md#observe-each-forges-run) reports that peer's state as
   `passed` at this commit, release that commit under a signed annotated
   `vX.Y.Z` tag with
   `ethos land --release --expect-head OID --release-head OID --json`, both heads `OID` since the
   release branch is now at this commit, and run the `next` command it returns; the command takes
   no tag, since the name derives from the committed [`VERSION`](../../VERSION). The installed
   Git-common hooks refuse a release tag that `git tag` makes. Run `git tag -v vX.Y.Z`, and publish
   the tag the same way with `--ref refs/tags/vX.Y.Z`. A published tag is never moved or deleted;
   a later correction is a new edition. A later peer qualifies the same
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
   checkout and keep its full report. Then make the edition reach its consumers: ask each project
   in the [release consumers](../reference/consumers.md) whose pin moves to take the new tag and
   read its file back, and move the installed Skill to the tag with
   `skills-manager-cli skills set-source --git-url TREE_URL hengyangds--data-department-work`
   (`--force` only with the owner's confirmation); read the library entry back. The shipped policy counts a `503` as temporary; any other
   broken link fails that peer's release, except on the unselected peer's URL, whose failures stay
   pending in the Change. Observe the peer's refs, Release, and source jobs at the tag, with
   `gh release view vX.Y.Z --repo OWNER/REPO --json tagName,assets,url` or
   `glab release view vX.Y.Z --repo GITLAB_REPOSITORY_URL`. Then retire only the landed Work Lane
   and temporary refs through ETHOS: preview
   `ethos lane retire landed --branch LANE --expect-head OID --json` and the apply command it
   returns, and retire the proposal ref as
   [land and publish](land-and-publish.md#retire-the-proposal-ref) describes. Read
   `git ls-remote --heads PEER` and `git ls-remote --tags PEER`
   once it is done: the peer then shows only the accepted and release branches and the edition's
   tags.

The placeholders are as the [guides index](README.md#identifiers) defines them. For GitLab,
set `GITLAB_HOST` to the configured API host and port, not the SSH port; check that `glab auth
status` shows the API scheme and port and that `glab repo view GITLAB_REPOSITORY_URL --output json`
names this project's path and ID. For unattended calls, set `GH_PROMPT_DISABLED=1` or
`GLAB_NO_PROMPT=1`, close stdin, set a deadline, and stop on an authentication failure.
