## Why

The 2026-12-29 architecture review (`/mattpocock--improve-codebase-architecture`) found five
candidates. Four can be applied here; the second is blocked by the ETHOS decision-record form,
whose index table requires the status and date columns, so the owner raised ETHOS Request 22 to
derive them from the records' front matter instead.

## What Changes

- State the guides' reader contract once at the guides index: who runs a procedure, what must
  already hold, and the state that ends it; make each guide's opening name all three.
- State in `CONTRIBUTING.md` that a Changelog entry gives the reader-visible outcome once and
  names its Change instead of repeating the Change's enumeration.
- Make `land-and-publish.md` the one owner of the hosted observation wording, and have
  `publish-a-release.md` refer to it instead of repeating the command.
- Move the field descriptions of `docs/reference/rewrite-map.md` into a `fields` object in
  `rewrite-map.json` and `old-projects.json`; the page keeps the resolution procedure and the
  boundary.
- Record the change under `Unreleased` as one outcome sentence naming the Change.

**BREAKING**: none.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None (`skip_specs: true`).

## Work duties

None.

## Impact

`docs/guides/README.md`, `docs/guides/admit-a-runner.md`, `docs/guides/land-and-publish.md`,
`docs/guides/publish-a-release.md`, `docs/guides/retire-superseded-downloads.md`,
`docs/guides/review-and-improve.md`, `CONTRIBUTING.md`, `docs/reference/rewrite-map.md`,
`docs/reference/rewrite-map.json`, `docs/reference/old-projects.json`, `CHANGELOG.md`.
