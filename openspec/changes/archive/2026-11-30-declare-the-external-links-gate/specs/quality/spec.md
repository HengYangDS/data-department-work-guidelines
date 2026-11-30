## MODIFIED Requirements

### Requirement: Live links qualify the published edition

Source link checks SHALL remain offline. Release qualification SHALL run the declared
`external-links` gate, with installed ETHOS's Lychee and shipped policy, on current authored
Markdown for non-peer external links and the selected peer, once its targets exist. Broken
in-scope links, including comparison 404s, SHALL fail. Failures on the unselected peer's
repository URL SHALL be listed as pending in the existing Change, not block the selected release
or be reported as passed.

#### Scenario: A version is prepared but not tagged

- **WHEN** the source has a prepared Changelog entry for an unpublished tag
- **THEN** offline source verification can pass without network access
- **AND THEN** a live 404 for a future comparison URL cannot be called a
  successful release-link check.

#### Scenario: The version tag is published

- **WHEN** the selected peer's tag exists and release qualification runs
- **THEN** the declared `external-links` gate checks, online, the Markdown that installed ETHOS
  treats as authored, which leaves out archived Changes
- **AND THEN** any broken in-scope link prevents that peer's complete release claim
- **AND THEN** failures on the unselected peer's repository URL remain pending, not passed.

#### Scenario: A linked site is temporarily unavailable

- **WHEN** a linked site answers `503` during the release check
- **THEN** the shipped policy accepts it as temporary unavailability, not a broken link
- **AND** a `404` or another status the policy rejects still fails.
