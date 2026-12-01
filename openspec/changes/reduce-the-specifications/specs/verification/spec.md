## ADDED Requirements

### Requirement: Verification is installed ETHOS's full proof

Verification SHALL need only installed ETHOS, which the repository's locked Mise
configuration installs, and the profile SHALL put no gate of its own in either
proof set. Installed ETHOS SHALL derive the applicable shared checks from the
authored Markdown, configuration, and OpenSpec artifacts, and its full host graph
SHALL verify the head that lands, locally, and each pushed head on each Forge.
The repository SHALL add code or a check of its own only for a duty no installed
check owns.

#### Scenario: A contributor runs the full source check

- **WHEN** a contributor runs the installed full host graph on committed source
- **THEN** installed ETHOS runs the shared checks applicable to that source
- **AND** no repository command or authored test participates, and the only package
  is the Skill's, which installed ETHOS checks.

#### Scenario: A maintenance duty is proposed as repository code

- **WHEN** a candidate adds authored code, a check, or a proof gate of its own
- **THEN** its official Change names the duty that no installed ETHOS check owns
- **AND** review rejects a duty that an installed check already owns
- **AND** passing repository commands do not replace a shared check's result
- **AND** review does not count a declared installed ETHOS check, or a manifest
  that such a check requires, as repository code.

#### Scenario: A gate is declared in the repository's registry

- **WHEN** the repository's gate registry declares a gate
- **THEN** the gate runs an installed ETHOS provider and no repository command
- **AND** it stays outside both proof sets, unless it is an installed check that
  the full graph does not select for its paths, which both proof sets then list.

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

## REMOVED Requirements

### Requirement: Proof uses only installed shared checks

**Reason**: Replaced by "Verification is installed ETHOS's full proof", which adds the verification
prerequisite and the rule on repository code from `guidance-discovery` and keeps the registry's rule as a
scenario. `system/gates.toml` says why each of its two gates is listed.
**Migration**: None.

### Requirement: Reader interpretation is reviewed without staged adoption theater

**Reason**: It is a promise to readers and moves unchanged to `guidance-discovery`.
**Migration**: None.

### Requirement: Common CI semantics have one CUE owner

**Reason**: Installed ETHOS's CI model owns the common CI semantics and generates both Forges' CI files;
`.config/ci/pipeline.cue` adds no job, `.config/ci/verification.toml` holds the parameters, and the
projection check refuses CI files that differ from them.
**Migration**: None; installed ETHOS and the declarations keep the behavior.

### Requirement: Current commands and CI names remain executable

**Reason**: Installed ETHOS's CI model names each job by purpose, platform and trust, and
`.config/ci/verification.toml` declares the one platform. Installed ETHOS checks `ethos` commands only in
shell code blocks, which this repository does not use, so step 4 in Contributing asks that each command a
change adds or alters be checked against its installed `--help`.
**Migration**: None.
