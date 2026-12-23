## 1. Decision and requirement

Evidence files named below are under `build/evidence/remove-agent-co-author-lines/`.

- [x] 1.1 Add DR-0012, mark the two sentences of DR-0010 that it adds to, and bring the index up to
      date. Done when DR-0012 meets the form, each relation has its reverse, and the paradigm
      reports no gap.
      Met 2026-12-23: the form checks and the paradigm report nothing (`readiness.json`,
      `lane-status.json`).
- [x] 1.2 Restate the requirement in the delta. Done when the strict OpenSpec validation passes and
      the delta keeps every scenario, changed only as the proposal says.
      Met 2026-12-23: validation passes, and a word diff shows only the named edits.
- [x] 1.3 Say in Make a change that a commit carries no agent trace, name DR-0012 in the release
      guide, and record the change under `Unreleased`. Done when the three files say so and the
      lane format check passes.
      Met 2026-12-23: the three files say so (`format-check.json`).

## 2. Verify

- [x] 2.1 Review the whole Change independently, read-only. Done when each finding is recorded in
      the evidence and answered in the files.
      Met 2026-12-23: three rounds by one fresh reviewer, the last without a must-fix
      (`review-1.md`, `review-2.md`, `review-3.md`).
- [x] 2.2 Run `mise run check` under one host ticket. Done when it passes on the commit it names.
      Met 2026-12-23: ticket `01798025402555479000-79886-b58e43905755d182.json` ran it on `2d7c233d`
      with exit 0 (`check-ticket.out`, `check-ticket.log`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head, landing on `dev`,
publication to each Forge and the Lane's retirement. The next Change adds the line to the
rebuild record of `remove-generated-line-from-history`, compares its counts with ETHOS's census, and
moves its `base` to the new `dev` head.
