## Why

Since 10.3.0 on 2026-11-30, `dev` has taken 45 archived Changes. Several of them change, in an
incompatible way, what this repository promises its readers, the projects that cite it, and its
maintainers:

- The work score and the measuring rules leave [Grades, tiers, and growth](../../../docs/grow.md): the
  five-level score for one piece of work, how a period is read with its two further conditions
  for D, the evidence for a tier, and the procedure of assessing fairly. The `Removed` section of
  [the Changelog](../../../CHANGELOG.md) records this as the department head's decision of 2026-12-02.
- The work-practice specification leaves, and with it two duties that only that specification
  stated (the same section, fourth entry).
- The `quality` and `repository-governance` specifications and 27 requirements across five
  specifications leave (second entry), and the four governance pages with the two OpenSpec
  indexes do as well, their procedures moving into [Contributing](../../../CONTRIBUTING.md) (fifth entry).

The public surface is normative duties, stable member and Agent routes, and contributor
commands ([publication](../../../openspec/specs/publication/spec.md)). Removing duties, and the routes
readers reached them by, is incompatible rather than additive, so the next edition takes a major
increment.

## What Changes

- `VERSION` moves from 10.3.0 to 11.0.0.
- `Unreleased` stays as it is. Step 3 of
  [publishing a release](../../../CONTRIBUTING.md#publish-a-release) moves it under a dated heading when
  the source is cut.
- No specification, topic, check or contributor command changes for this release.

Out of scope: the one rewrite of published history that DR-0006 records and that precedes this
edition; the tag, the Forge Release and the checks after publication, which steps 3 to 5 of
publishing a release cover.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `openspec/specs` was searched for version, release, publication and edition. The
publication requirements govern the edition this Change prepares and change none of their text,
so `.openspec.yaml` sets `skip_specs: true`.

## Duties

None of members or Agents doing Data Department work. Setting a version and keeping the notes
tied to `dev` binds no one who reads or cites the guidelines, so no topic changes.

## Impact

- DR-0006's rewrite must land first. The requirement
  [Published history changes only by the recorded decision](../../../openspec/specs/publication/spec.md)
  says that before the next edition is released, the accepted branch tracks a map from each
  replaced commit to its counterpart.
- Both Forges receive the edition through the steps in [Contributing](../../../CONTRIBUTING.md); source
  jobs, the signed tag and the Release are observed per peer, and neither peer's evidence
  substitutes for the other's.
