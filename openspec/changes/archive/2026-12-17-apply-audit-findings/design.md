# Design: apply-audit-findings

## Context

A read-only audit of the repository on 2026-12-15 found four defects a reader meets directly and
one comment that states a rule the repository does not hold. See the proposal for each. This
Change corrects all five in one commit because each is a small edit to a different file and none
depends on another.

## Goals / Non-Goals

- Goals: a contributor can tell the two causes of a refused push apart, no tracked file states a
  path or a count that does not hold, and the task map stops restating a rule another page owns.
- Non-Goals: no change to `.editorconfig`, `.gitattributes`, any guideline topic page, any
  specification requirement, or the release-age setting itself. The audit also considered adding
  Office binary types to `.gitattributes` and `trim_trailing_whitespace` to `.editorconfig` and
  left both out: the repository tracks no binary file, and in Markdown a trailing space is a hard
  line break, so stripping it would change meaning.

## Decisions

- `CONTRIBUTING.md` states the signature cause next to the check cause rather than adding a
  section, because both are the same `GH006` status at the same step, and a reader who meets one
  needs the other. It names `verification.reason = no_user` because that is the value observed
  here, and it says no run of any ref clears it, because a run tests a commit and cannot give it an
  identity.
- `.gitignore` loses the line and the comment's second clause. `build/` is generated output; the
  `.DS_Store` line keeps its own comment, since Finder metadata is a different reason.
- `CHANGELOG.md`'s released 11.1.0 section stays byte-identical to the tag: published history is
  not rewritten, as [DR-0006](../../../../docs/decisions/dr-0006-decided-history-rewrite.md) and the
  publication specification hold, and the 9.0.0 note that corrected 8.0.0 in a new section is the
  precedent. The correction is written under `Unreleased`, naming the 11.1.0 note it corrects and
  replacing the count with "every tracked file", which no commit can falsify.
- `docs/README.md` keeps the link and the purpose and drops the clauses. The map's job is to route
  a reader to the section that owns the rule; growing a summary of it here is how the two drift.
- `.config/mise/config.toml` loses the comment and keeps `minimum_release_age`. The exemption the
  department head's instruction of 2026-11-18 gives his own tools would be written as an entry in
  `minimum_release_age_excludes`, and that entry is not added: whether this Mise release applies an
  age to a tool declared by URL and checksum is unproved, and a setting Mise ignores would read as
  an exemption that is in force. The ask to verify it belongs with the next release adoption.

## Risks / Trade-offs

- The `CONTRIBUTING.md` sentence names the tool that repairs identity. That tool, as installed
  here, refuses an empty expected email, so a reader who follows the sentence today reaches a
  refusal that belongs to the release and not to the rule. The sentence states what clears the
  cause, not what one release accepts.
- Dropping the task map's clauses removes words a reader may have relied on. The link to
  [Assess Fairly](../../../../docs/grow.md#assess-fairly) sits in the same line and carries the whole rule,
  including the clause the map had dropped.

## Migration Plan

None. Every edit is a correction in place, except the Changelog correction, which is a new
entry under `Unreleased`. No reader, link or generated file depends on the removed text, and the
repository's own check proves the result on the committed head.
