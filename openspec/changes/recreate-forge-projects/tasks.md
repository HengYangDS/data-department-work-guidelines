## 1. Decision and requirement

Evidence files named below are under `build/evidence/recreate-forge-projects/`.

- [x] 1.1 Add DR-0013, mark the sentence of DR-0010 that it adds to, and bring the index up to
      date. Done when DR-0013 meets the form, each relation has its reverse, and the paradigm
      reports no gap.
      Met 2026-12-23: the form checks and the paradigm report nothing (`readiness.json`).
- [x] 1.2 Restate the requirement in the delta. Done when the strict OpenSpec validation passes and
      the delta keeps every scenario, changed only as the proposal says.
      Met 2026-12-23: validation passes, and a word diff shows only the named edits.
- [x] 1.3 Name DR-0013 in the release guide and record the change under `Unreleased`. Done when
      both files say so and the lane format check passes.
      Met 2026-12-23: both files name it (`format-check.json`).

## 2. Verify

- [x] 2.1 Review the whole Change independently, read-only. Done when each finding is recorded in
      the evidence and answered in the files.
      Met 2026-12-23: a fresh reviewer read it twice; every finding is answered (`review-1.md`,
      `review-2.md`).
- [x] 2.2 Run `mise run check` under one host ticket. Done when it passes on the commit it names.
      Met 2026-12-23: ticket `01798031960166337000-84163-7acb39a6c0efe0e4.json` ran it on `5890e51d`
      with exit 0 (`check-ticket.out`, `check-ticket.log`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
publication to each Forge and the Lane's retirement. The deletions, the new projects and the
tracked list belong to the rewrite and the Change that follows it.
