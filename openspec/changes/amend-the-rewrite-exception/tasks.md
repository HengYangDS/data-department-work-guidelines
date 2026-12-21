# Tasks

## 1. Records and requirement

- [x] 1.1 Add DR-0010 and mark DR-0006 and DR-0008 where it replaces or adds to them. Done when
      `docs/decisions/dr-0010-amend-the-rewrite-exception.md` exists, `docs/decisions/README.md`
      lists DR-0010, and DR-0006 and DR-0008 carry `updated_by` and one mark on each changed
      sentence. Met 2026-12-21: `e0cc76bd` adds the record, the index row and the marks; `33626f15`
      answers the review (five marker lines in four blobs, the date 2026-11-12).
- [x] 1.2 Restate the requirement "Published history changes only by the recorded decision" in
      the delta specification. Done when `openspec validate amend-the-rewrite-exception --strict`
      passes and the delta restates the complete requirement with every retained scenario. Met
      2026-12-21: `openspec validate amend-the-rewrite-exception --strict` reports the Change valid
      on `0ff25b7f`; the delta keeps all six existing scenarios and adds two.
- [x] 1.3 Name DR-0010 in the release guide's preamble and record the change under `Unreleased`
      in the Changelog. Done when both files name DR-0010 and the Changelog entry has no Forge
      link. Met 2026-12-21: `e0cc76bd` updates `docs/guides/publish-a-release.md` and
      `CHANGELOG.md`.

## 2. Check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in the artifacts.
      Done when the findings and their answers are recorded with the reviewer's report. Met
      2026-12-21: a fresh read-only reviewer of `938985fa..1854fe4d` found 3 Must, 2 Should and 4
      Nits; all are fixed in `33626f15` (`build/evidence/dr0024-rewrite-prep/review-1.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-21: `mise run check` on
      `875a3a08` passed format (`format-check-6.json`), project (`project-check-2.json`) and
      the host proof (`pass observed`, 9 gates, no Attestation) under host ticket
      `01797855998056043000-82190-193a2a97c2a73c60.json` (queued 20:26:38, admitted 20:27:03,
      released exit 0 at 20:27:15; `check-ticket-1.out`, `ticket-1-check.log`).

## Workflow follow-up

- Archive the Change after the independent review and the repository's check pass.
- One full proof of the archive head, landing on `dev`, publication to each Forge, and the Lane's
  retirement.
