# Tasks

## 1. Publish the Skill

- [x] 1.1 Add `.agents/skills/README.md`, `activation.toml`, and `data-department-work/SKILL.md`
      and `package.toml`; done when `ethos prove --host --execute --gate skills` passes on the
      committed files.
- [x] 1.2 Declare installed ETHOS's `skills` check in `system/gates.toml` and list it in both proof
      sets; done when the full-proof preview for this Change lists `skills` among its gates.
- [x] 1.3 Write the deltas for guidance-discovery and verification; done when
      `openspec validate add-the-department-work-skill --strict` passes.

## 2. Entries and pages

- [x] 2.1 Make `AGENTS.md` a pointer, and name the Skill and the `skills` check in `README.md`,
      `CONTRIBUTING.md`, `docs/governance/checks-and-ci.md` and `docs/governance/configuration.md`;
      done when the `markdown-links` and `prose` gates pass and no page still says the registry
      declares only the live link check or that the repository ships no package.
- [x] 2.2 Add the Changelog entries under `Unreleased`; done when they name the Skill, the `skills`
      check and the shorter Agent entry.

## 3. Verification

- [x] 3.1 Walk the Skill through with fresh Agents given only its folder: three requests that should
      use it, two that should not, and one in Chinese; done when each result names the edition and
      the section applied, or says why the Skill does not apply, and the record is kept under
      `build/evidence/add-the-department-work-skill/` (the walkthrough of the final text is
      `walkthrough-2.md`).
- [ ] 3.2 Run the fast gates on the final commit; done when all pass.
