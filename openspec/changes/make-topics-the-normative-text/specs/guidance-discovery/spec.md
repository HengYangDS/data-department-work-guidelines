## MODIFIED Requirements

### Requirement: Task-oriented guidance discovery

The repository SHALL provide one concise human entry and one bounded Agent
entry. The human entry SHALL link to a task map, not repeat its topic inventory.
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
- **THEN** the Agent entry routes to the relevant decision and evidence rules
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

### Requirement: Unique normative owner

Each current general obligation SHALL have one editable normative owner; for a
work duty of members and Agents, that owner is its section in a declared topic.
Navigation, examples, methods, decision records, and repository governance MAY
cite that owner but SHALL NOT independently redefine it; a specification SHALL
cite it and SHALL NOT restate it. The normative source declaration SHALL resolve
to those current owners.

#### Scenario: One rule is revised

- **WHEN** a maintainer changes an accepted general obligation
- **THEN** one normative topic is edited and its consumers are updated by link
  or reference
- **AND THEN** no second live paragraph must be independently synchronized to
  preserve the same obligation.

#### Scenario: A Change alters a duty

- **WHEN** a Change adds, alters or removes a work duty of members or Agents
- **THEN** it edits the topic section that owns the duty, its proposal names the
  duty and what happens to it, and its Changelog entry records the change
- **AND** it adds no specification requirement or scenario that restates the
  duty.

#### Scenario: Another page restates the principle in its own words

- **WHEN** a page outside the communication topic names fidelity, clarity, and
  elegance
- **THEN** it links to the communication topic's definition and does not
  restate or paraphrase it
- **AND** the communication topic quotes the definition word for word from the
  shared rules that own it, without a reading of its own.

### Requirement: Reading guidance is independent of tool installation

The guidelines SHALL be readable and usable by members and Agents without
installing software. Maintenance SHALL need only installed ETHOS, a separate
governance prerequisite. The repository SHALL ship no package, maintenance
toolkit, or offline bundle of its own.

#### Scenario: A reader needs a work rule rather than maintenance tools

- **WHEN** a member or Agent follows a work-guidance route
- **THEN** current documentation is available without any installation
- **AND** Contributing names installed ETHOS as the only maintenance prerequisite.

#### Scenario: A maintenance duty is proposed as repository code

- **WHEN** a candidate adds authored code, a package manifest, or a repository
  proof gate
- **THEN** its official Change names the duty that no installed ETHOS check owns
- **AND** review rejects a duty that an installed check already owns.

## REMOVED Requirements

### Requirement: Task routes preserve the work-quality contract

**Reason**: Its text and most of its scenarios restate duties of members and
Agents that the topics state; DR-0007 makes the topics their only statement.

**Migration**: Each duty stays in its topic section; the Change's design lists
where the removed text and the topic differ. The scenarios "A compact reading
form preserves the work", "A work question leads only to a broad topic" and "A
reader opens a topic or the repository" move to "Task-oriented guidance
discovery", with two new scenarios that keep the requirement's promise of start,
stop, and verification cues and the route to a high-risk task's six boundaries. The review of a retired guideline stays with
"Semantic coverage requires editorial review".

### Requirement: New verified facts govern current work

**Reason**: It restates duties that the charter, the delivery topic and the
evolution topic state; DR-0007 makes the topics their only statement.

**Migration**: Verified facts over loyalty: `docs/charter.md#purpose`. Practice
admission and prevention: `docs/evolve.md#admit-practices-and-prevent-recurrence`.
Blocked reports: `docs/deliver.md#name-the-state-not-the-effort`.
