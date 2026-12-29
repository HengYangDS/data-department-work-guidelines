## 1. The tracked record

- [x] 1.1 Add `docs/reference/rewrite-map.json` with the attestation's provenance, the 1,326
      pairs and the 60 refs, without the machine paths of `coordinates`; done when the file
      parses, `pairs` has 1,326 entries, 55 refs are tag refs, and no `/Users/` path remains.
      (2026-12-29 on `49cb5900`: the file parses; 1,326 pairs, 60 refs, 55 under `refs/tags/`;
      no `/Users/` path.)
- [x] 1.2 Add `docs/reference/old-projects.json` with the 349 GitHub runs, 8 pull requests,
      301 GitLab pipelines and 7 merge requests read on 2026-12-26; done when the counts hold,
      every run or pipeline carries its result and attempts, and no private peer identity
      appears. (2026-12-29 on `49cb5900`: 349 runs, 8 pull requests, 301 pipelines, 7 merge
      requests; every run carries `attempts`; no private peer identity.)
- [x] 1.3 Add `docs/reference/rewrite-map.md` and `docs/reference/README.md`, link the
      reference from `docs/README.md`, and record the recreated tags' CI reading (GitHub runs on
      a `v*` branch 0; GitLab pipelines 8, tag pipelines 0; 2026-12-29); done when the page
      states the fields, source and boundary, and the links resolve. (2026-12-29 on
      `49cb5900`: the page and index exist, `docs/README.md` links the page, and the
      repository check resolved the links; the tag CI reading is recorded.)
- [x] 1.4 Add the `Unreleased` Changelog entry that records the applied rewrite and the map and
      list; done when the entry exists under `Unreleased`. (2026-12-29 on `49cb5900`: the
      `### Added` entry sits under `## [Unreleased]`.)
- [x] 1.5 Verify live citations: every tracked token that prefixes a replaced id is a key of
      `pairs` or a tag in `refs`; done when the scan reports no other replaced id.
      (2026-12-29 on `49cb5900`: 76 tracked files scanned; no token prefixes a replaced id.)
- [x] 1.6 Check the repository; done when `mise run check` and `ethos prove --readiness --execute`
      pass on the lane head. (2026-12-29 on lane head `49cb5900`: `mise run check` exited 0
      with five pass verdicts and no block; the readiness run passed with no gaps.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
