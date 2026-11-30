## Why

The Change `declare-the-external-links-gate` needed independent review to find two defects in its
own artifacts. Its proposal set `skip_specs` (`2a60dcd7`) after reading
the quality requirement "Live links qualify the published edition"; the search stopped there and
missed the verification requirement "Proof uses only installed shared checks", which said "The
profile SHALL declare no proof gates" and so forbade the gate registry the Change added (deltas
added in `42a49c96`). While answering that review, its design was revised to say that the links
which failed in the 10.3.0 release were all in archived Changes, without reading that run's results
again (`42a49c96`); three of the five failing URLs were in decision records (corrected in
`814743d5`). The first draft of this proposal repeated the second defect: it gave an account of an
earlier Change without reading its record again, and review found the account wrong. The
department head decided on 2026-11-30 to open a Change that writes both checks into the OpenSpec
artifact rules.

## What Changes

- Add one proposal rule to `openspec/config.yaml`: search `openspec/specs` for every behavior the
  change touches; under Modified Capabilities, name each current requirement that the change
  contradicts or narrows, with its capability path; set `skip_specs` only when the search finds
  none, and then say what was searched.
- Add to the shared context, which OpenSpec returns with every artifact's instructions: whenever an
  artifact is written or revised, read each reported figure, count, quoted result and account of
  another Change or run in it again from its source, and name that source. A value that a
  requirement sets is a rule, not a report, and needs no source.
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
shared statement refines, for OpenSpec artifacts, the charter's "Authority about facts"
(`docs/charter.md`):
formal records trace back to their original basis, and memory is a lead, not a verified fact. This
Change sets `skip_specs`.

## Impact

`openspec/config.yaml` and `CHANGELOG.md` only. Every later Change's artifacts are asked to follow
the rule and the statement; review still judges whether they did. No guidance page, check or archived
Change changes.
