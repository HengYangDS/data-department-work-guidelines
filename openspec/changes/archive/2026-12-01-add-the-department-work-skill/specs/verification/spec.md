# Delta for verification

## MODIFIED Requirements

### Requirement: Proof uses only installed shared checks

The profile SHALL put no gate of its own in either proof set. Installed ETHOS SHALL derive the
applicable shared checks from the authored Markdown, configuration, and OpenSpec artifacts, and
its full host graph SHALL be the one verification command, locally and on each Forge. A
repository gate registry MAY declare only gates run by installed ETHOS providers: outside both
proof sets for a duty no shared check owns, and in both for an installed check the full graph
does not select for its paths.

#### Scenario: A contributor runs the full source check

- **WHEN** a contributor runs the installed full host graph on committed source
- **THEN** installed ETHOS runs the shared checks applicable to that source
- **AND** no repository command or authored test participates, and the only package
  is the Skill's, which installed ETHOS checks.

#### Scenario: A repository gate reappears

- **WHEN** a candidate adds a proof gate or a quality descriptor to the profile
- **THEN** review requires the duty it owns and refuses one that an installed
  check already owns
- **AND** passing repository commands do not replace a shared check's result.

#### Scenario: The release link check is declared

- **WHEN** a release runs the `external-links` gate that the repository gate registry declares
- **THEN** the gate runs installed ETHOS's provider and no repository command
- **AND** the gate stays outside both proof sets, so the full host graph does not run it.

#### Scenario: The Skill check is listed

- **WHEN** the full proof runs on a commit that holds `.agents/skills/`
- **THEN** it runs installed ETHOS's `skills` check through its packaged provider
- **AND** no repository command takes part.
