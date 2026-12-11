Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of one host ticket. That ticket's START and DONE lines are recorded in
`build/evidence/cut-release-11-0-0/host-ticket-lines.md`, which records the ticket, not the task.

## 1. Prepare

- [x] 1.1 Determine the increment from the public surface and record its basis. Done when
      `proposal.md` names the Changelog entries and both it and `design.md` name the major
      increment and the requirement it rests on. Evidence: the requirement "Versions follow the
      compatibility of the public surface", which says incompatible changes SHALL increment major;
      entries 1, 2, 4 and 5 of the Changelog's `Removed` section; and
      `git log --diff-filter=A --name-only v10.3.0..dev -- openspec/changes/archive` yielding 47
      directories, 45 of which remain.
- [x] 1.2 Set `VERSION` to 11.0.0. Done when `cat VERSION` reads `11.0.0`. Evidence: commit
      `95380d9b`.

## 2. Verify and land

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes, with all
      nine gates passing on the commit it names. Evidence: the check at `e97884f3` passed, nine
      gates passing and none failing, released 23:08:15 CST on 2026-12-10 (ticket 1 in
      `build/evidence/cut-release-11-0-0/host-ticket-lines.md`).
- [x] 2.2 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change cut-release-11-0-0` reports `proven` and its
      Attestation names the lane head given to `--expect-head`. Evidence: the proof at `12bc2d6b`
      reported `pass proven` and issued Attestation `2d698c13…` at 16:22:59Z on 2026-12-10; the
      same Change had been proven at `e97884f3` and `158828d7` before it.
- [x] 2.3 Publish this head to a proposal ref and read that ref's run at it until it ends, as
      [Prove and land](../../../../CONTRIBUTING.md#prove-and-land) says. Done when the proposal ref
      holds the head on the peer and its run has ended. Evidence: GitHub run 48593859365 for
      `proposal/20261210-release-11-0-0` concluded `success` at 02:29:07 CST on 2026-12-11.
- [x] 2.4 Land the proven Change on `dev`, publish the accepted and release branches to both
      peers, and read each peer's own runs. Done when each peer's accepted ref holds the head and
      `ethos publish --observe-hosted --expect-head OID --json` reports that peer as `passed`.
      Evidence: GitLab pipelines 22979 and 22980 succeeded; GitHub runs 48617597857 (`dev`) and
      48617624201 (`main`) concluded `success`; the observation at 02:45:19 CST on 2026-12-11
      reported both peers `passed` with no observation gaps.
- [x] 2.5 Retire the proposal ref. Done when each peer's heads, read back, hold no
      `refs/heads/proposal/20261210-release-11-0-0`. Evidence: the retirement applied at 02:34:53
      CST on 2026-12-11, and `git ls-remote` against both peers at 02:46:29 CST listed `dev` and
      `main` only.

## 3. Publish

- [x] 3.1 Cut the edition. Done when `Unreleased` has moved under its dated heading, the source is
      proved again, and the publication preview has returned its next command. Evidence: commit
      `0ca79943` moved `Unreleased` under `## [11.0.0] - 2026-12-11`; its check passed nine gates
      (ticket 6, released 18:37:27 CST) and its full proof reported `pass proven` with Attestation
      `2f1e1910…` at 10:51:33Z on 2026-12-11 (ticket 7); the previews of `dev` and `main` returned
      their next command for GitHub at 19:06 and GitLab at 19:07 CST.
- [x] 3.2 Sign the tag and publish it to each peer. Done when `git tag -v v11.0.0` passes and each
      peer holds `refs/tags/v11.0.0` at that commit. Evidence: `ethos land --release` applied
      `released` at 19:16 CST, tag object `6da42465…` on `0ca79943`, after a plain `git tag -s` was
      refused by ETHOS's hook (`release_ref_move_not_admitted`) with nothing written;
      `git tag -v v11.0.0` reads a good signature (ED25519 `SHA256:ZfSrDswW…`); `git ls-remote`
      reads the tag at `6da42465…`, peeled to `0ca79943…`, on GitHub (19:21) and GitLab (20:35);
      the tag runs, GitHub 48772220033 and GitLab pipeline 23200, concluded `success`.
- [x] 3.3 Create the Release on each peer from that edition's Changelog section. Done when each
      peer's Release names the signed tag. Evidence: GitHub's Release was created at 11:21:42Z and
      GitLab's at 12:35:54Z on 2026-12-11, each named `v11.0.0` on the tag `v11.0.0`, with the
      edition's Changelog section as notes, links made absolute on that Forge at the tag; both
      read back byte-equal to their notes files, with no attached download.
- [x] 3.4 Run the link gate on each peer and archive this Change. Done when
      `ethos prove --host --execute --gate external-links` passes on each peer,
      `ethos publish --observe-hosted --expect-head OID --json` reports each peer as `passed`, and
      `ethos lane archive-change --change cut-release-11-0-0 --expect-head OID --json` has
      archived this Change. Evidence: the link gate passed at `0ca79943` at 20:36 CST (29
      files, 10 links checked, none broken); `--observe-hosted` at 20:38 CST reported both peers
      `passed`, the tag runs included, with no gaps; the archive is the commit after this one.
