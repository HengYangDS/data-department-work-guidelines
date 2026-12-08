## 1. Move the declaration

- [ ] 1.1 Set `[supply] mise_version` in `.config/ci/verification.toml` to `2026.12.5`. Done when the
      file reads that value and no other key changes.
- [ ] 1.2 Regenerate both Forges' CI files through `ethos lane project` (preview, then apply with its
      receipt). Done when `ethos lane project --check --json` reports conforming and the generated
      diff is the single `version:` line.
- [ ] 1.3 Record the move in `CHANGELOG.md` under Changed, naming the cooldown and the exception, and
      correct this morning's sentence that says when 12.5 becomes eligible. Done when the entry names
      no convention version and the two statements agree.

## 2. Check and prove

- [ ] 2.1 Run `mise run check` on the commit that holds 1.1 to 1.3. Done when it passes.
- [ ] 2.2 Prove that commit with the full proof. Done when the verdict is `pass` with the same gate
      set as the previous edition.
