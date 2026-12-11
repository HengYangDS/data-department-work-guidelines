## Why

On 2026-12-03 the department head chose that 11.0.0 waits for DR-0006's rewrite. The rewrite is
carried out by ETHOS, and its rebuild landing is not built: ETHOS's `dev` at `f7426e47`, read on
2026-12-11, holds no active Change for it, and ETHOS estimated on 2026-12-03 that it comes after
0.2.0, earliest 2027-01-02. `dev` has named 11.0.0 since 2026-12-10 with its notes under
`Unreleased`, and three statements stop the release as they stand: DR-0006 names 16 tags to
recreate, the [release steps](../../../CONTRIBUTING.md#publish-a-release) say the next edition
waits until the accepted branch tracks the rewrite's map, and the Change `cut-release-11-0-0` says
its cut waits for the rewrite. On 2026-12-11 the department head chose, among four routes put to
him, to release 11.0.0 before the rewrite rather than wait.

## What Changes

- [DR-0008](../../../docs/decisions/dr-0008-release-before-the-rewrite.md) records that decision:
  11.0.0 is released before the rewrite; the rewrite's tag set is every release tag published
  before it runs, the sixteen from `v8.0.0` to `v10.3.0` and `v11.0.0`; the map from replaced
  commits to their counterparts is due before the first edition released after the rewrite.
- DR-0006 gains the mark the record form requires on the sentence that names the tags: "(Added to
  by DR-0008)", and its index row reads "Accepted, updated by DR-0008".
- The [release steps](../../../CONTRIBUTING.md#publish-a-release) state the ordering once: an
  edition released before the recreation waits for nothing, and the first edition released after
  it waits until the accepted branch tracks the map. The steps themselves do not change.
- The Change `cut-release-11-0-0` changes its proposal, design and task 3.1 so that the cut
  follows this Change's landing instead of the rewrite.
- The `Unreleased` Changelog entry for DR-0006 states the extended tag set, and a new entry
  records DR-0008.

No specification, topic, check or contributor command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for release, edition, history, rewrite, tag, map and version.
Two requirements govern the act: "Published history changes only by the recorded decision" allows
"the one rewrite DR-0006 records", and this Change makes that record name a wider tag set without
changing the requirement's text; its scenario "A replaced commit is cited" asks for the map before
the next edition is released, which this Change reads as the first edition after the rewrite.
"An edition is released on a Forge by that Forge's own evidence" is unchanged. `.openspec.yaml`
therefore sets `skip_specs: true`.

## Duties

None of members and Agents doing the department's work. The act whose rules it shares is
publishing an edition and writing a decision record, which are maintainer acts. The rules on that
act are all of these: [guideline stewardship](../../../docs/charter.md#guideline-stewardship),
which says `VERSION` names the edition in preparation or the last release and that readers use the
signed tag for exact released content; the [fourth non-negotiable
boundary](../../../docs/charter.md#four-non-negotiable-boundaries), on claimed completion; the
[release steps](../../../CONTRIBUTING.md#publish-a-release), whose order this Change adjusts and
whose steps it leaves whole; and the record form in installed ETHOS's `docs-registry.md`, section
"Decision records", which fixes a record at acceptance and marks a part another record updates.
The charter and the eight topics were searched for release, version, history and record; they hold
no other rule on the act.

## Impact

- DR-0006 is marked and DR-0008 enters; the decision index gains one row and changes one.
- The release steps' preamble changes; no step changes.
- The rewrite, when ETHOS runs it, recreates one more tag and one more Release than DR-0006 named,
  and the Change that checks it derives the set from Git at the run's head.
- The `cut-release-11-0-0` Change's text changes, and its tasks 3.1 to 3.4 run next.
- No check, gate, specification or topic changes. `tasks.md` is the sole progress ledger.
