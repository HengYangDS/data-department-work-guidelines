## Context

`CONTRIBUTING.md` asks new text to be written in English and keeps quoted originals, historical
text and literals. A check of the tracked files on 2026-12-28 found Chinese in 25 files: DR-0003
and DR-0011, their two rows in `docs/decisions/README.md`, the `中文` column headings of
`docs/data.md` and `docs/grow.md`, the 信、达、雅 definition in `docs/communicate.md`, the
department's Chinese names and the Changelog lines quoting them, and 17 archived OpenSpec Change
files. The repository owner asked on 2026-12-28 to translate the Chinese into English, keep only
where Chinese must remain, and list those places.

## Goals / Non-Goals

**Goals:**

- Every decision record and the decision index are in English.
- Only the Chinese that must remain stays: quoted originals and the department's own names.
- The kept Chinese places are listed once, in the Changelog entry.

**Non-Goals:**

- Changing a decision's substance, status, front matter or relations.
- Translating the archived OpenSpec Changes under `openspec/changes/archive/`.
- Changing any gate, profile or specification.

## Decisions

### 1. Translate the two records and their index rows

DR-0003 and DR-0011 are the only decision records with Chinese text. Both are dated 2026-07-12 and
no longer govern; DR-0003 is deprecated and DR-0011 is superseded by DR-0004. Their front matter,
banners, section headings and links stay as they are; the Chinese headings, labels and prose become
English. The English titles come from the index rows, which already carry them: Local Rollout
Readiness and ETHOS Adoption. The index rows take the same titles and keep the notes they carry.

### 2. Keep quoted originals and the department's own names

Chinese stays where translating it would change a quote or a name:

- the terms 信、达、雅, 译例言 and 尔雅 in `docs/communicate.md`, Yan Fu's original Chinese terms from
  1898, with the definition already in English;
- the department's function names in `docs/data.md` and grade-band, grade and tier names in
  `docs/grow.md`, which sit beside their English names;
- the department head's quoted words 「把 12.5 也升上去」 in `CHANGELOG.md`, and the grade names
  where the Changelog names them;
- the archived OpenSpec Changes, which are the historical record of what was decided then.

### 3. Translate the column heading

`中文` is a table label, not a name; it becomes `Chinese` in `docs/data.md` and `docs/grow.md`.

## Risks / Trade-offs

- A translated record no longer matches the blob its `restored_from` relation names; the relation
  stays as provenance and the option is to read the original Chinese at that commit.
- A reader used to the Chinese titles finds the English ones; the index rows and the record
  headings change together.
