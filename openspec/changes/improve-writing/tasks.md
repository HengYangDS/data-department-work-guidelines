## 1. Apply the review

- [x] 1.1 Rewrite the reviewed sentences in the eight topics, the land guide and the Skill README;
      rename the four headings and update every in-tree link, the Changelog included. Done when
      every item in the review is applied or recorded as not taken, and `mise run check` passes.
      Met 2026-12-30: `97ce3036` applies 23 of the 26 items; three are not taken (the two
      decision-record punctuation pairs and the weak requirement-name change in design.md);
      `mise run check` passed on it.
- [x] 1.2 Record the Changelog entry naming the moved anchors and the decision on historical
      records. Done when the entry is present.
      Met 2026-12-30: same commit; the entry names the four moved anchors.

## 2. Check

- [x] 2.1 Run `mise run check` on the lane head and `ethos prove --readiness --execute` on the
      evidence head. Done when both pass.
      Met 2026-12-30: `mise run check` exit 0 on `97ce3036`; the readiness run is on the evidence head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
