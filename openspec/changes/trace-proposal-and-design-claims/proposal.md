## Why

The Change `declare-the-external-links-gate` needed an independent review to find two things its
own artifacts should have stated. Its proposal set the no-spec marker (`2a60dcd7`) after reading
the quality requirement "Live links qualify the published edition"; the search stopped there and
missed the verification requirement "Proof uses only installed shared checks", which said "The
profile SHALL declare no proof gates" and so forbade the gate registry the Change added (deltas
added in `42a49c96`). Its design said that the links which failed in the 10.3.0 release were all in
archived Changes, without reading that run's results again; three of the five failing URLs were in
decision records (corrected in `814743d5`). The first draft of this proposal repeated the second
defect: it described an earlier Change from memory, and review found the account wrong. The
department head decided on 2026-11-30 to open a Change that writes both checks into the OpenSpec
artifact rules.

## What Changes

- Add one proposal rule to `openspec/config.yaml`: search `openspec/specs` for every behavior the
  change touches; under Modified Capabilities, name each current requirement that the change
  contradicts or narrows, with its capability path; set `skip_specs` only when the search finds
  none, and then say what was searched.
- Add one design rule: whenever the design is written or revised, read each figure, count and
  quoted result again from its source and name that source.
- Record the change under `Unreleased`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. A search of `openspec/specs` for artifact rules, the OpenSpec configuration, proposals,
designs and figures found no current requirement that governs these rules or that they contradict
or narrow. The requirement that once governed task artifacts, "Active task artifacts remain
implementation checklists" (`f71f7f16`), left the specifications at archive `2c59ac0b`, whose
design records no reason; artifact rules have stayed in the OpenSpec configuration since. The
design rule refines, for designs, the charter's "Authority about facts" (`docs/charter.md`):
formal records trace back to their original basis, and memory is a lead, not a verified fact. This
Change sets `skip_specs`.

## Impact

`openspec/config.yaml` and `CHANGELOG.md` only. Every later Change's proposal and design are asked
to follow the two rules; review still judges whether they did. No guidance page, check or archived
Change changes.
