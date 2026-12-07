## 1. Move the declaration

- [ ] 1.1 Set `[supply] mise_version` in `.config/ci/verification.toml` to `2026.12.4`. Done when the
      file reads that value and no other key changes.
- [ ] 1.2 Regenerate both Forges' CI files through `ethos lane project` (preview, then apply with its
      receipt). Done when `ethos lane project --check --json` reports conforming and the generated
      diff is the single `version:` line.
- [ ] 1.3 Record the change in `CHANGELOG.md` under Changed, naming the version, the 24-hour cooldown
      and `skip_specs`. Done when the entry names no convention version.

## 2. Check and prove

- [ ] 2.1 Run `mise run check` on the commit that holds 1.1 to 1.3. Done when it passes.
- [ ] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition.

## 3. Deliver and close

- [ ] 3.1 Land and publish the proved commit, the proposal ref first. Done when both peers read
      `passed` at the head.
- [ ] 3.2 Retire the proposal ref, archive the Change, prove and land the archive commit, publish it,
      retire its proposal ref, and retire the lane. Done when both Forges read only `dev` and `main`
      and `ethos status` reads pass.
