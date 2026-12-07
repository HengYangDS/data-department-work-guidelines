Every command here is light.

## 1. The preamble

- [x] 1.1 In `CHANGELOG.md`, replace "This file follows … and editions follow …" with the sentence
      ETHOS declares, keeping the opening sentence, the two following sentences and the links
      (design decisions 1 and 2). Done when the ETHOS 0.2.0-beta.14 checker
      `ethos.repository.release.changelog.preamble_errors` reads this file without an error.
- [x] 1.2 Confirm no released entry changed: the diff shows changes above the first entry heading
      only (design decision 3).

## 2. Check

- [x] 2.1 Run the repository's check `mise run check` on the lane's head, under a host ticket when
      it keeps more than two cores busy, and record the result here. Done when it passes.

Result, 8 December 2026: `mise run check` passes on head `4c54aee`; `ethos lane format --check` and `ethos lane project --check` report `pass` (exit 0), and `ethos prove --host --execute` reports `pass` with all nine gates passing. The checker of 0.2.0-beta.14 reads `CHANGELOG.md` without an error.
