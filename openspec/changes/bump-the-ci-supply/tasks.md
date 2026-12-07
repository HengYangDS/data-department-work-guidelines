## 1. Move the declaration

- [x] 1.1 Set `[supply] mise_version` in `.config/ci/verification.toml` to `2026.12.4`. Done when the
      file reads that value and no other key changes. Met: `.config/ci/verification.toml:7`.
- [x] 1.2 Regenerate both Forges' CI files through `ethos lane project` (preview, then apply with its
      receipt). Done when `ethos lane project --check --json` reports conforming and the generated
      diff is the single `version:` line. Met: `.github/workflows/ci.yml:33`; `.gitlab-ci.yml`
      regenerated unchanged.
- [x] 1.3 Record the change in `CHANGELOG.md` under Changed, naming the version, the 24-hour cooldown
      and `skip_specs`. Done when the entry names no convention version. Met: the `Unreleased` →
      `Changed` entry.

## 2. Check and prove

- [x] 2.1 Run `mise run check` on the commit that holds 1.1 to 1.3. Done when it passes. Met:
      commit `8ef19f9d`, 2026-12-08 06:49 CST, exit 0.
- [x] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition. Met: commit `8ef19f9d`, 2026-12-08 06:59 CST, nine gates.
