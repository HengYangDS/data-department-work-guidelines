## Why

The 2026-12-30 retrospective found three procedure gaps that cost a failed push, a refused
readiness run and a retried ETHOS query during the 11.4.0 release: the release guide does not
say that GitHub's protected branches refuse a push until the required check has passed on the
commit; the OpenSpec rules do not say where a Change's own relative links resolve before and
after archive; the land guide calls a Forge answer that could not be read `unknown` without
saying to read again.

## What Changes

- `docs/guides/publish-a-release.md` step 3 states the GitHub precondition: a commit with no
  successful run of the required check is refused (`GH006`), so publish a proposal ref for the
  head first and wait for its run to pass.
- `openspec/config.yaml` proposal rules state that a relative link in a Change's own files
  resolves from `openspec/changes/<id>/` before archive and one directory deeper after it:
  write `../../../` to reach the repository root.
- `docs/guides/land-and-publish.md` step 4 says a Forge whose answer could not be read is read
  again, and step 5 says a retirement preview that could not read a peer is run again.
- `CHANGELOG.md` records the change under `Unreleased`.

No specification changes: the publication requirement already says the branches are protected
with required source checks; these edits state how the procedure meets it.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None; the guides state procedure and the config states an artifact rule.

## Impact

`docs/guides/publish-a-release.md`, `docs/guides/land-and-publish.md`, `openspec/config.yaml`,
`CHANGELOG.md`.
