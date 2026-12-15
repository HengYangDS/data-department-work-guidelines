## Why

`openspec/config.yaml` tells a Change what its tasks may hold, but it does not say where its proof
sits. The cost of that silence was measured on 2026-12-13: five Changes drew nine full proofs, four
of them avoidable, and each of the four proved a source head that the archive commit then replaced
(`build/evidence/retrospectives/2026-12-13.md`, "Corrections at their owners"). Installed ETHOS
already leaves a Change's archive pending verification — `proof_not_proven` — until its archive head
is proved, as the `move-the-ci-supply-to-2026-12-7` Change met at 10:30 on 2026-12-14, so a proof of
the source head buys nothing the archive-head proof does not give.

## What Changes

- Add one rule under `rules.tasks` in `openspec/config.yaml`: the full proof is a landing
  precondition, not a task; a Change's tasks end at the independent review and the repository's own
  check, and `ethos prove --execute --full` proves the archive head once before landing.
- Leave the block's other sentences as they are, including the one that forbids recording a Change's
  landing, archive or Lane retirement as a completed task: this rule adds only where the proof sits.
- Record the rule in `CHANGELOG.md` under Changed.

## Capabilities

### New Capabilities

None. No behaviour promised to readers, the projects that cite the guidelines, or maintainers changes.

### Modified Capabilities

None. Searched `openspec/specs` for every requirement naming the proof or what a Change's tasks may
hold: `verification/spec.md` states that verification is installed ETHOS's full proof, and
`publication/spec.md` names the declared proof among a release's records; neither states what a
Change's tasks contain, and both stay true as written. The artifact rules' owner is
`openspec/config.yaml`, which DR-0005 names as its `current_owner`. `.openspec.yaml` sets `skip_specs`,
and the Changelog says so.

## Work duties

None. The rule binds the author of a Change — the maintainer, and an Agent running a Change — not a
member or an Agent doing Data Department work. The topics under `docs/` hold no rule on a Change's
tasks or its proof (`git grep -n -i 'full proof\|archiv' -- docs/*.md` finds no statement about
them). The other rules on the same act are the existing sentences of `openspec/config.yaml` and
[Prove and land](../../../../CONTRIBUTING.md#prove-and-land) in `CONTRIBUTING.md`, and this Change alters
none of them.

## Impact

- `openspec/config.yaml` (one rule) and `CHANGELOG.md` (one entry).
- `CONTRIBUTING.md` is not changed here. Its "Prove and land" tells a reader to prove the source
  head, land the Change, and then prove the archive commit, which remains a valid sequence but pays
  the extra proof this rule removes. Aligning the page is its own change, with the release steps in
  view; this Change records the tension rather than half-fixing it.
