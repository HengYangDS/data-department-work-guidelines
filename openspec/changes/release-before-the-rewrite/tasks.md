Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of one host ticket. That ticket's START and DONE lines are recorded in
`build/evidence/release-before-the-rewrite/host-ticket-lines.md`, which records the ticket, not the
task.

## 1. Record the decision

- [ ] 1.1 Add `docs/decisions/dr-0008-release-before-the-rewrite.md` in the record form: the five
      sections, front matter whose `relations` hold `current_owner` and `updates: DR-0006`. Done when
      the `docs-registry` gate passes and the record names the tag set and where the map is due.
- [ ] 1.2 Mark DR-0006 where this record adds to it: `updated_by: DR-0008` and "(Added to by
      DR-0008)" after the sentence that names the tags. Give DR-0008 its index row and mark
      DR-0006's. Done when the `docs-registry` gate passes and the index reads "Accepted, updated by
      DR-0008" for DR-0006.
- [ ] 1.3 State the ordering in the release steps' preamble: an edition released before the
      recreation waits for nothing, and the first edition released after it waits until the accepted
      branch tracks the map. Done when the `prose` and `markdown-lint` gates pass and no step below
      it changes.
- [ ] 1.4 Change `cut-release-11-0-0`'s proposal, design and task 3.1 so that the cut follows this
      Change's landing instead of the rewrite. Done when the `openspec` gate passes and that
      Change's design no longer says publication waits for DR-0006.
- [ ] 1.5 Correct the `Unreleased` Changelog entry for DR-0006 so it states the extended tag set,
      and add the entry for DR-0008. Done when `ethos lane format --check --json` passes.

## 2. Verify

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes and all
      nine gates pass on the commit it names. Met at `90c21c2c`: released 16:52:56 CST on
      2026-12-11, exit 0, `gate_count` 9, none failing (ticket 1 in
      `build/evidence/release-before-the-rewrite/host-ticket-lines.md`).
- [ ] 2.2 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change release-before-the-rewrite` reports `proven`.

## Workflow follow-up

- Land and publish this Change to both peers, then run `cut-release-11-0-0` from task 3.1.
