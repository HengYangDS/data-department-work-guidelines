# Proposal

## Why

`.editorconfig` declares `max_line_length = 100` for every file, and the repository's own text is
wrapped by hand to that width or narrower. At `d7b9affa`, 45 lines outside fences, tables,
`openspec/changes/archive/` and released Changelog sections exceed it: 11 in generated files, 3 in
the quoted MIT license and 31 in the repository's own text. Fifteen of those 31 are prose, comments
and one TOML array: nine in the `Unreleased` section of `CHANGELOG.md`, two in `CONTRIBUTING.md`
(lines 42 and 97), one in `docs/README.md`, one in the department work Skill's `SKILL.md` (line 33),
one comment in `.config/ci/verification.toml` and the `run` array of the `check` task in
`.config/mise/config.toml`. Most are a sentence appended to a paragraph that was not wrapped again,
such as step 2 of "Make a change" (`CONTRIBUTING.md` at `d7b9affa`, line 42). No gate catches them:
installed ETHOS 0.2.0-beta.12 runs Prettier with `--prose-wrap preserve`
(`adapters/gates/formatting.py`, lines 195 to 197) and its shipped markdownlint policy leaves the
line-length rule off.

The other sixteen hold one long literal or value: a URL (12: nine reference definitions and three
tool downloads with their checksums), a literal command (2, in "Publish a release"), or a
description string (2: the `check` task's and the Skill's front-matter description).

## What Changes

- The fifteen are wrapped again without changing a word or a value: each paragraph or list item that
  holds one is wrapped at 100 columns, or at the narrower width its page already uses; the comment
  becomes two comment lines; the `run` array of the `check` task puts each command on its own line.
  The two description strings keep their width (design D2).
- The Skill's `package.toml` takes the digest of the edited `SKILL.md`.
- The Changelog records it under `Unreleased`.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. `skip_specs` is set. Searched `openspec/specs` on 2026-12-03 for width, wrap, column and
format: no requirement governs line width, and apart from the new Changelog entry the change alters
no text a reader sees rendered.

## Duties

- **Altered:** none.

## Impact

- `CHANGELOG.md`, `CONTRIBUTING.md`, `docs/README.md`,
  `.agents/skills/data-department-work/SKILL.md` and its `package.toml`,
  `.config/ci/verification.toml`, `.config/mise/config.toml`.
- Kept as they are, for the reasons in design D2: released Changelog sections; generated
  `.gitlab-ci.yml`, `.github/workflows/ci.yml` and `.config/mise/mise.lock`; `LICENSE`; the lines
  whose only long part is one URL or one literal command; the `check` task's `description`; and the
  Skill's front-matter `description`.
