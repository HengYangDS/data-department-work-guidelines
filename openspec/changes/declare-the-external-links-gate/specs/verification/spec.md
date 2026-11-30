## MODIFIED Requirements

### Requirement: Proof uses only installed shared checks

The profile SHALL put no gate of its own in either proof set. Installed ETHOS SHALL derive the
applicable shared checks from the authored Markdown, configuration, and OpenSpec artifacts, and
its full host graph SHALL be the one verification command, locally and on both Forges. A
repository gate registry MAY declare, outside both proof sets, a gate that runs an installed ETHOS
provider for a duty that no shared check owns.

#### Scenario: A contributor runs the full source check

- **WHEN** a contributor runs the installed full host graph on committed source
- **THEN** installed ETHOS runs the shared checks applicable to that source
- **AND** no repository command, package, or authored test participates.

#### Scenario: A repository gate reappears

- **WHEN** a candidate adds a proof gate or a quality descriptor to the profile
- **THEN** review requires the duty it owns and refuses one that an installed
  check already owns
- **AND** passing repository commands do not replace a shared check's result.

#### Scenario: The release link check is declared

- **WHEN** a release runs the `external-links` gate that the repository gate registry declares
- **THEN** the gate runs installed ETHOS's provider and no repository command
- **AND** the full host graph runs the same shared checks as it would without the registry.
