# Tasks

## 1. Add the example

- [ ] 1.1 Name an instance of the carve-out in step 4 of "Make a change" in `CONTRIBUTING.md`,
      after the clause that states it. Done when the step points at the release commands under
      "Publish a release", says it runs past the width, and says why splitting it breaks a command
      a reader copies.
- [ ] 1.2 Record the change under `Unreleased` in `CHANGELOG.md`, above `### Fixed` as the 11.0.0
      section orders the groups. Done when one entry names the sentence it extends.

## 2. Verify

- [ ] 2.1 Have the change reviewed by a reader who has not seen it. Done when every finding is
      answered in the text or in this Change's design.
- [ ] 2.2 Run the repository's check on the lane head. Done when `mise run check` passes on the
      commit it names.
- [ ] 2.3 Run the full proof of this Change on the lane head. Done when
      `ethos prove --execute --full --change state-the-width-example --expect-head OID --json`
      reports `proven`.
