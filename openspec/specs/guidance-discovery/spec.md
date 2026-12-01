# guidance-discovery Specification

## Purpose

Help a member or Agent find the current rule and its limits for a real data-
department task without mistaking navigation, methods, or historical records for
another source of authority.

## Requirements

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

### Requirement: Unique normative owner

Each current general obligation SHALL have one editable normative owner; for a
work duty of members and Agents, that owner is its section in a declared topic.
Navigation, examples, methods, decision records, and repository governance MAY
cite that owner but SHALL NOT independently redefine it; a specification that
needs the duty SHALL cite it and SHALL NOT restate it. The normative source
declaration SHALL resolve to those current owners.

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
- **AND** the communication topic quotes the definition word for word, without
  a reading of its own.

### Requirement: Evidence-bounded use claim

Guidance and repository checks SHALL distinguish the ability to read a rule, the
completion of a source change, the observed result of real work, and the
publication of a repository revision. A team-adoption or quality-improvement
claim SHALL require actual use observations with source, time, subject, and
reviewer; format, link, local proof, or CI success alone SHALL NOT establish it.

#### Scenario: Documentation checks pass without a real trial

- **WHEN** the repository validates and publishes guidance but has no accepted
  observation from a real team task
- **THEN** it may report the source and delivery checks that passed
- **AND THEN** it does not report team adoption or improved work quality.

### Requirement: Semantic coverage requires editorial review

Editorial review SHALL compare each unique duty and important counterexample
with the former accepted guideline. An unaccepted draft MAY inform this only
when exact bytes and provenance exist; it is not current authority. Each duty
SHALL have one current owner or an explicit authorized removal reason. Short
prose, matching headings, and prior checklist claims SHALL NOT prove coverage.
Redundant rule, playbook, evidence, and template stores SHALL NOT return by
default.

#### Scenario: Earlier prose contains a unique duty

- **WHEN** an editorial comparison finds a concrete counterexample or stop
  condition in the former unified guideline that the current topic does not
  express
- **THEN** the current topic is amended or a reasoned, authorized removal is
  recorded in the official Change
- **AND THEN** the retired draft is not promoted into a second live rule tree.

### Requirement: Governance and decision reading follow the reader's task

Contributing SHALL be the one maintainer entry: it routes contributors to change
authority, publication, quality, supply, and runner boundaries at their owners
and holds the contributor procedure without restating them. Its presentation
SHALL preserve authority, obligation strength, permissions, and evidence limits.
Decision records SHALL retain durable choices and meaningful alternatives, with
a reviewable basis and revisit condition; transient implementation work SHALL
NOT require a DR.

#### Scenario: A contributor needs one governance boundary

- **WHEN** a contributor needs to edit, publish, prepare ETHOS, or admit a
  runner
- **THEN** Contributing leads to that boundary's owner and its existing
  procedure
- **AND** the contributor does not need unrelated implementation detail before
  identifying the responsible owner and required evidence
- **AND** no second maintainer entry routes the same boundaries.

#### Scenario: A review proposes another decision record

- **WHEN** the existing choice or its official Change already explains the
  rationale, or the proposed record contains a command, task, or release result
- **THEN** the decision register routes to that owner instead of adding a DR
- **AND** existing accepted records preserve identity and choice while
  clarifying their alternatives, consequences, evidence, and revisit conditions.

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
