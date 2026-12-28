## Why

The repository writes new text in English (`CONTRIBUTING.md`), but two decision records — DR-0003
and DR-0011, both dated 2026-07-12 and no longer governing — and their rows in the decision index
still hold Chinese, and two tables still use a Chinese column heading. The repository owner asked on
2026-12-28 for the remaining Chinese to be translated into English, keeping only the places where
Chinese must remain, and for those places to be listed.

## What Changes

- Translate `docs/decisions/dr-0003-local-rollout-readiness.md` and
  `docs/decisions/dr-0011-repository-governance-adoption.md` into English, with the titles the index
  already names: Local Rollout Readiness and ETHOS Adoption.
- Rewrite the DR-0003 and DR-0011 rows of `docs/decisions/README.md` to those English titles.
- Rename the `中文` column heading to `Chinese` in `docs/data.md` and `docs/grow.md`.
- Add one `Unreleased` Changelog entry that records the translation and names the Chinese that
  stays.
- Keep, and list in that entry, the Chinese that must remain: the quoted original terms 信、达、雅,
  译例言 and 尔雅 in `docs/communicate.md`; the department's Chinese function, grade-band, grade
  and tier names in `docs/data.md` and `docs/grow.md`, and their mention in `CHANGELOG.md`; the
  department head's quoted words 「把 12.5 也升上去」 in `CHANGELOG.md`; and the 17 archived OpenSpec
  Change files under `openspec/changes/archive/`, which are the historical record.

**BREAKING**: none. No requirement, gate or profile section changes.

Out of scope: the archived OpenSpec Changes, and the Chinese names, terms and quotes listed above.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The three specifications (`guidance-discovery`, `publication`, `verification`) state no
requirement about the language of a decision record or a table; `.openspec.yaml` sets
`skip_specs: true`.

## Impact

`docs/decisions/dr-0003-local-rollout-readiness.md`,
`docs/decisions/dr-0011-repository-governance-adoption.md`, `docs/decisions/README.md`,
`docs/data.md`, `docs/grow.md`, `CHANGELOG.md`.
