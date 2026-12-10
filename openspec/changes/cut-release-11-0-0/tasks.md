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

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes, with all
      nine gates passing on the commit it names.
- [ ] 2.2 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change cut-release-11-0-0` reports `proven` and its
      Attestation names the lane head given to `--expect-head`.
- [ ] 2.3 Publish this head to a proposal ref and read that ref's run at it until it ends, as
      [Prove and land](../../../CONTRIBUTING.md#prove-and-land) says. Done when the proposal ref
      holds the head on the peer and its run has ended.
- [ ] 2.4 Land the proven Change on `dev`, publish the accepted and release branches to both
      peers, and read each peer's own runs. Done when each peer's accepted ref holds the head and
      `ethos publish --observe-hosted --expect-head OID --json` reports that peer as `passed`.
- [ ] 2.5 Retire the proposal ref. Done when each peer's heads, read back, hold no
      `refs/heads/proposal/20261210-release-11-0-0`.

## 3. Publish

- [ ] 3.1 Cut the edition after DR-0006's rewrite has landed and been published. Done when
      `Unreleased` has moved under its dated heading, the source is proved again, and the
      publication preview has returned its next command.
- [ ] 3.2 Sign the tag and publish it to each peer. Done when `git tag -v v11.0.0` passes and each
      peer holds `refs/tags/v11.0.0` at that commit.
- [ ] 3.3 Create the Release on each peer from that edition's Changelog section. Done when each
      peer's Release names the signed tag.
- [ ] 3.4 Run the link gate on each peer and archive this Change. Done when
      `ethos prove --host --execute --gate external-links` passes on each peer,
      `ethos publish --observe-hosted --expect-head OID --json` reports each peer as `passed`, and
      `ethos lane archive-change --change cut-release-11-0-0 --expect-head OID --json` has
      archived this Change.
