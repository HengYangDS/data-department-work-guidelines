# Contributing

This guide is the one entry for maintainers who change, check, or publish this repository. Reading
or applying the guidelines needs no installation. Maintaining them needs Mise, Git with an SSH
signing key, installed ETHOS, and the OpenSpec CLI, as [Set up](#set-up) describes, and a release
also needs `gh` or `glab`. The guide holds the procedures and links the one owner of every other
kind of statement:

| Statement                                             | Owner                                                                                                                                      |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| A work duty of members and Agents                     | Its topic section, reached from the [task map](docs/README.md)                                                                             |
| A promise to readers, citing projects, or maintainers | Its requirement under [`openspec/specs/`](openspec/specs)                                                                                  |
| A change's intent, design, and progress               | Its OpenSpec Change, written under the rules of [`openspec/config.yaml`](openspec/config.yaml)                                             |
| A value, such as a version, tool, peer, or gate       | Its declaration in `.config/`, `.ethos/`, `system/`, or [`VERSION`](VERSION)                                                               |
| Admission, proof, acceptance, and publication         | Installed ETHOS, whose contracts `ethos status --json` lists                                                                               |
| The reason for a lasting choice                       | Its [decision record](docs/decisions/README.md)                                                                                            |
| The evidence that a claim of a result needs           | The charter's [do not claim false completion](docs/charter.md#four-non-negotiable-boundaries); no check, host, or Forge stands for another |

## Set up

Install Mise through your machine's existing installation owner, at or above the `min_version` of
the [project configuration](.config/mise/config.toml), and keep its global configuration unchanged.
If Mise does not trust this reviewed checkout yet, run `mise trust .config/mise/config.toml`. From
the root, `mise run bootstrap` installs the locked ETHOS release and
`mise exec --locked -- ethos status --json` reports it; run this guide's commands the same way or
with Mise activated. Install the OpenSpec CLI through the same owner as Mise for the `openspec`
commands of [make a change](#make-a-change): installed ETHOS validates and archives Changes with
the OpenSpec it bundles, which it does not put on your path. Leave `MISE_CONFIG_FILE` and
`MISE_OVERRIDE_CONFIG_FILENAMES` unset: they make Mise treat the global `github.credential_command`
as project-local and reject it. Configure your clone's author, committer, public SSH signing-key
path, and protected external trust anchor with your own identity, and keep host paths and
credentials out of source. ETHOS finds each peer's web repository in your clone's Git
configuration, never in a tracked file: in `remote.<name>.forgeRepository` when it is set, as an
SSH remote needs, else in the URL of an `http` or `https` remote without credentials. Check each
commit's trusted signature and attribution before acceptance.

## Make a change

1. Run `ethos status --json` in the intended worktree and follow it to an owned Work Lane.
2. Before writing any tracked file, the Change's own included, obtain passing
   `ethos lane prewrite PATHS --editor-root WORKTREE --require-editor-root --json` admission; paths
   outside the Change also take `--change CHANGE_ID`. The installed Git-common hooks enforce commit
   and push admission.
3. Create the Change with `openspec new change CHANGE_ID`, write each artifact from
   `openspec instructions ARTIFACT --change CHANGE_ID`, and keep progress only in its `tasks.md`.
4. Edit. A `docs/` page copies a current page's YAML front matter and leaves one blank line before
   its H1 title. Write new text in English with the department's terms; keep quoted originals,
   historical text, and literals, and keep generated output out of Git. Wrap the repository's own
   text within the width `.editorconfig` declares; a line whose only long part is one literal,
   such as a URL, a literal command or a value, keeps its width, and so does a table row. The
   `ethos publish` command under [Publish a release](#publish-a-release) is such a line: it runs
   past the width, and splitting it would break a command a reader copies. Cite a file no longer
   in the tree by its full commit and exact path, and check its bytes there. Read the changed
   page as rendered at the desktop reading width, in its reading order, and its meaning against
   [communication](docs/communicate.md) and the topic that owns it. When the
   [charter](docs/charter.md) or a topic of its own or a higher layer holds a rule, a topic states
   it only by linking to it and states only what differs; its route may link to any page. When a
   rule is moved, rewritten in place, or restated where that is allowed, as when a spec delta
   restates a requirement it modifies, or in the Changelog, the new text starts from the source
   sentence and keeps each of that sentence's actors, conditions, responsibilities, and limits, as
   [communication](docs/communicate.md#write-for-fidelity-clarity-and-elegance) asks; it changes
   only what its new place requires or what its Change's proposal names. Review a change to a
   check's input with its consumers and current findings, and check each command the change adds or
   alters against its installed `--help`. After editing the [Skill](.agents/skills/README.md)'s
   `SKILL.md`, run `mise run check`, copy the `digest` that the `skills` gate reports into
   `package.toml`, and run it again.
5. Record the change under `Unreleased` in the Changelog, with no link to a Forge: every peer
   receives the same file. Update every statement the change makes untrue, an earlier `Unreleased`
   entry included. [Check](#check) the edit, then commit with a scoped
   [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) subject, such as
   `docs(guidance): clarify data-use boundaries`. A commit message states only what its diff and
   the sources it cites show.

## Check

| To                                                     | Run                                                                     |
| ------------------------------------------------------ | ----------------------------------------------------------------------- |
| Check formatting, generated CI, and every planned gate | `mise run check`                                                        |
| Preview formatting                                     | `ethos lane format --json`                                              |
| Apply formatting after admission                       | `mise run fix --expect-head OID`                                        |
| Run one gate, such as `openspec` or `prose`            | `ethos prove --host --execute --gate GATE --json`                       |
| Run one gate on the commit, refusing later edits       | `ethos prove --host --execute --gate GATE --expect-head OID --json`     |
| Run the full host graph on the committed source        | `ethos prove --host --execute --full --json`                            |
| See what the changed source or a Change still needs    | `ethos plan --changed --json` or `ethos plan --change CHANGE_ID --json` |
| Check the Changelog and repository structure           | `ethos status --json`                                                   |

`OID` is the current `git rev-parse HEAD`, and `GATE` a gate ID as `mise run check` reports it;
`ACCEPTED` and `RELEASE` are `accepted_branch` and `release_branch` in the
[verification parameters](.config/ci/verification.toml). `PEER` is a peer that the
[release declaration](.ethos/release.toml) lists: its `id` for `ethos publish --peer` and its
`git_remote` for `git ls-remote`, the same name for each peer here.
Follow each result's verdict and next action. `check` takes no paths: its gates read the working
files, non-ignored new files included, and write nothing; `fix` takes literal paths to limit it.
The [gate registry](system/gates.toml) puts installed ETHOS's `skills` check in both proof sets and
`external-links` outside them, and the `prose` gate adds the repository's
[spelling increment](.config/checks/vale/vale.ini). When a Change moves the locked ETHOS release,
run the `external-links` gate once on its lane head. The supply approvals of Mise stay with its own
owner. An authorized risk decision on a supplied artifact must identify the exact artifact and
finding, allowed use and distribution, and expiry or withdrawal condition, with complete reports;
keep it with the producing Change and evidence. An approval for one artifact cannot cover another.

## Prove and land

Prove the exact commit with
`ethos prove --execute --full --change CHANGE_ID --expect-head OID --json` and follow its candidate
and accepted-root results. Then land it with `ethos land` and publish it with
`ethos publish --peer PEER`, one Forge at a time; each previews, and the `next` command it returns
applies. GitHub's accepted branch requires the workflow's own check on the exact commit, and a
commit the branch has not carried has no such check: publishing it there is refused with `GH006:
Protected branch update failed … Required status check "verify (macos-latest)" is expected`, and
the run that push would have started never begins. Publish the same head to the proposal ref first,
`ethos publish --peer github --ref refs/heads/proposal/LANE --probe-remote --expect-head OID
--json`, read that run of the head until it ends, and then publish the accepted ref; both
pushes are `ethos publish`'s, and a manual one answers no refusal.

GitHub's accepted branch requires trusted signatures as well, so a push carrying a commit the
Forge cannot verify is refused with the same `GH006` status and a different cause, which its
`verification.reason` names: `no_user` says the commit's author email matches no account there,
and an empty address matches none. The proposal-ref route does not clear that cause — a run tests
a commit and cannot give it an identity — and no run of any ref repairs a commit. Correct the
commit's identity first: `ethos lane repair-signature --corrections` rewrites the identities a
corrections file names. The trust requirement itself sits under
[CI and runners](#ci-and-runners).

The check's name is
the workflow's own, so read it from `.github/workflows/ci.yml` when the job or its matrix
changes. Before calling a Forge
delivered, observe its ref at the head and follow that ref's own run at the head until it ends.
`gh run list --branch BRANCH --commit OID` or
`glab ci list --ref BRANCH --sha OID` finds it, with the branch's short name and the full commit
OID; an abbreviated OID finds nothing, and a run not listed yet is looked for again. Then read the
runs of the head with `ethos publish --observe-hosted --expect-head OID --json` from a checkout at
that commit; that Forge's own state must be `passed`, and if it reads `running`, read it again once
the run it reports as running ends. The observation reads every CI peer by commit, not by ref, so an
earlier ref's run of the same head, such as the proposal branch's, can make that Forge read `passed`
before the published ref's run is listed. A peer not yet published shows `no_run`, and one that
could not be read, such as when its Forge gave no usable answer, shows `unknown`. Once the accepted
ref is delivered, retire the proposal ref the same head was published to: `ethos publish --retire
--ref refs/heads/proposal/LANE --probe-remote --expect-head OID --json` derives the request from the
live peers and writes a receipt that names each peer's expected value; read those values, then apply
it with `ethos publish --retire --receipt PATH --receipt-sha256 sha256:DIGEST --apply --authorize
--json` and read `git ls-remote --heads PEER` back. ETHOS retires a proposal ref only while the
accepted branch contains its content, and a peer that never had the ref shows an absent-to-absent
entry rather than a failure. Never push around
a refusal. A GitHub run cancelled because no hosted runner took it tested nothing, though the
observation reports it as `failed`: rerun it once with `gh run rerun RUN_ID`. Archive the Change
with `ethos lane archive-change --change CHANGE_ID --expect-head OID --json`, applied as its result
says, once every obligation it declares has evidence: a source-only Change may archive before it
lands, and one that still owes delivery, such as to a Forge that is down, stays active until it has
it. The [task rules](openspec/config.yaml) say how a task leaves, and
[DR-0005](docs/decisions/dr-0005-change-closure-scope.md) why. The archive is a new commit: check
its signature, prove it, and land it the same way. Installed ETHOS sets the refs that each peer of
the [release declaration](.ethos/release.toml) receives, and the
[history requirement](openspec/specs/publication/spec.md) how their history is kept.

## Publish a release

Read these steps afresh for each release, taking versions and identities from the current checkout.
They publish a new edition; the one recreation of earlier tags follows
[DR-0006](docs/decisions/dr-0006-decided-history-rewrite.md), as
[DR-0008](docs/decisions/dr-0008-release-before-the-rewrite.md) updates it, and DR-0006's
requirement
[Published history changes only by the recorded decision](openspec/specs/publication/spec.md). An
edition released before that recreation needs no commit map, and the first edition released after
it waits until the accepted branch tracks the map.

1. **Prepare.** Under the Change, judge the public rule, route, and contributor-command diff under
   [SemVer](openspec/specs/publication/spec.md),
   set [`VERSION`](VERSION), and keep the notes under `Unreleased`.
2. **Prove.** Prove and accept the source as in [Prove and land](#prove-and-land).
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
   no tag, since the name derives from the committed [`VERSION`](VERSION). The installed Git-common
   hooks refuse a release tag that `git tag` makes. Run `git tag -v vX.Y.Z`, and publish the tag
   the same way with `--ref refs/tags/vX.Y.Z`. A later peer qualifies the same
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

`OWNER/REPO` is the GitHub repository that `gh repo view --json nameWithOwner` names. For GitLab,
set `GITLAB_HOST` to the configured API host and port, not the SSH port; check that
`glab auth status` shows the API scheme and port and that
`glab repo view GITLAB_REPOSITORY_URL --output json` names this project's path and ID.
`GITLAB_REPOSITORY_URL` is the full repository URL with its scheme and API port. For unattended
calls, set `GH_PROMPT_DISABLED=1` or `GLAB_NO_PROMPT=1`, close stdin, set a deadline, and stop on
an authentication failure.

## Retire superseded downloads

When a release qualifies on a Forge and supersedes its predecessor, retire the packages that no
retained source or current CI consumes, keeping the preceding version for a rollback of current CI.
First inventory the Forge's exact package, asset, and CI record IDs, versions, digests, release
links, active jobs, and open proposal refs with their consumers, and keep anything current, needed
for a rollback, owned by another lane, or of unknown owner. Freeze the deletion set as exact
identifiers, taking CI records only by commits that are proper ancestors of the release commit,
never by age. Re-read each item just before changing it, stop if its identity or consumer changed,
and remove only those identifiers through the API with closed input, no prompts, and a deadline,
never a signed tag or asset bytes; a withdrawn download loses its link and gains a dated withdrawal
notice that keeps the original notes, and the next edition's Changelog records the withdrawal. Then
re-read the inventory and retained digests, confirm the retired resources are gone, keep the
evidence with the Change, and report reclaimed storage only once the provider shows it.

## CI and runners

Installed ETHOS generates both Forges' CI files from the
[verification parameters](.config/ci/verification.toml), and `mise run check` refuses drift.
[Review and protected CI are isolated](openspec/specs/verification/spec.md) says what review and
protected jobs must not share; the [runner declarations](.config/ci/runners.toml) list each Forge's
command prerequisites. On GitLab, Runners take tagged jobs only, review Runners at access level
`not_protected` and protected Runners at `ref_protected`. To admit a runner, run a job of the
generated pipeline on it, read the architecture its job log reports, check its identity, resources,
isolation, and any throughput it claims, and observe its registration, polling, and clone paths
separately; an unencrypted path needs an authorized risk decision bounded to an isolated network.
For a protected Runner, also check that it refuses a job from an unprotected proposal ref and runs
one from a protected ref once its project binding and account isolation are verified. On each Forge,
the accepted and release branches require the source checks and trusted signatures, they and the
release tags refuse force pushes and deletions, and the history rules admit the signed commit graph
with its merges.
