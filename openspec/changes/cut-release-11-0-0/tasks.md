Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of one host ticket, and the ticket's START and DONE lines go to
`build/evidence/cut-release-11-0-0/host-ticket-lines.md`.

## 1. Prepare

- [x] 1.1 Determine the increment from the public surface and record its basis. Done when
      `proposal.md` and `design.md` name the major increment, the requirement it rests on, and the
      Changelog entries that support it. Evidence: the `Removed` section of the Changelog, the 45
      archived Changes since v10.3.0, and the scenario "A section moves" under "Versions follow the
      compatibility of the public surface".
- [x] 1.2 Set `VERSION` to 11.0.0. Done when `cat VERSION` reads `11.0.0`. Evidence: commit
      `95380d9b`.

## 2. Verify and land

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes, with all
      nine gates passing on the commit it names.
- [ ] 2.2 Run the full proof of this Change on the lane head. Done when
      `ethos prove --full --execute --change cut-release-11-0-0` reports `proven` and its
      Attestation names this Change's commit.
- [ ] 2.3 Land the proven Change on `dev` and publish it to both peers. Done when each peer's
      accepted ref holds the landed commit and that ref's own run at it has ended.

## 3. Publish

- [ ] 3.1 Cut the edition after DR-0006's rewrite has landed and been published. Done when
      `Unreleased` has moved under its dated heading, the source is proved again, and the
      publication preview has returned its next command.
- [ ] 3.2 Sign and publish the tag, create the Release on the selected peer, run the link gate, and
      archive this Change, as steps 3 to 5 of publishing a release say. Done when the hosted
      observation reports the peer's state as `passed`, the Release names the signed tag, and
      `ethos lane archive-change` has archived this Change.
