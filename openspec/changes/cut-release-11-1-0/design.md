## Context

See [proposal.md](proposal.md). The judgement rests on the `Unreleased` section of
[the Changelog](../../../CHANGELOG.md) — one Added, nine Changed and two Fixed entries — and on
the public surface as [publication](../../../openspec/specs/publication/spec.md) defines it.

## Goals / Non-Goals

**Goals:**

- The edition takes the minor increment the public surface requires, with the requirement and the
  Changelog entries that support it named.
- `VERSION` reads 11.1.0 before the source is cut, and `Unreleased` keeps its notes until step 3 of
  [publishing a release](../../../CONTRIBUTING.md#publish-a-release) moves them.

**Non-Goals:**

- Rewriting published history. DR-0006 covers the rewrite, as DR-0008 updates it; ETHOS carries it
  out under DR-0006.
- Changing any specification, topic, check or contributor command for the release.

## Decisions

- **Minor, not major or patch.** Every `Unreleased` entry adds to or changes the repository in a
  compatible way, and none removes or narrows the public surface. The licence change from MIT to
  CC BY 4.0 applies to future editions only, earlier editions keep MIT, and it lies outside the
  public surface the requirement defines. The requirement "Versions follow the compatibility of the
  public surface" assigns minor to compatible additions or deprecations and patch to compatible
  fixes. Alternative considered: a patch increment because two Fixed entries correct release steps;
  rejected, because the same section also adds and changes reader-facing text, and the increment
  answers the whole set.
- **`VERSION` moves inside this Change.** Step 1 of publishing a release sets it under the Change,
  so the number and the Change that justifies it land together.
- **The Change's tasks end at review and check.** The full proof is a landing precondition, and
  the cut, tag, Release and link gate follow under publishing a release as workflow steps, not
  tasks, as `openspec/config.yaml` requires.

## Risks / Trade-offs

- [`VERSION` reaches a check that reads it before the edition is published] → The checks read
  whichever number the checkout carries; a failure there names the reader and is fixed in this
  Change rather than by moving the number back.

## Migration Plan

Set `VERSION`, review the Change and run the repository's check, archive it, prove the archive
head, land it on `dev`, then follow steps 3 to 5 of publishing a release to cut, tag, release on
each peer and check the links. Those steps wait for the department head's word before the `main`
push, the tag and the Release (O3 in `build/evidence/owner-words.md`, 2026-12-16 09:06); O3's
earlier precondition, binding ETHOS beta.16 and publishing `dev` to both Forges, was met on
2026-12-17.
