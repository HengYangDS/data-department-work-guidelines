## 1. Prepare

- [x] 1.1 Determine the increment from the public surface and record its basis. Done when
      `proposal.md` names the `Unreleased` entries and both it and `design.md` name the minor
      increment and the requirement it rests on. Met 2026-12-17: `proposal.md` names the
      `Unreleased` entries (one Added, nine Changed, two Fixed), the requirement "Versions follow
      the compatibility of the public surface", and the minor increment; `design.md` gives the
      same judgement and its alternatives (commit `c4dbcfff`).
- [x] 1.2 Set `VERSION` to 11.1.0. Done when `cat VERSION` reads `11.1.0`. Met 2026-12-17:
      `cat VERSION` reads `11.1.0` (commit `d59a24c2`).

## 2. Review and check

- [ ] 2.1 Review the Change independently, read-only, and answer every finding in code or in
      `design.md`. Done when the findings and their answers are recorded with the reviewer's
      report.
- [ ] 2.2 Run the repository's check under one host ticket. Done when `mise run check` passes on
      the commit it names.

Workflow follow-up, not tasks: the archive, one full proof of the archive head (`ethos prove
--execute --full`), landing on `dev`, steps 3 to 5 of publishing a release (the cut, the tag, the
Release and the link gate), publication to each Forge, and the Lane's retirement.
