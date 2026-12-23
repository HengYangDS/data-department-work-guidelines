# Tasks

## 1. Land the record

- [x] 1.1 Write `rebuild.toml` and this Change's artifacts. Done when the record's base is
      `ea72b3fcbdcf207b1bf8a3993ccea00f4d9636fb`, its three entries carry the counts 73, 8,762
      and 3 that `readiness-4.json` reports, its refs match `git for-each-ref` (outside the
      Lane's `work/` branch) and `git ls-remote` heads and tags on both Forges, and
      `ethos lane format --check` and `ethos lane project --check` pass. Met 2026-12-22:
      `a8ccb319` writes the record and the artifacts; `readiness-4.json` reports the counts on
      the same record; format and project checks pass.

## 2. Check

- [x] 2.1 Review the Change independently, read-only, and answer every finding in the artifacts.
      Done when the findings and their answers are recorded with the reviewer's report. Met
      2026-12-22: a fresh read-only reviewer of `ea72b3fc..a8ccb319` found 1 Must, 5 Should and
      4 Nits; all are answered in `0085d70` (`build/evidence/dr0024-rewrite-prep/review-3.md`).
- [x] 2.2 Run the repository's check on the lane head under one host ticket. Done when
      `mise run check` passes on the commit it names. Met 2026-12-22: `mise run check` on
      `db07354` passed format (`changed_count` 0), project (conforming) and the host proof
      (`pass observed`, 9 gates, no Attestation) under host ticket
      `01797880466499494000-13777-08cd4bd450a96524.json` (queued 03:14:27, admitted 03:14:26,
      released exit 0 at 03:14:36; `check-ticket-1.out`, `ticket-1-check.log`).

## 3. Re-anchor

- [x] 3.1 Move the record's `base` from `ea72b3fc` to the accepted head after Change
      `rebind-ethos-beta-18` landed on `dev` (`569aad90`). Done when `rebuild.toml` names
      `569aad90` as `base`, its entries and counts are unchanged, and
      `git log --format= --name-only -m --no-renames base..old` lists only this Change's
      directory. Met 2026-12-22: `rebuild.toml` names `569aad90` as `base`; the diff from
      `569aad90` changes only that line, so the three entries and their counts 73, 8,762 and 3
      are unchanged, and `git log --format= --name-only -m --no-renames 569aad90..10deeda2`
      lists only this Change's four files.

## 4. Re-anchor after the 0.2.0 rebind

- [x] 4.1 Move the record's `base` from `569aad90` to the accepted head after Change
      `rebind-ethos-0-2-0` landed on `dev` (`e7b2c34d`). Done when `rebuild.toml` names
      `e7b2c34d` as `base`, its entries and counts are unchanged, and
      `git log --format= --name-only -m --no-renames base..old` lists only this Change's
      directory. Met 2026-12-23: `rebuild.toml` names `e7b2c34d` as `base`; the commit that
      carries this line changes only `base`, so the three entries and their counts 73, 8,762
      and 3 are unchanged, and the range from `e7b2c34d` to that commit lists only this
      Change's four files.

## 5. Co-author line and last move of the base

- [x] 5.1 Declare the co-author line that DR-0012 adds, and move `base` to the accepted head that
      carries DR-0012 (`6d5b90f8`). Done when the record holds four entries, the new one with the
      count that ETHOS's census finds, and nothing outside this Change's directory changes. Met
      2026-12-23: the record adds the `trailers` entry with count 8, the census counts 8 trailers
      under local branches, and the other three entries are unchanged.
- [ ] 5.2 When an ETHOS release that can apply the rewrite is locked, move `base` to the accepted
      head, run the census again, and read readiness. If readiness reports a count gap, regenerate
      the entries with the keyed scan. Done when the census counts as many trailers under local
      branches as the `trailers` entry declares, and readiness passes.

## Workflow follow-up

- One full proof of the lane head (landing precondition), landing on `dev`, publication to each
  Forge's `dev`, and the Lane's retirement. The Change is not archived: it stays active until the
  rewrite applies, because the record's binding requires `base..old` to touch only this Change.
- After ETHOS applies the rewrite: archive this Change, land the commit map, record the recreated
  tags' CI and the pins in other repositories, and add the Changelog entry.
