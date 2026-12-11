## Why

On 2026-12-03 the department head chose that 11.0.0 waits for DR-0006's rewrite, and the
[release steps](../../../../CONTRIBUTING.md#publish-a-release) said the next edition waits until the
accepted branch tracks the rewrite's commit map. ETHOS carries out the rewrite with the second
landing of its history rebuild, which is not built: ETHOS's `dev` at `66d22b66`, read on
2026-12-11, holds no active Change for it. The department head placed that landing after ETHOS's
0.2.0 release (his word of 2026-12-03, as the ETHOS product session relayed it), and that session
estimated the earliest date as 2027-01-02. `dev` on both Forges has carried 11.0.0 since
2026-12-11, untagged, and the Change `cut-release-11-0-0` says its cut waits for the rewrite. On
2026-12-11 the department head chose, among four routes put to him, to release 11.0.0 before the
rewrite rather than wait.

## What Changes

- [DR-0008](../../../../docs/decisions/dr-0008-release-before-the-rewrite.md) records that decision:
  11.0.0 is released first, so the rewrite also recreates `v11.0.0`, and the commit map is due
  before the first edition released after the rewrite. It states what the edition gives up: its
  tree keeps citations of commits the rewrite replaces, which resolve through the map.
- DR-0006 gains the mark the record form requires on the sentence that counts the tags,
  "(Added to by DR-0008.)", and its index row reads "Accepted, updated by DR-0008".
- The release steps' preamble states the order: an edition released before the recreation needs no
  commit map, and the first edition released after it waits until the accepted branch tracks the
  map. No step changes.
- The Change `cut-release-11-0-0` changes its proposal, design and task 3.1 so that the cut
  follows this Change's landing instead of the rewrite.
- The `Unreleased` Changelog entry for DR-0006 no longer counts sixteen tags, and a new entry
  records DR-0008.

Out of scope: running, dating or scoping the rewrite, which ETHOS carries out under DR-0006;
correcting the live citations on `dev`, which stays with the Change that follows the rewrite; and
any specification, topic, check or contributor command.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for release, edition, history, rewrite, tag, map and version,
and two requirements govern the act.

- "Published history changes only by the recorded decision" allows "the one rewrite DR-0006
  records". DR-0006 defines that rewrite by its oldest replaced commit, whose new id gives new ids
  to "that commit and every later one", so a tag on a later commit is recreated by the same rewrite
  and not by another; the
  [archived Change that added the requirement](../2026-12-01-allow-the-decided-history-rewrite/proposal.md)
  says its own later commits change too. The scenario "Another rewrite is proposed" therefore does not apply, and DR-0008
  states a consequence of DR-0006's definition rather than widening it. The scenario "A replaced
  commit is cited" asks for the map before the next edition once the rewrite has been published,
  which is the first edition after it.
- "An edition is released on a Forge by that Forge's own evidence" is unchanged.

`.openspec.yaml` therefore sets `skip_specs: true`.

## Duties

No duty of members and Agents doing the department's work changes. Publishing an edition and
writing a decision record are maintainer acts, and these are all the rules on them in the charter
and the topics, found by searching both for release, version, history, record and decision:
[guideline stewardship](../../../../docs/charter.md#guideline-stewardship), on what `VERSION` names
and on using the signed tag for exact released content; the third item of the order in
[two kinds of authority](../../../../docs/charter.md#two-kinds-of-authority), which ranks decision
records; the [fourth non-negotiable boundary](../../../../docs/charter.md#four-non-negotiable-boundaries),
on claimed completion; and, in [communication](../../../../docs/communicate.md),
[writing for fidelity, clarity and elegance](../../../../docs/communicate.md#write-for-fidelity-clarity-and-elegance)
and [structuring a decision document](../../../../docs/communicate.md#structure-a-decision-document).
None changes, and DR-0008 is written to them. Outside the topics, the
[release steps](../../../../CONTRIBUTING.md#publish-a-release) change only in their preamble, and the
record form in installed ETHOS's `docs-registry.md`, section "Decision records", sets how DR-0006
is marked.

## Impact

- DR-0006 is marked and DR-0008 enters; the decision index gains one row and changes one.
- The release steps' preamble changes; no step changes.
- When ETHOS runs the rewrite, it recreates `v11.0.0` and its Release beside the sixteen DR-0006
  counted, and the Change that checks the rewrite derives the set from Git at the run's head.
- The text of `cut-release-11-0-0` changes, and its tasks 3.1 to 3.4 run next.
- `tasks.md` is the sole progress ledger.
