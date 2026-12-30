## 1. Move the topics

- [ ] 1.1 Move the eight policy topics into `docs/governance/`, add `docs/governance/README.md`,
      and update `.ethos/profile.toml`, every in-tree link, the `dr-0001` front matter and links,
      `CHANGELOG.md` relative links, and the topics' outbound links. Done when the old paths are
      gone and `mise run check` passes.
- [ ] 1.2 Rewrite the publication scenario "A section moves" in the Change's spec delta, add the
      `normative_sources` line to `CONTRIBUTING.md`, add the route-walk review to
      `docs/guides/review-and-improve.md`, and record the Changelog entry. Done when the delta
      validates and the Changelog lists the moved paths.

## 2. Check

- [ ] 2.1 Run `mise run check` on the lane head and `ethos prove --readiness --execute` on the
      evidence head. Done when both pass.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
