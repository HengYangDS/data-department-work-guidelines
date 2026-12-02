# Tasks

## 1. Move the sections

- [x] 1.1 Move Emergencies and Exceptions to the end of `docs/deliver.md` and the rule-change paragraph
      to the end of Improve the Existing Mechanism (design D1, D5), leaving the pointer of D4; the
      moved text equals the base byte for byte apart from the links of D6 and D9
- [x] 1.2 Move Grow Capability Through Real Work after The Professional Sequence in `docs/grow.md`
      (D2), leaving the pointer; the moved text equals the base byte for byte
- [x] 1.3 Move Use Scores with Care to the end of Three Scales, One Line of Evidence (D3), leaving the
      pointer; the moved text equals the base apart from the local tier link and the link of D9

## 2. Routes and gaps

- [x] 2.1 Point every link to a moved section at its new anchor; no Markdown link target outside
      `openspec/changes/archive` names a moved anchor on `evolve.md`, and the Changelog names the old
      anchors only as code
- [x] 2.2 Make the openings, `canonical_for` fields and the charter's list of topics follow the moves
      and one order (D8)
- [x] 2.3 Add the restoring sentence and the two links of D6 and D9, and name the decision owner in the
      escalation (D7)

## 3. Record and verify

- [x] 3.1 Add a Changelog entry under `Unreleased` that lists the three moved anchors
- [x] 3.2 Walk seven reader routes (an Agent's delegated analysis, admitting a new data source to
      production, escalating a risk when time is short, assessing a grade, coaching a member, from
      the emergency section to restoring data, from a review of risks to the scoring rules); each
      reaches its section within two links from where the reader starts, recorded in the lane's
      evidence
- [x] 3.3 `mise run check` and `openspec validate move-emergencies-coaching-and-scores --strict` pass
      on the lane

## Workflow follow-up

- After landing, tell the `architecture-publications` session the three new anchors.
