## 1. Correct the entry

- [x] 1.1 Rewrite the sentence about the department head's further instruction in the `Unreleased` →
      Changed entry for Mise 2026.12.5, so the time is the bound the two clock reads support and the
      release's age at the decision is given. Done when neither figure is stated without a source the
      entry or the proposal beside it holds. Met: commit `bd0cb4af`, `CHANGELOG.md` under Changed,
      "between 14:38 and 14:42" from the reads of 14:38:19 and 14:42:31, "about 19 hours" from the
      release stamp `2026-12-07T11:23:31Z` against the read of 14:42.

## 2. Check and prove

- [x] 2.1 Run `mise run check` on the commit that holds 1.1. Done when it passes. Met: commit
      `bd0cb4af`, 2026-12-08 17:32:46 CST, exit 0.
- [x] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition. Met: commit `bd0cb4af`, 2026-12-08 17:36:31 CST, nine gates.
