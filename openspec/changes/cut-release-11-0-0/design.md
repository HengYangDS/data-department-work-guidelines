## Context

See [proposal.md](proposal.md). The judgement rests on the `Removed` section of
[the Changelog](../../../CHANGELOG.md) and on the definition of the public surface in
[publication](../../../openspec/specs/publication/spec.md): normative duties, stable member and Agent
routes, and contributor commands.

## Goals / Non-Goals

**Goals:**

- The edition takes the increment the public surface requires, with the requirement and the
  Changelog entry that support it named.
- `VERSION` reads 11.0.0 before the source is cut, and `Unreleased` keeps its notes until step 3
  of [publishing a release](../../../CONTRIBUTING.md#publish-a-release) moves them.

**Non-Goals:**

- Rewriting published history, signing the tag, creating the Forge Release or running the
  post-publication checks. DR-0006 covers the rewrite and precedes this edition.
- Changing any specification, topic, check or contributor command for the release.

## Decisions

- **Major, not minor.** The growth page loses the score and the procedure by which a period was
  assessed, and the work-practice specification leaves with two duties only it stated. Those are
  normative duties, and readers reached them by routes that no longer exist; the requirement
  "Versions follow the compatibility of the public surface" makes that incompatible. Alternative
  considered: a minor increment on the reading that these were editorial clean-ups; rejected,
  because a reader who followed the old procedure can no longer find it, and the Changelog records
  the department head's decisions that removed it.
- **The 27 removed specification requirements support the judgement but do not carry it alone.**
  DR-0007 settles that the topics, not the specifications, state duties; a specification states
  what the repository promises its readers and maintainers. The major increment therefore rests on
  the growth page and the two work-practice duties, not on the specification removals.
- **`VERSION` moves inside this Change.** Step 1 of publishing a release sets it under the Change,
  so the number and the Change that justifies it land together.
- **Publication waits for DR-0006.** The requirement "A replaced commit is cited" says that before
  the next edition is released, the accepted branch tracks a map from each replaced commit to its
  counterpart, and Contributing says the next edition waits until it does. Preparing the source
  now does not order that rewrite or date it.

## Risks / Trade-offs

- [The rewrite is delayed, so 11.0.0 stays tagged off] → The edition remains prepared but
  untagged, which the requirement "A release is prepared but not yet tagged" allows; `Unreleased`
  keeps growing and step 3 moves all of it under the dated heading when the source is cut.
- [`VERSION` reaches a check that reads it before the edition is published] → The checks read
  whichever number the checkout carries; a failure there names the reader and is fixed in this
  Change rather than by moving the number back.

## Migration Plan

Set `VERSION`, run the repository's check and the full proof on the lane head, then land the
accepted Change through ETHOS. The tag, the Release and the post-publication checks run after
DR-0006's rewrite has landed and been published.
