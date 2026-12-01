# Tasks

## 1. Specifications

- [x] 1.1 Write the five delta specifications from the design's map (D2); `openspec validate
      reduce-the-specifications --strict` passes, and the three remaining specifications would hold
      eleven requirements (`openspec show reduce-the-specifications --json --deltas-only`).
- [x] 1.2 Name every branch, tag pattern and runner label in the delta specifications by its role;
      `git grep -w` finds none of `dev`, `main` and `macos-latest` in them.

## 2. Maintainer text and links

- [x] 2.1 In `CONTRIBUTING.md`, write the release commands with the branches that
      `.config/ci/verification.toml` declares instead of `dev` and `main`, and add each maintainer step
      that design D2 moves there; `CONTRIBUTING.md`, `AGENTS.md`, `docs/decisions/README.md` and
      `openspec/config.yaml` hold at most 300 lines together (`wc -l`).
- [x] 2.2 Point the links from `CONTRIBUTING.md`, DR-0004, DR-0006 and the Changelog's `Unreleased`
      section at the remaining specifications and DR-0004's current owner at `openspec/config.yaml`, and drop the
      runner label from the comment in `.config/ci/verification.toml`; `git grep` finds no link to
      `openspec/specs/quality/` or `openspec/specs/repository-governance/` outside archived Changes
      and released Changelog sections.
- [x] 2.3 Add a Changelog entry under `Unreleased` that names the three specifications that remain and
      where the others went.

## 3. Verify

- [x] 3.1 `mise run check` passes on the lane.
- [x] 3.2 An independent review compares the delta specifications and the design's map with the five
      specifications at `ddf7c322`, and its findings are answered in code or in the design.
