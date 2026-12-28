## 1. The rewrite requirement and its records

- [x] 1.1 Replace the publication requirement "Published history changes only by the recorded
      decision" in the Change's delta with "Published history changes only by a recorded
      exception" (REMOVED and ADDED), update the breadcrumb in "An edition is released on a
      Forge by that Forge's own evidence", rename the references in the release guide and
      `SECURITY.md`, and add DR-0014; done when the new requirement keeps three scenarios and
      names the decision records, `docs/decisions/README.md` lists DR-0014, and DR-0006 names it
      in `updated_by` and at the replaced sentence. (2026-12-28 on `a3a7c1ae`:
      `openspec validate --all --strict --json` valid; DR-0014 added, its index row and the
      DR-0006 mark and `updated_by` entry present; the guide and `SECURITY.md` name the new
      requirement.)
- [x] 1.2 Shorten the charter's "From Principle to Action" to the three-layer shape and a route to
      the task map; done when the section names no topic and links the task map. (2026-12-28 on
      `a3a7c1ae`: the section names the three-layer shape and links `README.md`; it names no
      topic.)
- [x] 1.3 Move the landing procedure from "Prove and land" in CONTRIBUTING to
      `docs/guides/land-and-publish.md`, leave the route and two invariants in CONTRIBUTING, and
      list the guide in `docs/guides/README.md`; done when the guide holds the procedure, the
      section keeps its anchor, and the index lists it. (2026-12-28 on `a3a7c1ae`: the guide
      holds the procedure with links relative to `docs/guides/`; CONTRIBUTING keeps
      `## Prove and land` with the route and the two invariants; the guides index lists the
      guide.)
- [x] 1.4 Fix the decision-record form link in `docs/decisions/README.md` to ETHOS v0.3.0-beta.3,
      fix the `Unreleased` translation sentence that names the archived OpenSpec Changes, and
      add this Change's `Unreleased` Changelog entry; done when both read true and the entry
      exists. (2026-12-28 on `a3a7c1ae`: the link names v0.3.0-beta.3; the translation sentence
      ends at the quoted words; the `Unreleased` `Changed` entry opens the section.)
- [x] 1.5 Check the repository; done when `mise run check` and `ethos prove --readiness --execute`
      pass on the lane head. (2026-12-28 on lane head `a3a7c1ae`: `mise run check` passed — lane
      format 55 files with 0 changed, lane project conforming, 9 gates pass; the readiness run
      passed.)

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
