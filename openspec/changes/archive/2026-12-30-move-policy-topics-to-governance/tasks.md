## 1. Move the topics

- [x] 1.1 Move the eight policy topics into `docs/governance/`, add `docs/governance/README.md`,
      and update `.ethos/profile.toml`, every in-tree link, the `dr-0001` front matter and links,
      `CHANGELOG.md` relative links, and the topics' outbound links. Done when the old paths are
      gone and `mise run check` passes.
      Met 2026-12-30: `665d8238` moves the eight files, adds the README, updates 38 routes in the task
      map, 93 Changelog links and the other inbound links; `mise run check` passed on it and no
      old path remains outside the archive.
- [x] 1.2 Rewrite the publication scenario "A section moves" in the Change's spec delta, add the
      `normative_sources` line to `CONTRIBUTING.md`, add the route-walk review to
      `docs/guides/review-and-improve.md`, and record the Changelog entry. Done when the delta
      validates and the Changelog lists the moved paths.
      Met 2026-12-30: same commit; `openspec validate --strict` passed and the Changelog entry
      names the move.

## 2. Check

- [x] 2.1 Run `mise run check` on the lane head and `ethos prove --readiness --execute` on the
      evidence head. Done when both pass.
      Met 2026-12-30: `mise run check` exit 0 on `665d8238`; the readiness run is on the evidence head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
