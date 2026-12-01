# Tasks

## 1. One maintainer entry

- [ ] 1.1 Rewrite `CONTRIBUTING.md` from the design's map: every procedure and contributor command
      of the retiring pages and of the current guide is in it or named as dropped in the design,
      and its length is within 150 lines or recorded as decision D6 of the design.
- [ ] 1.2 Add to `CONTRIBUTING.md` the lines that write each artifact from `openspec instructions`,
      read the release steps afresh for each release, and limit a commit message to what its diff
      and cited sources show; each is one line or less in the guide.
- [ ] 1.3 Extend the shared context in `openspec/config.yaml` to a moved or restated rule;
      `openspec instructions proposal` prints the new sentence.

## 2. Retire the separate pages

- [ ] 2.1 Move each statement that the design gives a new owner other than Contributing into that
      owner; the design's map has no statement without an owner or a reason to leave.
- [ ] 2.2 Remove `docs/governance/README.md`, `change-and-release.md`, `checks-and-ci.md`,
      `configuration.md`, `openspec/README.md` and `openspec/specs/README.md`; `git grep` finds no
      link to them outside archived Changes and released Changelog sections.
- [ ] 2.3 Point the task map, `docs/deliver.md`, `docs/evolve.md`, the decision register, DR-0004
      and the Changelog's `Unreleased` at the new owners, and write each retired path in a released
      Changelog section as code; `mise run check` finds no broken link.
- [ ] 2.4 Add a Changelog entry that lists each retired path and where its content went.

## 3. Verify

- [ ] 3.1 `mise run check` passes on the lane, and the maintainer files that remain of the ten
      the proposal names hold at most 300 lines together (`wc -l`).
- [ ] 3.2 An independent review walks change, proof and release from `CONTRIBUTING.md` alone and
      reaches each step; its findings are answered in source or in this design.
