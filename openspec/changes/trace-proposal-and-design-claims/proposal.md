## Why

Recent Changes needed an independent review to find what their own artifacts should have stated.
`hire-for-qualities-and-tell-tiers` first merged two new rules into one requirement
(split in `5c96b7e9`). `declare-the-external-links-gate` set the no-spec marker, although the
verification requirement "Proof uses only installed shared checks" forbade the gate registry it
added (deltas added in `42a49c96`), and its design gave a wrong account of which links had failed
in the 10.3.0 release (corrected in `814743d5`). In each case the writer worked from their own
reading: no one searched the specifications for the requirements the change touched, and figures
were written from memory. The department head decided on 2026-11-30 to open a Change that writes
both checks into the OpenSpec artifact rules.

## What Changes

- Add one proposal rule to `openspec/config.yaml`: name, under Modified Capabilities, each current
  requirement that the change contradicts or narrows, found by searching the specifications for
  every behavior it touches; use the no-spec marker only when that search finds none.
- Add one design rule: read each figure, count and quoted result again from its source when the
  design is written, and name that source.
- Record the change under `Unreleased`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. A search of `openspec/specs` for artifact rules, the OpenSpec configuration and proposal or
design obligations found no requirement that governs these rules; "DDWG selects native source and
branch parameters" gives official OpenSpec the ownership of material intent, which these rules
keep. This Change uses the official no-spec marker.

## Impact

`openspec/config.yaml` and `CHANGELOG.md` only. Every later Change's proposal and design follow
the two rules; no guidance page, check or archived Change changes.
