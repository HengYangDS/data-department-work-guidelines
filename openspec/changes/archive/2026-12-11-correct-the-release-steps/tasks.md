Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of its own host ticket. Their START and DONE lines are recorded in the main
checkout's `build/evidence/correct-the-release-steps/host-ticket-lines.md`, which records the
tickets, not the tasks.

## 1. Correct the steps

- [x] 1.1 Rewrite step 3 to release the cut commit with `ethos land --release`. Done when the step
      names `ethos land --release --expect-head OID --release-head OID --tag vX.Y.Z --json` and its
      `next` command, says that a release tag `git tag` makes is refused, keeps `git tag -v` and the
      tag's publication, and each flag reads in installed `ethos land --help`.
      Met 2026-12-11 22:18: the four flags read in `ethos land --help` of 0.2.0-beta.14; `prose`,
      `markdown-lint` and `markdown-links` passing on the working files.
- [x] 1.2 Rewrite step 4's notes and title. Done when the step states the `History:` line with
      GitLab's link to GitHub's comparison, the section without its heading and links absolute on
      that Forge at the tag, both commands carry the `vX.Y.Z` title, and `--title` and `--name` read
      in the installed `--help` of `gh` and `glab`.
      Met 2026-12-11 22:18: `--title` in `gh` 2.107.0 and `--name` in `glab` 1.138.0 read in their
      `--help`.
- [x] 1.3 Record the change under `Unreleased`. Done when the Changelog holds one entry for both
      steps and `ethos lane format --check --json` passes.
      Met 2026-12-11 22:18: one `Fixed` entry under `Unreleased`; `lane format --check` passing.
- [x] 1.4 Define the placeholders steps 3 and 4 use that the page left undefined. Done when the
      paragraph under the Check table defines `PEER` as read in `.ethos/release.toml`, and the
      paragraph after the release steps defines `OWNER/REPO` by the name
      `gh repo view --json nameWithOwner` reads.
      Met 2026-12-11 22:26: `.ethos/release.toml` lists the peers `gitlab` and `github`, each `id`
      equal to its `git_remote`; `gh repo view --json nameWithOwner` reads
      `HengYangDS/data-department-work-guidelines`.

## 2. Verify

- [x] 2.1 Have the change reviewed by a reader who has not seen it. Done when every finding is
      answered in the text or in this Change's design.
      Met 2026-12-11 22:26: round 1, on the uncommitted change, found eleven, answered in
      `755d71d3`; round 2 found ten fixed, one partly fixed and four new problems, all answered in
      the next commit (`review-1.md` and `review-2.md` in the evidence folder).
- [x] 2.2 Run the repository's check on the lane head. Done when `mise run check` passes and all
      nine gates pass on the commit it names. Met at `5a651697`: the ticket released at 22:29:11 CST
      on 2026-12-11, exit 0, `passing_count` 9, none failing (ticket 1 in
      `host-ticket-lines.md`).
- [x] 2.3 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change correct-the-release-steps --expect-head OID --json`
      reports `proven`. Met at `141db7cb`: `pass proven`, nine gates, Attestation `86f21b8c…`
      issued 14:32:18Z on 2026-12-11 (ticket 2).
