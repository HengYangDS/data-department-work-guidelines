# Tasks

## 1. State the rule

- [x] 1.1 Add the width clause to step 4 of "Make a change" in `CONTRIBUTING.md`, after the clause
      that keeps quoted originals and literals. Done when the step states that the repository's own
      text is wrapped within the width `.editorconfig` declares, that a line whose only long part is
      one literal, such as a URL, a literal command or a value, keeps its width, and that so does a
      table row (design D1–D5).
      Met in `3e08fc3f`: lines 48–51 of `CONTRIBUTING.md`; `prose`, `markdown-lint` and
      `markdown-links` passing on the working files before the commit.
- [x] 1.2 Record the change under `Unreleased` in `CHANGELOG.md`, above `### Fixed` as the 11.0.0
      section orders the groups. Done when one entry names the step the clause joins, the carve-out
      it states, and `.editorconfig` as the width's owner.
      Met in `3e08fc3f`: one `Added` entry at lines 17–23; `ethos lane format --check` passing.

## 2. Verify

- [x] 2.1 Have the change reviewed by a reader who has not seen it. Done when every finding is
      answered in the text or in this Change's design.
      Met: one review of the working change, one Important, four Minor and three Nit findings, all
      accepted and answered in `3e08fc3f` or in design D1 and D4 (`review.md` in the evidence
      folder).
- [x] 2.2 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names.
      Met at `3e08fc3f`: ticket 1, released 2026-12-12 07:16:08 CST, exit 0, `passing_count` 9,
      `failing` empty (ticket 1 in `host-ticket-lines.md`).
- [x] 2.3 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change state-the-width-carve-out --expect-head OID --json`
      reports `proven`.
      Met at `9ea169e8`: ticket 2, released 2026-12-12 07:21:04 CST, exit 0, `pass proven`,
      `gate_count` 9, Attestation `6109b43e…` (ticket 2 in `host-ticket-lines.md`).
