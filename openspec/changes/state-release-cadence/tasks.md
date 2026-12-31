## 1. State the cadence and the registers

- [x] 1.1 State the on-demand cadence in `docs/guides/publish-a-release.md`; done when the
      opening says an edition is cut on the department head's request or a citing project's
      need, with Changes landing on `dev` between editions. Met 2026-12-31 (content 8b8f9c02).
- [x] 1.2 Update `docs/reference/consumers.md`; done when `architecture-publications` reads
      `v11.4.0` from its 2026-12-31 readback, the `ddwg-film` row is gone, and a sentence below
      the table records why. Met 2026-12-31 (content 8b8f9c02).
- [x] 1.3 Update `docs/reference/ethos-requests.md`; done when Requests 23 and 24 show sent and
      answered on 2026-12-31 with their exits, and `CHANGELOG.md` records all of it under
      `Unreleased`. Met 2026-12-31 (content 8b8f9c02).

## 2. Check

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head. Met 2026-12-31:
      `mise run check` exit 0 on the evidence head; readiness passes on this head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
