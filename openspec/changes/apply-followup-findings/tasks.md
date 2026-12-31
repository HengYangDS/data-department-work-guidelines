## 1. State the holds and the release step

- [ ] 1.1 Add the `Interim holds without a request` table to `docs/reference/ethos-requests.md`;
      done when it names the spelling increment and the `skills` gate with their files, exits
      and check moments.
- [ ] 1.2 Point `.config/checks/vale/vale.ini`, `system/gates.toml` and `CONTRIBUTING.md` to
      that table; done when none of them restates the exit condition and `CONTRIBUTING.md`
      counts four actions for an ETHOS release move, the first running `ethos status --json`.
- [ ] 1.3 State the evidence line in `docs/guides/land-and-publish.md`; done when the Prove
      and land section says how long evidence stays and where what outlasts it goes.

## 2. Cite guide steps by anchor

- [ ] 2.1 Turn the numbered steps of `docs/guides/land-and-publish.md`,
      `docs/guides/admit-a-runner.md` and `docs/guides/retire-superseded-downloads.md` into
      `##` sections, and update `docs/guides/publish-a-release.md` and each opening to link
      by anchor; done when no tracked guide cites a step number of another page.
- [ ] 2.2 Record all of it under `Unreleased` in `CHANGELOG.md`; done when the entry names the
      Change and the reader-visible outcome.

## 3. Check

- [ ] 3.1 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names and `ethos prove --readiness --execute` passes on that head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
