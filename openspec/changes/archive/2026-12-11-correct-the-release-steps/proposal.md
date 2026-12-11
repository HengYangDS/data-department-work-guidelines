## Why

Steps 3 and 4 of the [release steps](../../../../CONTRIBUTING.md#publish-a-release) did not produce
11.0.0 as written, on 2026-12-11 (`build/evidence/cut-release-11-0-0/delivery-0ca79943.md`; every
`build/evidence/` path here is in the main checkout and ignored by Git). Step 3 asks to "sign an
annotated `vX.Y.Z` tag"; a plain `git tag -s v11.0.0` was refused by the reference-transaction hook
that installed ETHOS 0.2.0-beta.14 arms (`release_ref_move_not_admitted`), and the command the
refusal named, `ethos land --release`, created the signed tag. Step 4's `gh release create` command
left the GitHub Release without a title until it was set by hand, and every Release since `v7.0.12`
on both Forges is titled with its tag. Step 4 also says to copy the Changelog section and that a
later peer gets the same notes, but every Release since `v7.0.12` opens with a `History:` line,
linking that Forge's comparison with the previous tag and, on GitLab, GitHub's as well, and carries
the section with its relative links made absolute on that Forge at the tag, as the Changelog's
relative links do not resolve in a Release. Those Releases were read from the 2026-12-01 baseline
`build/evidence/history-rewrite-baseline/github-releases.json` and `gitlab-releases.json`, and
`v10.2.0`, `v10.3.0` and `v11.0.0` again from each Forge on 2026-12-11
(`build/evidence/correct-the-release-steps/releases-read-20261211.json`). The department head chose
on 2026-12-11 to correct step 3 (`build/evidence/correct-the-release-steps/owner-approval.md`); step
4's two gaps are the same kind, a step whose literal instruction does not give the edition the steps
publish.

## What Changes

- Step 3 releases the cut commit with
  `ethos land --release --expect-head OID --release-head OID --tag vX.Y.Z --json` and runs the
  `next` command it returns, which signs the annotated tag; it says that a release tag `git tag`
  makes is refused. `git tag -v vX.Y.Z` and the tag's publication stay as they are.
- Step 4 states the notes each Forge's Release carries: the `History:` line, linking that Forge's
  comparison of the previous tag with `vX.Y.Z` and, on GitLab, GitHub's as well, then the version's
  Changelog section without its heading, its relative links made absolute on that Forge at the tag.
  It titles the Release `vX.Y.Z` through `gh release create --title` and
  `glab release create --name`, and defines the `OWNER/REPO` its GitHub command uses.
- The paragraph under the Check table defines `PEER`, which steps 3 and 5 use, from the release
  declaration.
- One `Unreleased` Changelog entry records both.

Out of scope: any other step, gate or check; a tool that writes the notes, which stays outside the
repository; ETHOS's own release commands; and the Releases already published, which keep their
titles and notes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for tag, signed, Release, notes, title, History, contributor
and command, and three requirements and one scenario govern the act; none is contradicted or
narrowed.

- "Versions follow the compatibility of the public surface" in `publication` counts contributor
  commands in the public surface. The steps named no command for signing the tag, and the one they
  implied is refused; naming the one that works and adding a title flag are compatible fixes. No
  documented contributor command is retired.
- "An edition is released on a Forge by that Forge's own evidence" in `publication` asks for a
  signed release tag and a Release on each Forge, not for a command. Its scenario "A second Forge
  receives an already published edition" publishes "unchanged notes"; read as the edition's
  section, they are unchanged on every Forge, and only the links differ, each resolving on the Forge
  that hosts the Release, with GitLab's `History:` line also linking GitHub's comparison, as on
  every Release since `v7.0.12`.
- "Published history changes only by the recorded decision" in `publication` keeps published signed
  tags and original release notes fixed; this Change moves no tag and edits no published Release.
- The scenario "A contributor needs one governance boundary" in `guidance-discovery` has
  Contributing lead to the procedure; it still does.

`.openspec.yaml` therefore sets `skip_specs: true`.

## Duties

No duty of members and Agents doing the department's work changes. Publishing an edition is a
maintainer act, and these are all the rules on it in the charter and the topics, found by searching
both for tag, release, edition, publish and publication:
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship), on what `VERSION` names
and on using the signed tag for exact released content; the
[fourth non-negotiable boundary](../../../../docs/charter.md#four-non-negotiable-boundaries), on
claimed completion; and, in [delivery](../../../../docs/deliver.md),
[naming the state](../../../../docs/deliver.md#name-the-state-not-the-effort), whose "Published"
state may not be inferred from verification, and
[evidence setting the limit of the claim](../../../../docs/deliver.md#evidence-sets-the-limit-of-the-claim),
whose rows say a merged change is not yet published and a published revision not yet in effect. The
other matches govern other acts, for example data production releases in
[data](../../../../docs/data.md), release readiness and the release of a blocked state in
[decisions](../../../../docs/decide.md), and, in [growth](../../../../docs/grow.md), a rule on delegations
that applies from the first period after the edition that publishes it. None changes; the tag stays
signed and each Forge's release still needs its own evidence.

## Impact

- In `CONTRIBUTING.md`, steps 3 and 4 of "Publish a release", the paragraph after them and the
  paragraph under the Check table change; nothing else does.
- The next edition takes at least a patch increment for the corrected contributor commands.
- `tasks.md` is the sole progress ledger.
