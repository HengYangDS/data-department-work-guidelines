# verification Specification

## Purpose

State what the repository promises its maintainers: that installed ETHOS's full
proof verifies the source, and that review and protected CI stay isolated.

## Requirements

### Requirement: Review and protected CI are isolated

On GitLab, review and protected jobs SHALL have distinct Runner identities,
accounts, execution roots, caches, and credential reachability. On GitHub, a
pull request from a fork SHALL stay on managed hosted runners with read-only
contents permission, and no workflow SHALL select or expose a local host.

#### Scenario: Runner labels hide a shared native account

- **WHEN** review and protected selectors resolve to the same Runner identity,
  account, workspace, cache, or credential reachability
- **THEN** fleet admission refuses the setup even if CI lint and local checks
  pass
- **AND THEN** GitLab platform proof remains incomplete.

#### Scenario: Fork-origin code cannot run on the GitHub local host

- **WHEN** a pull request head repository differs from the GitHub repository
- **THEN** the GitHub job remains on managed hosted runners with read-only
  contents permission
- **AND THEN** the workflow does not select or expose a local GitHub host.

### Requirement: Installed proof verifies the source

Verification SHALL need only installed ETHOS, which the repository's locked Mise
configuration installs, and the profile SHALL put no gate of its own in either
proof set. Installed ETHOS SHALL derive the applicable shared checks from the
authored Markdown, configuration, and OpenSpec artifacts, and its full host graph
SHALL verify the head that lands, locally, and each pushed head on each Forge.

#### Scenario: A contributor runs the full source check

- **WHEN** a contributor runs the installed full host graph on committed source
- **THEN** installed ETHOS runs the shared checks applicable to that source
- **AND** no repository command or authored test participates, and the only package
  is the Skill's, which installed ETHOS checks.

### Requirement: Repository code serves only a duty no installed check owns

The repository SHALL add code, a check, or a proof gate of its own only for a
duty no installed check owns. A passing repository command SHALL NOT replace a
shared check's result, and review SHALL NOT count a declared installed ETHOS
check, or a manifest that such a check requires, as repository code.

#### Scenario: A maintenance duty is proposed as repository code

- **WHEN** a candidate adds authored code, a check, or a proof gate of its own
- **THEN** its official Change names the duty that no installed ETHOS check owns
- **AND** review rejects a duty that an installed check already owns
- **AND** passing repository commands do not replace a shared check's result

#### Scenario: A gate is declared in the repository's registry

- **WHEN** the repository's gate registry declares a gate
- **THEN** the gate runs an installed ETHOS provider and no repository command
- **AND** it stays outside both proof sets, unless it is an installed check that
  the full graph does not select for its paths, which both proof sets then list.
