## 1. Move the declaration

- [x] 1.1 Set `[supply] mise_version` in `.config/ci/verification.toml` to `2026.12.7`. Done when the
      file reads that value and no other key changes. Met: `.config/ci/verification.toml:7`; the
      file's diff is that one line.
- [x] 1.2 Regenerate both Forges' CI files through `ethos lane project` (preview, then apply with its
      receipt). Done when `ethos lane project --check --json` reports conforming and the generated
      diff is the single `version:` line. Met: `.github/workflows/ci.yml:33`; the applied patch
      touched that line only, and the generated GitLab file did not change.
- [x] 1.3 Record the move in `CHANGELOG.md` under Changed, naming both releases it crosses. Done when
      the entry names no convention version and its values agree with the declaration 1.1 sets.
      Met: one entry under Changed, naming 2026.12.6 and 2026.12.7 with the dates read from
      `gh api repos/jdx/mise/releases`.

## 2. Check

- [x] 2.1 Run `mise run check` on the commit that holds 1.1 to 1.3. Done when it passes. Met: commit
      `7928fca3`, 2026-12-14 10:27 CST, exit 0; nine gates pass, none failing, no gap.
