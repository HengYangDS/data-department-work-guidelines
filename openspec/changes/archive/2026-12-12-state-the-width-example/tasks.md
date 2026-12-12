# Tasks

## 1. Add the example

- [x] 1.1 Name an instance of the carve-out in step 4 of "Make a change" in `CONTRIBUTING.md`,
      after the clause that states it. Done when the step points at the `ethos publish` command
      under "Publish a release", says it runs past the width, and says why splitting it breaks a
      command a reader copies.
      Met in `64c0e3a1`: `CONTRIBUTING.md` lines 51–52; `prose`, `markdown-lint` and
      `markdown-links` passing on the working files before the commit.
- [x] 1.2 Record the change under `Unreleased` in `CHANGELOG.md`, above `### Fixed` as the 11.0.0
      section orders the groups. Done when one entry names the sentence it extends.
      Met in `64c0e3a1`: the `Added` entry states the rule and its instance in one bullet;
      `ethos lane format --check` passing.

## 2. Verify

- [x] 2.1 Have the change reviewed by a reader who has not seen it. Done when every finding is
      answered in the text or in this Change's design.
      Met: one review, one Important, two Minor and three Nit findings, all answered in `64c0e3a1`
      or in this Change's design (`review.md` in the evidence folder).
- [x] 2.2 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names.
      Met at `64c0e3a1`: ticket 1, released 2026-12-12 12:12:40 CST, exit 0, `passing_count` 9
      (ticket 1 in `host-ticket-lines.md`).
- [x] 2.3 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change state-the-width-example --expect-head OID --json`
      reports `proven`.
      Met at `d8b5f712`: ticket 2, exit 0, `pass proven`, `gate_count` 9, Attestation `6ad28cfd…`
      (ticket 2 in `host-ticket-lines.md`).
