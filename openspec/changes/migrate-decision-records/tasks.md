# Tasks

## 1. Bring the records to the form

- [ ] 1.1 Give the five records the form's front matter and titles, and name who decided where the
      record says it; done when `docs-registry` passes and each record's keys, order and title
      match the form.
- [ ] 1.2 Add DR-0005's current rule to `openspec/config.yaml`; done when the `openspec` and
      `config-quality` gates pass.
- [ ] 1.3 Rewrite `docs/decisions/README.md` in the form, with rows 1 to 7, and repoint the link in
      `docs/governance/checks-and-ci.md`; done when `markdown-links` passes and the index holds no
      rule text.
- [ ] 1.4 Add the Changelog entry under `Unreleased`; done when it names the records, the index and
      the moved rule.
- [ ] 1.5 Ask the repository owner who decided DR-0001 and DR-0004; done when the answer is written
      into each record's Evidence and Revisit, or the owner says it is not known.

## 2. Verification

- [ ] 2.1 Run the nine gates of the full proof one by one on the final commit (`skills`,
      `source-format`, `markdown-lint`, `prose`, `openspec`, `markdown-links`, `docs-registry`,
      `schemas`, `config-quality`); done when all pass.
