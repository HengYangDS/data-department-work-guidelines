## Why

`CONTRIBUTING.md`'s "Prove and land" tells a maintainer to publish a head to a proposal ref so that
GitHub's per-commit check exists for that head, and to read that run before publishing the accepted
ref. It says nothing about that ref afterwards. The two Changes landed on 2026-12-05 left three
proposal refs on the Forges — GitHub held both, GitLab held one, and GitLab's copy of the other
never existed — and they were still there on 12-07, when the department head asked whether that
close-out had been forgotten. The behaviour is ETHOS's and already derived: `ethos publish --retire`
covers "a proposal or legacy role ref whose content an accepted peer branch contains". The guide is
the one carrier that omits the step, so a maintainer who follows it leaves the refs behind.

## What Changes

- Add to "Prove and land" the step that retires a proposal ref once the accepted ref has been called
  delivered: derive the request with `ethos publish --retire --ref … --probe-remote --expect-head
  OID --json`, read the receipt's per-peer expected value, and apply it with `--retire --receipt …
  --receipt-sha256 … --apply --authorize`. Say that a proposal ref is retired only while the
  accepted branch contains its content, and that the Forges' branch list is read back afterwards.
- Record the addition in `CHANGELOG.md` under Changed.

## Capabilities

### New Capabilities

None. The Change adds no capability: `CONTRIBUTING.md` states how an existing requirement of the
publication spec is met, and no new behaviour is promised to readers or projects.

### Modified Capabilities

None. The search covered `openspec/specs/publication/spec.md` and
`openspec/specs/verification/spec.md` for every requirement on publication, protected refs and
required checks, and `openspec/specs/guidance-discovery/spec.md` for what the guide may state.
Retiring a review ref that the accepted branch already contains adds no requirement to any of them
and narrows none: it tells a maintainer how the review refs of an accepted publication stop being
open. `.openspec.yaml` therefore sets `skip_specs`, and the Changelog says so.

## Work duties

No duty changes.

## Impact

- `CONTRIBUTING.md` gains the step; `CHANGELOG.md` records it. No code, no dependency and no ETHOS
  change; the Forges' branch list ends with only the accepted and release branches.
