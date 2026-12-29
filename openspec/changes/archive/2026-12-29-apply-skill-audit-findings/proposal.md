## Why

The 2026-12-29 whole-repository audit and the architecture review of the same day found one
rule stated in several places with a drift already in it, and several references that do not
cover what they claim:

- The DR-0006 amendment list is stated in four places and disagrees:
  `openspec/specs/publication/spec.md:96-98` and `docs/guides/publish-a-release.md:11-17` list
  DR-0008, DR-0010, DR-0012 and DR-0013, while DR-0006's front matter
  (`docs/decisions/dr-0006-decided-history-rewrite.md:9-13`) and the decisions index
  (`docs/decisions/README.md:25`) list DR-0008, DR-0010 and DR-0014; DR-0014's front matter
  says `updates: DR-0006`.
- `CONTRIBUTING.md:88-90` restates the `skills` gate's expiry condition that
  `openspec/specs/verification/spec.md:36-41` states and `system/gates.toml:7-9` carries as
  the current fact; `CONTRIBUTING.md:128-130` restates the publication protection promise
  owned by `openspec/specs/publication/spec.md:92-95`, and
  `docs/guides/land-and-publish.md:31-32` links that promise to the CONTRIBUTING copy.
- `docs/guides/README.md:23-37` claims to define the placeholders of the guides and
  CONTRIBUTING, but six tokens used in their commands (`WORKTREE`, `PATHS`, `ARTIFACT`,
  `PATH`, `DIGEST`, `RUN_ID`) are missing; `docs/guides/publish-a-release.md:60-61` re-lists a
  subset of the placeholders.
- `docs/guides/land-and-publish.md:10-63` is one long paragraph with no step headings, while
  `docs/guides/publish-a-release.md` has numbered stages.
- `docs/reference/rewrite-map.md:12-37` echoes counts and a field table that `rewrite-map.json`
  and `old-projects.json` already hold.
- `.agents/skills/README.md:15` gives `skills-manager-cli skills install …`, which the CLI's
  own help says "Deploys nothing by itself"; without `skills deploy` an agent does not see the
  Skill.

## What Changes

- Publication requirement "Published history changes only by a recorded exception": replace
  the enumerated amendment list with "its `updated_by` chain of decision records"
  (spec delta).
- `docs/guides/publish-a-release.md`: replace the enumerated DR-0008…DR-0013 list with a
  pointer to DR-0006 and the records its front matter reaches; keep only the link to the
  guides index for placeholders.
- `CONTRIBUTING.md`: leave the `skills` gate's expiry condition to the gate registry and the
  verification specification and keep only the action; replace the restated protection
  promise with a link to the publication requirement.
- `docs/guides/land-and-publish.md`: point the trust requirement at the publication
  requirement; split the procedure into numbered stages with headings.
- `docs/guides/README.md`: define the remaining placeholders and the convention at the owner.
- `docs/reference/rewrite-map.md`: drop the duplicated counts; the JSON files own them.
- `.agents/skills/README.md`: add the `skills deploy` step after `skills install`.
- Record the change under `Unreleased` in `CHANGELOG.md`.

**BREAKING**: none.

Out of scope: deleting the rewrite map (DR-0008 and DR-0010 require the accepted branch to
track it until the next edition after the rewrite is released); adding `required_for_paths`
for the `skills` gate (the installed ETHOS product owns it); installing or deploying the Skill
on this host.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `openspec/specs/publication/spec.md` — the requirement "Published history changes only by a
  recorded exception" changes its amendment-list sentence; its scenarios stay.

## Work duties

None. No duty of a member or an Agent changes; the edits route rules to their owners and add
a host installation step.

## Impact

`openspec/specs/publication/spec.md`, `docs/guides/publish-a-release.md`, `CONTRIBUTING.md`,
`docs/guides/land-and-publish.md`, `docs/guides/README.md`,
`docs/reference/rewrite-map.md`, `.agents/skills/README.md`, `CHANGELOG.md`.
