Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of one host ticket. That ticket's START and DONE lines are recorded in
`build/evidence/release-before-the-rewrite/host-ticket-lines.md`, which records the ticket, not the
task.

## 1. Record the decision

- [x] 1.1 Add `docs/decisions/dr-0008-release-before-the-rewrite.md` in the record form: the five
      sections, front matter whose `relations` hold `current_owner` and `updates: DR-0006`. Done when
      the `docs-registry` gate passes and the record names the tag set, the cost to the edition's
      citations and where the map is due.
      Met 2026-12-11 17:45, `docs-registry` passing on the working files after the independent review
      was answered.
- [x] 1.2 Mark DR-0006 where this record adds to it: `updated_by: DR-0008` and "(Added to by
      DR-0008.)" after the sentence that counts the tags. Give DR-0008 its index row and mark
      DR-0006's. Done when the `docs-registry` gate passes and the index reads "Accepted, updated by
      DR-0008" for DR-0006.
      Met 2026-12-11 17:45, `docs-registry` passing; the index row read back.
- [x] 1.3 State the order in the release steps' preamble: an edition released before the recreation
      needs no commit map, and the first edition released after it waits until the accepted branch
      tracks the map. Done when the `prose` and `markdown-lint` gates pass and no step below it
      changes.
      Met 2026-12-11 17:45, `prose` and `markdown-lint` passing; the diff touches only the preamble.
- [x] 1.4 Change `cut-release-11-0-0`'s proposal, design and task 3.1 so that the cut follows this
      Change's landing instead of the rewrite. Done when the `openspec` gate passes and no sentence
      in that Change says the rewrite precedes the cut or that publication waits for it.
      Met 2026-12-11 17:45, `openspec` passing; a search of that Change for "precedes", "waits" and
      "after DR-0006" finds no such sentence.
- [x] 1.5 Correct the `Unreleased` Changelog entry for DR-0006 so it no longer counts sixteen tags,
      and add the entry for DR-0008. Done when `ethos lane format --check --json` passes.
      Met 2026-12-11 17:45, `ethos lane format --check --json` passing.

## 2. Verify

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes and all
      nine gates pass on the commit it names. Met at `a3f33317`: the ticket released at 17:55:49 CST
      on 2026-12-11, exit 0, `gate_count` 9, none failing (ticket 3 in
      `build/evidence/release-before-the-rewrite/host-ticket-lines.md`).
- [x] 2.2 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change release-before-the-rewrite` reports `proven`. Met at
      `8d4330a0`: `pass proven`, nine gates, Attestation `eddd73fb…` issued 09:59:46Z on
      2026-12-11 (ticket 4).

## Workflow follow-up

- Land and publish this Change to both peers, tell the ETHOS product session that DR-0008 adds
  `v11.0.0` to the rewrite, then run `cut-release-11-0-0` from task 3.1.
