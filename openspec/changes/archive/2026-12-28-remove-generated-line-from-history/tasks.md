# Tasks

## 1. Land the record

- [x] 1.1 Write `rebuild.toml` and this Change's artifacts. Done when the record's base is
      `24c790e1815d7012ec21c99e3ef554b5259c8b17`, its three entries carry the counts 73, 8,762
      and 3 that `readiness-4.json` reports, its refs match `git for-each-ref` (outside the
      Lane's `work/` branch) and `git ls-remote` heads and tags on both Forges, and
      `ethos lane format --check` and `ethos lane project --check` pass. Met 2026-12-22:
      `aa9d68a3` writes the record and the artifacts; `readiness-4.json` reports the counts on
      the same record; format and project checks pass.

## 2. Check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in the artifacts.
      Done when the findings and their answers are recorded with the reviewer's report. Met
      2026-12-22: a fresh read-only reviewer of `24c790e1..aa9d68a3` found 1 Must, 5 Should and
      4 Nits; all are answered in `a3da074` (`build/evidence/dr0024-rewrite-prep/review-3.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-22: `mise run check` on
      `8ed190c` passed format (`changed_count` 0), project (conforming) and the host proof
      (`pass observed`, 9 gates, no Attestation) under host ticket
      `01797880466499494000-13777-08cd4bd450a96524.json` (queued 03:14:27, admitted 03:14:26,
      released exit 0 at 03:14:36; `check-ticket-1.out`, `ticket-1-check.log`).

## 3. Re-anchor

- [x] 3.1 Move the record's `base` from `24c790e1` to the accepted head after Change
      `rebind-ethos-beta-18` landed on `dev` (`47074eab`). Done when `rebuild.toml` names
      `47074eab` as `base`, its entries and counts are unchanged, and
      `git log --format= --name-only -m --no-renames base..old` lists only this Change's
      directory. Met 2026-12-22: `rebuild.toml` names `47074eab` as `base`; the diff from
      `47074eab` changes only that line, so the three entries and their counts 73, 8,762 and 3
      are unchanged, and `git log --format= --name-only -m --no-renames 47074eab..1ed27700`
      lists only this Change's four files.

## 4. Re-anchor after the 0.2.0 rebind

- [x] 4.1 Move the record's `base` from `47074eab` to the accepted head after Change
      `rebind-ethos-0-2-0` landed on `dev` (`d81b97c6`). Done when `rebuild.toml` names
      `d81b97c6` as `base`, its entries and counts are unchanged, and
      `git log --format= --name-only -m --no-renames base..old` lists only this Change's
      directory. Met 2026-12-23: `rebuild.toml` names `d81b97c6` as `base`; the commit that
      carries this line changes only `base`, so the three entries and their counts 73, 8,762
      and 3 are unchanged, and the range from `d81b97c6` to that commit lists only this
      Change's four files.

## 5. Co-author line and last move of the base

- [x] 5.1 Declare the co-author line that DR-0012 adds, and move `base` to the accepted head that
      carries DR-0012 (`96f51297`). Done when the record holds four entries, the new one with the
      count that ETHOS's census finds, and nothing outside this Change's directory changes. Met
      2026-12-23: the record adds the `trailers` entry with count 8, the census counts 8 trailers
      under local branches, and the other three entries are unchanged.
- [x] 5.2 When an ETHOS release that can apply the rewrite is locked, move `base` to the accepted
      head, run the census again, and read readiness. If readiness reports a count gap, regenerate
      the entries with the keyed scan. Done when the census counts as many trailers under local
      branches as the `trailers` entry declares, and readiness passes. Met 2026-12-26: ETHOS
      0.3.0-beta.1 is locked; commit `efb407da` re-anchors `base` to `ee472d7b`, the accepted head
      after `rebind-ethos-0-3-0-beta-1`. `reanchor-census-dev.json` counts 8 trailers, 73
      paragraphs, 8,762 spans and 3 paths, and `reanchor-readiness-dev.json` is
      `pass / ready_to_rebuild` with the declared counts 8, 73, 8,762 and 3. `real-apply.json`
      then records the rewrite applied at `8ebe79c3`, 1,326 commits.

## Workflow follow-up

- One full proof of the lane head (landing precondition), landing on `dev`, publication to each
  Forge's `dev`, and the Lane's retirement. The Change is not archived: it stays active until the
  rewrite applies, because the record's binding requires `base..old` to touch only this Change.
- After ETHOS applies the rewrite: archive this Change, land the commit map, record the recreated
  tags' CI and the pins in other repositories, and add the Changelog entry.
