# Proposal

## Why

On 2026-12-01 the department head asked that the archived Changes from before December leave the
repository. They are 81 of the 82 archived Changes, 363 of the 418 tracked files and 719,789 of the
1,116,053 tracked bytes at `69c215c4` (counted with `git ls-files` and `wc -c`). Nothing reads them
after archive: ETHOS selects proof by its bindings, not by scanning the archive, and the release
link check leaves them out. Git keeps every byte: 79 of the copies are in the tree of `v10.3.0`, and
the two archived on 2026-11-30 are in commits published on `dev`. ETHOS's registry contract allows a
current-tree copy to retire once canonical specs, proof bindings, incoming links and Git recovery
are checked, and says age alone is not a reason. The governance page asks the same before
completed-Change copies retire; the 2026-10-03 retirement (`c117ab18`) did this for earlier copies.

## What Changes

- Remove the 81 archived Changes dated before 2026-12-01 from `openspec/changes/archive/`. The
  December archive stays.
- DR-0005's evidence section, which pointed to "the archived Change" for the 20 tasks it withdrew,
  links to those `tasks.md` files at the full commit of `v10.3.0`, the last edition that holds
  them, and names the work among them that no later Change took up: the reader-route review of
  tasks 2.40 and 3.5. The design accounts for all 20.
- The Changelog's one mention of an archived Change by name stays: names in the Changelog are
  history, not links.
- A `Removed` entry in the Changelog.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. Searched `openspec/specs` for archive, archived, historical and retire: the matches are
quality's scope of the release link check ("leaves out archived Changes") and of prose and link
checks ("official archived Changes receive the historical prose and link scope"), which hold with
fewer archived Changes, and repository-governance's scenario "The completed Change is archived",
which concerns archiving, not retention. No requirement keeps archived copies in the tree, so
`.openspec.yaml` sets `skip_specs: true`.

The requirement "Published history changes only by the recorded decision" forbids deleting
historical acceptance evidence. The removed `tasks.md` files cite such evidence, but removing a
copy from the latest tree deletes nothing that the requirement protects: the evidence stays in the
published commits and tags that hold the copies, which the same requirement keeps, and in ETHOS's
records and the Forges' CI records that the copies only cite.

## Impact

- `openspec/changes/archive/` (363 files removed), `docs/decisions/dr-0005-change-closure-scope.md`,
  `CHANGELOG.md`.
- No reader route changes; no current file links into the removed copies except DR-0005, which
  this Change rebinds. DR-0004 already cites an archived Change at a full commit, and DR-0001 an
  earlier decision record.
- Git history keeps the bytes, as Why says. If the decided history rewrite runs, it replaces the
  commit that DR-0005 links; the design says how those links move.
- Out of scope: a standing retention rule for later archives, and any change to specs or reader
  routes.
