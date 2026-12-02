# Tasks

## 1. Specifications

- [x] 1.1 Write the `guidance-discovery` and `publication` deltas (design D7, D8);
      `openspec validate anchor-the-shared-rules-in-the-charter --strict` passes.

## 2. Charter

- [x] 2.1 Rewrite `docs/charter.md` as design D1 to D4 set out; each line of the charter at `7d64e5fb`
      stands where D1 names, which the review checks.
- [x] 2.2 Point the five links to the stop rule and the one to the breach rule at
      `charter.md#stop-and-escalate`; `git grep 'charter.md#purpose'` finds none outside archived
      Changes and released Changelog sections.

## 3. Topics and entries

- [x] 3.1 Apply design D5 to the seven other topic openings; no sentence before a topic's first body
      section states a rule (a must, should or may left there sits in a question or a noun clause),
      and each opening has a route.
- [x] 3.2 Apply design D6 to `README.md` and `docs/README.md`; neither they nor `AGENTS.md` use must,
      should or may for a duty.
- [x] 3.3 Add the layering sentence to step 4 of making a change in `CONTRIBUTING.md`, and an entry
      under `Unreleased` in the Changelog that names the new anchors, the moved anchor and the two
      duties whose reach changes.
- [x] 3.4 Name the five role subjects of design D9 and move the writing duty to communication (D1).

## 4. Verify

- [x] 4.1 `mise run check` passes on the lane.
- [x] 4.2 An independent review compares the charter and the openings at `7d64e5fb` with the new text
      against design D1 and D5, and its findings are answered in the text or in the design.
