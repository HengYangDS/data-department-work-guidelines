## 1. State the cadence and the registers

- [ ] 1.1 State the on-demand cadence in `docs/guides/publish-a-release.md`; done when the
      opening says an edition is cut on the department head's request or a citing project's
      need, with Changes landing on `dev` between editions.
- [ ] 1.2 Update `docs/reference/consumers.md`; done when `architecture-publications` reads
      `v11.4.0` from its 2026-12-31 readback, the `ddwg-film` row is gone, and a sentence below
      the table records why.
- [ ] 1.3 Update `docs/reference/ethos-requests.md`; done when Requests 23 and 24 show sent and
      answered on 2026-12-31 with their exits, and `CHANGELOG.md` records all of it under
      `Unreleased`.

## 2. Check

- [ ] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
