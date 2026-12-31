## 1. Record the replies and remove the restatements

- [x] 1.1 Add Requests 25–27 to `docs/reference/ethos-requests.md` and drop the sentence
      describing the interim holds columns; done when each row shows `answered 2026-12-31`,
      its local hold and its exit, and the paragraph above the table is one sentence.
      Met 2026-12-31 (content f798caf9; tables realigned in 9d9cf6f9).
- [x] 1.2 Update `docs/reference/consumers.md`; done when the row reads `v11.5.0`, 2026-12-31
      reply. Met 2026-12-31 (content f798caf9).
- [x] 1.3 Apply the three sentence edits in `docs/governance/decide.md`,
      `docs/governance/charter.md` and `docs/guides/admit-a-runner.md`, and record all of it
      under `Unreleased` in `CHANGELOG.md`; done when each sentence reads once and the entry
      names the Change. Met 2026-12-31 (content f798caf9).

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head. Met 2026-12-31:
      `mise run check` exit 0 on 2a1fe7b7.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
