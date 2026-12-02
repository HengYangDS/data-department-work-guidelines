# Design

## Context

The proposal counts the lines and says why no gate holds the width.

## Goals / Non-Goals

**Goals:** the repository's own text within the declared width, with every word and every value
unchanged apart from the new Changelog entry and the Skill's digest in its `package.toml`, and every
rendered result unchanged apart from that entry.

**Non-Goals:** a gate for the width. Installed ETHOS lets Prettier preserve the author's wrapping
and keeps markdownlint's line-length rule off for every repository it governs; a DDWG-only lint
rule would refuse layouts its formatter accepts. Whether the fleet should hold a width is ETHOS's
question, not this repository's.

## Decisions

### D1. What is wrapped again

A whole paragraph or list item is wrapped again when one of its lines is too wide, so that no line
of it is left short for no reason. Code spans and links stay on one line, and a list item keeps its
indentation. A page wrapped narrower than 100 columns keeps its own width: `docs/README.md` and the
Skill's `SKILL.md` are wrapped at 80. A TOML array may put one element on a line; the `run` array
of the `check` task does, which `ethos lane format --check` accepts and `mise tasks info check`
reads as the same three commands. Editing `SKILL.md` changes its digest, so `package.toml` takes
the one the `skills` gate reports (Contributing, "Make a change", step 4).

### D2. What stays

- Released Changelog sections: historical text stays as published (Contributing, "Make a change",
  step 4).
- Generated files, whose layout their producer owns: `.gitlab-ci.yml` and
  `.github/workflows/ci.yml`, which installed ETHOS generates from `.config/ci/verification.toml`,
  and `mise run check` refuses drift from it; and `.config/mise/mise.lock`, written by `mise lock`.
- `LICENSE`: the standard MIT text, a quoted original (step 4).
- A line whose only long part is one literal command, such as the `ethos publish` and
  `glab release create` commands of "Publish a release", or one URL, such as a reference definition
  or a tool download with its checksum: splitting the literal would change what a reader copies.
- The `description` of the `check` task in `.config/mise/config.toml`, four columns over. Any split
  needs a multi-line string, which reads worse than the overrun.
- The Skill's front-matter `description`: its consumers read it as one value; a change of form for
  layout alone is not worth the risk to a consumer.

## Risks / Trade-offs

- None for readers: apart from the new Changelog entry, rendered Markdown is unchanged, and so is
  every value apart from the Skill's digest. Someone who rebases onto these paragraphs meets a
  conflict; the author of the one concurrent Change that may edit the Changelog was told which lines
  this change edits.
