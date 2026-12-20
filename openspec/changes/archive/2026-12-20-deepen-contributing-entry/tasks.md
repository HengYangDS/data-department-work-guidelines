# Tasks: deepen-contributing-entry

## 1. Move the release procedures to the guides role home

- [x] 1.1 Add `docs/guides/publish-a-release.md`, `docs/guides/retire-superseded-downloads.md`
      and `docs/guides/README.md`, and replace each moved section in `CONTRIBUTING.md` with its
      heading and one line to the new page. Met when the two guide pages hold the moved text
      with its relative links resolved, the index declares `role: index` and routes to both
      pages, and each old heading's anchor still resolves in `CONTRIBUTING.md`. Met
      2026-12-20: the three pages and the pointer sections are in `b6e72ea6`; the index links
      both pages.
- [x] 1.2 Point `docs/decisions/dr-0008-release-before-the-rewrite.md`'s `current_owner` at
      `../guides/publish-a-release.md`. Met when the relation resolves to the new page and the
      record's body is unchanged. Met 2026-12-20: `b6e72ea6` changes the one front-matter line.

## 2. Keep one owner for the gate registry and the check command

- [x] 2.1 In `CONTRIBUTING.md`'s Check section, keep `mise run check` as the one command, point
      to `system/gates.toml` for the gates and proof sets, move the `ACCEPTED` and `RELEASE`
      definitions to the release guide, and add the registry's expiry check to the step for a
      moved ETHOS release. Met when the section lists no other routine command, names the
      one-gate `external-links` command only in the release-move sentence, names no proof-set
      member, and the guide defines the two placeholders its commands use. Met 2026-12-20:
      `b6e72ea6` and `71123584`; the guide defines `ACCEPTED` and `RELEASE`.
- [x] 2.2 In `.ethos/profile.toml`, replace the proof-set sentence in the comment with a
      pointer to `system/gates.toml`. Met when the comment names the registry and lists no
      gate or proof-set member. Met 2026-12-20: `b6e72ea6`.

## 3. Record the change

- [x] 3.1 Record the moved anchors and the other edits under `Unreleased > Changed` in
      `CHANGELOG.md`, update the Changelog preamble's release link to the new page, and point
      Make a change step 4's link at the release guide. Met when the entry names both moved
      anchors, the preamble's release link and step 4's link point at the new page, and no
      other line of the preamble changes. Met 2026-12-20: `b6e72ea6`.

## 4. Review and check

- [x] 4.1 Review the Change independently, read-only, and answer every finding in the Change or
      in `design.md`. Met when the findings and their answers are recorded with the reviewer's
      report in `build/evidence/deepen-contributing-entry/review-1.md`. Met 2026-12-20: a fresh
      read-only reviewer of `b6e72ea6` reported three should-fix and six nits; each is answered
      in `71123584`, recorded in `review-1.md`.
- [x] 4.2 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing, with its output kept in
      `build/evidence/deepen-contributing-entry/`. Met 2026-12-20: on `71123584`, exit 0,
      format `passed` with `changed_count` 0, project `conforming`, host proof `observed`
      (`build/evidence/deepen-contributing-entry/check-head-71123584.out`).

Workflow follow-up, not tasks: the archive, one full proof of the archive head
(`ethos prove --execute --full --change deepen-contributing-entry --expect-head OID --json`) as
the landing precondition, landing on `dev`, and the Lane's retirement.
