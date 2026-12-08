## 1. Correct the example

- [x] 1.1 Add `--probe-remote` to the proposal-ref example at `CONTRIBUTING.md:106`. Done when that
      line reads it and `ethos publish --help` lists the flag. Met: `CONTRIBUTING.md:106`; the same
      page's retirement and release examples already carried it.
- [x] 1.2 Record the correction in `CHANGELOG.md` under Fixed. Done when the entry names no
      convention version and no Forge. Met: the `Unreleased` → `Fixed` entry.

## 2. Check and prove

- [x] 2.1 Run `mise run check` on the commit that holds 1.1 and 1.2. Done when it passes. Met:
      commit `4a41b6bd`, 2026-12-08 12:50 CST, exit 0.
- [x] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition. Met: commit `4a41b6bd`, 2026-12-08 13:01 CST, nine gates.
