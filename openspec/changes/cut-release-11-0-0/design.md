## Context

See [proposal.md](proposal.md). The judgement rests on the `Removed` section of
[the Changelog](../../../CHANGELOG.md), entries 1, 2, 4 and 5, and on the public surface as
[publication](../../../openspec/specs/publication/spec.md) defines it.

## Goals / Non-Goals

**Goals:**

- The edition takes the increment the public surface requires, with the requirement and the
  Changelog entries that support it named.
- `VERSION` reads 11.0.0 before the source is cut, and `Unreleased` keeps its notes until step 3
  of [publishing a release](../../../CONTRIBUTING.md#publish-a-release) moves them.
- The edition is cut, tagged and released on each peer by steps 3 to 5, before DR-0006's rewrite.

**Non-Goals:**

- Rewriting published history. DR-0006 covers the rewrite, as DR-0008 updates it; the rewrite
  follows this edition's release.
- Changing any specification, topic, check or contributor command for the release.

## Decisions

- **Major, not minor.** The growth page loses the score and the procedure by which a period was
  assessed, and the work-practice specification leaves with two duties that only a specification
  stated. Those are normative duties, and readers reached them by routes that no longer exist;
  the requirement "Versions follow the compatibility of the public surface" says that
  incompatible changes to the public surface SHALL increment major. Alternative considered: a
  minor increment on the reading that these were editorial clean-ups; rejected, because a reader
  who followed the old procedure can no longer find it, and the Changelog records the department
  head's decisions that removed it. The scenario "A section moves" is the case this Change is
  distinguished from: no old heading stayed with one line pointing to its new place.
- **The 27 removed specification requirements corroborate the judgement; they are not what it
  rests on.** DR-0007 settles that the topics are the only normative text for a work duty, a duty
  of members and Agents in the department's work; a specification states only what the repository
  promises its readers, the projects that cite it, and its maintainers, and what can be checked
  about the repository itself. The major increment therefore rests on the growth page and the two
  duties a specification alone stated, not on the specification removals.
- **`VERSION` moves inside this Change.** Step 1 of publishing a release sets it under the Change,
  so the number and the Change that justifies it land together.
- **Publication does not wait for DR-0006, as DR-0008 records.** The scenario "A replaced commit
  is cited", under the requirement "Published history changes only by the recorded decision", says
  that once the rewrite has been published, the accepted branch tracks a map from each replaced
  commit to its counterpart before the next edition is released. The first edition released after
  the rewrite owes it; this one comes before the rewrite. Alternative considered: the department
  head's choice of 2026-12-03 to wait; he replaced it on 2026-12-11.
- **The Change lands active.** Step 2 accepts the prepared source on `dev`; steps 3 to 5 still owe
  the cut, the tag, the Release and their observation. Prove and land in Contributing keeps a
  Change that still owes delivery active until it has it, so this Change archives after step 5.
  Alternative considered: hold the source in the Work Lane until the rewrite is dated; rejected,
  because the lane would have to follow every Change that lands on `dev` in the meantime, and the
  number would reach the accepted branch only on the day of the release.

## Risks / Trade-offs

- [The rewrite follows this edition, so `v11.0.0` is a tag the rewrite later recreates] → DR-0008
  records that scope, and the requirement's scenario "The decided rewrite reaches a peer" already
  covers recreating a tag and its Release with the original name, message and notes. A reader who
  pinned the old commit resolves it through the map.
- [The edition's tree cites commits the rewrite replaces, among them DR-0005's three links, and the
  recreated `v11.0.0` keeps them] → DR-0008 states the cost; the citations resolve through the map,
  and correcting the live ones on `dev` stays with the Change that follows the rewrite.
- [`VERSION` reaches a check that reads it before the edition is published] → The checks read
  whichever number the checkout carries; a failure there names the reader and is fixed in this
  Change rather than by moving the number back.

## Migration Plan

Set `VERSION`, run the repository's check and the full proof of the Change on the lane head,
publish this head to a proposal ref and read its run, then land the Change on `dev`, publish the
accepted and release branches to each peer, and retire the proposal ref once the accepted ref is
delivered. The cut, the tag, the Release and the checks after publication follow this Change's
landing; DR-0006's rewrite follows them, as DR-0008 records, and the Change archives once they have
their evidence.
