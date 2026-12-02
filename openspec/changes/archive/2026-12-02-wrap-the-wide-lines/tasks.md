# Tasks

## 1. Wrap again

- [x] 1.1 Wrap again the `Unreleased` entries of `CHANGELOG.md` that hold a line wider than 100
      columns (design D1)
- [x] 1.2 Wrap again the paragraphs and list items of `CONTRIBUTING.md`, `docs/README.md` and the
      Skill's `SKILL.md` that hold such a line, except a line whose only long part is one literal
      (D1, D2)
- [x] 1.3 Split the wide comment of `.config/ci/verification.toml` and the `run` array of the
      `check` task (D1, D2)
- [x] 1.4 Copy the digest that the `skills` gate reports into the Skill's `package.toml` (D1)

## 2. Verify

- [x] 2.1 Add an entry under `Unreleased`; no other word changes: the text of each edited file, with
      whitespace collapsed, equals the base apart from that entry and the Skill's digest in
      `package.toml`
- [x] 2.2 `mise run check` and `openspec validate wrap-the-wide-lines --strict` pass on the lane
