## 1. Front matter

Evidence files named below are under `build/evidence/complete-the-document-form/`.

- [x] 1.1 Remove `canonical_for` from the thirteen pages with the native paradigm repair. Done when
      each page's diff only replaces its `relations` block with `relations: {}`. Met 2026-12-23: the
      preview planned 13 edits and the apply reported `pass repaired` (`repair-preview.json`,
      `repair-apply.json`); the diff is 13 insertions and 26 deletions.
- [x] 1.2 Write DR-0006's `updated_by` as a block list. Done when it names DR-0008 and DR-0010 as
      before and nothing else in the record changes.
      Met 2026-12-23: the record's diff is the list alone.

## 2. Records

- [x] 2.1 Return DR-0002, DR-0003 and the DR-0004 of 2026-07-12, the last as DR-0011, by D1 to D3.
      Done when each body differs from its `restored_from` source only by what D1 lists.
      Met 2026-12-23: compared line by line with each source, without the banner, the three
      bodies differ only in those points (`records-against-source.txt`).
- [x] 2.2 Declare `supersedes: DR-0011` in DR-0004, and name in DR-0010 the commit at which its line
      numbers for DR-0004 hold. Done when nothing else in either record changes. Met 2026-12-23:
      each diff is that one line, and the lines hold the markers at `938985fa`.
- [x] 2.3 Bring the index up to date. Done when each number from 1 to 11 has a row whose link
      resolves, with the status and date of the record's front matter.
      Met 2026-12-23: 11 rows and 11 files agree on link, status and date
      (`records-against-source.txt`).
- [x] 2.4 Read the paradigm and the docs registry back. Done when the paradigm reports no gap of any
      kind and the `docs-registry`, `markdown-links`, `markdown-lint` and `prose` gates pass.
      Met 2026-12-23 on `6913e4cb`: `required_gaps` and `reported_gaps` are empty
      (`lane-status-after.json`), and all nine gates pass (`readiness.json`).

## 3. Rule and record

- [x] 3.1 Extend Check in `CONTRIBUTING.md` by D5. Done when the text on moving the locked ETHOS
      release asks for each reported gap to be repaired, or its repair to be given an owner and a
      time.
      Met 2026-12-23: the list asks for both.
- [x] 3.2 Record the change under `Unreleased` in `CHANGELOG.md`. Done when the entry names the
      three records, the renumbering, the thirteen pages and the new rule, and the lane format check
      passes.
      Met 2026-12-23: the entries name all four, and the lane format check passes
      (`format-check.json`).

## 4. Verify

- [x] 4.1 Review the whole Change independently, read-only. Done when each finding is recorded in
      the evidence and answered in the files or in `design.md`. Met 2026-12-23: a fresh reviewer
      reported 2 must-fix, 7 should-fix and 4 nits (`review-2.md`); each is answered there.
- [x] 4.2 Run `mise run check` under one host ticket. Done when it passes on the commit it names.
      Met 2026-12-23: ticket `01798022006569673000-91183-fc079a19e0435b33.json` ran it on `360ed9ac`
      with exit 0 (`check-ticket.out`, `check-ticket.log`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
publication to each Forge and the Lane's retirement. The next Change re-anchors the rebuild record
`remove-generated-line-from-history` on the new `dev` head.
