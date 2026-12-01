# Delta for guidance-discovery

## MODIFIED Requirements

### Requirement: Task-oriented guidance discovery

The repository SHALL provide one concise human entry and bounded Agent entries,
each leading to the one task map. The human entry SHALL link to the task map, not
repeat its topic inventory.
For data qualification, analysis, delivery, communication, delegation, or rule
revision, the route SHALL identify the applicable normative topic, scope,
decision owner, and next action without unrelated reading. The map MAY
summarize history only as non-normative context, never as a current rule or
proof.

#### Scenario: Member qualifies data for use

- **WHEN** a member asks whether a dataset may support a decision
- **THEN** the repository entry leads through the map to the data qualification
  requirements, the use boundary, and the actor who can accept the result
- **AND THEN** the route does not present repository proof as data-quality
  evidence.

#### Scenario: Agent prepares a bounded task

- **WHEN** an Agent receives a task to analyze an anomaly
- **THEN** an Agent entry routes to the relevant decision and evidence rules
- **AND THEN** the Agent can state the missing facts and stop conditions before
  proposing an action.

#### Scenario: Repository entry is revised

- **WHEN** a maintainer updates the set of topic routes
- **THEN** the task map owns that inventory, and the repository home page links
  to the map without carrying a second topic table
- **AND THEN** any historical note remains explicitly non-normative.

#### Scenario: A compact reading form preserves the work

- **WHEN** a topic summarizes the working loop, data-use decisions, or human–AI
  collaboration
- **THEN** it SHALL use the clearest reading form for the question: ordered steps,
  a decision table, or a diagram that makes relationships easier to understand
- **AND** every stage, actor, directed relation, return condition, and authority
  limit SHALL remain explicit at the topic owner without relying on rendering
- **AND** any diagram SHALL keep its editable source and a complete same-section
  text equivalent beside the authoritative rules
- **AND** native accessible SVG titles and descriptions SHALL be retained where
  the grammar supplies them; text alternatives do not establish missing SVG
  labeling or screen-reader acceptance
- **AND** the complete rendered section SHALL be inspected at the actual desktop
  reading width
- **AND** a reading form, available route, or Agent report cannot establish
  permission, acceptance, adoption, or improved team outcomes.

#### Scenario: A work question leads only to a broad topic

- **WHEN** the task map routes shared-data work, an important update, an emergency,
  or a completion decision
- **THEN** the primary link SHALL reach the section that owns that action
- **AND** shared-data related reading SHALL expose modeling responsibility and
  consumer migration beneath that work question, not in unrelated late links
- **AND** the urgent route SHALL be available before routine work routes.

#### Scenario: A reader opens a topic or the repository

- **WHEN** a member or Agent starts reading the repository or a normative topic
- **THEN** the repository opening SHALL lead from purpose to the sole task map
  without repeating its topic inventory
- **AND** each topic opening SHALL state when to use it and lead to its applicable
  action, evidence, ownership and recovery sections before background detail
- **AND** a code example, unused reference, hidden label or image without a
  readable destination SHALL NOT substitute for the actual reader route.

#### Scenario: A high-risk task needs its boundaries

- **WHEN** a member starts a production, sensitive-data, destructive, or
  externally binding task
- **THEN** the task's six boundaries can be found without reading unrelated
  topics.

#### Scenario: A topic shows when to start, stop and verify

- **WHEN** a member or Agent opens a topic to act on it
- **THEN** the topic exposes its start, stop, and verification cues
- **AND** it does so without duplicate cards or a monolith.

### Requirement: Reading guidance is independent of tool installation

Members and Agents SHALL be able to read and apply the guidelines without
installing software, and maintenance SHALL need only installed ETHOS. The
repository SHALL ship no maintenance toolkit or offline bundle, and SHALL publish
one Skill under `.agents/skills/` that routes an Agent to the task map.
Installing the Skill SHALL stay optional; the Skill SHALL state no rule and carry
no copy of the guidance, and an Agent without it SHALL reach the same task map.

#### Scenario: A reader needs a work rule rather than maintenance tools

- **WHEN** a member or Agent follows a work-guidance route
- **THEN** current documentation is available without any installation
- **AND** Contributing names installed ETHOS as the only maintenance prerequisite.

#### Scenario: A maintenance duty is proposed as repository code

- **WHEN** a candidate adds authored code or a check of its own
- **THEN** its official Change names the duty that no installed ETHOS check owns
- **AND** review rejects a duty that an installed check already owns
- **AND** review does not count a declared installed ETHOS check, or a manifest
  that such a check requires, as repository code.

#### Scenario: An Agent works in another repository

- **WHEN** an Agent with the Skill receives department work in a project that
  names a release of the guidelines
- **THEN** the Skill leads it to the task map at that release
- **AND** an Agent without the Skill reaches the same task map from the
  project's own link.

#### Scenario: A duty is revised

- **WHEN** a Change alters a work duty in a topic
- **THEN** the Skill's files stay unchanged.
