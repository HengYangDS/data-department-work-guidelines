## 1. The rewrite requirement and its records

- [ ] 1.1 Replace the publication requirement "Published history changes only by the recorded
      decision" in the Change's delta with "Published history changes only by a recorded
      exception" (REMOVED and ADDED), update the breadcrumb in "An edition is released on a
      Forge by that Forge's own evidence", rename the references in the release guide and
      `SECURITY.md`, and add DR-0014; done when the new requirement keeps three scenarios and
      names the decision records, `docs/decisions/README.md` lists DR-0014, and DR-0006 names it
      in `updated_by` and at the replaced sentence.
- [ ] 1.2 Shorten the charter's "From Principle to Action" to the three-layer shape and a route to
      the task map; done when the section names no topic and links the task map.
- [ ] 1.3 Move the landing procedure from "Prove and land" in CONTRIBUTING to
      `docs/guides/land-and-publish.md`, leave the route and two invariants in CONTRIBUTING, and
      list the guide in `docs/guides/README.md`; done when the guide holds the procedure, the
      section keeps its anchor, and the index lists it.
- [ ] 1.4 Fix the decision-record form link in `docs/decisions/README.md` to ETHOS v0.3.0-beta.3,
      fix the `Unreleased` translation sentence that names the archived OpenSpec Changes, and
      add this Change's `Unreleased` Changelog entry; done when both read true and the entry
      exists.
- [ ] 1.5 Check the repository; done when `mise run check` and `ethos prove --readiness --execute`
      pass on the lane head.

Workflow follow-up, not tasks: archive, one full proof of the archive head, landing on `dev`,
publication to the forges, and the Lane's retirement.
