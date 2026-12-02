# guidance-discovery Specification

## Purpose

Help a member or Agent find the current rule and its limits for a real data-
department task without mistaking navigation, methods, or historical records for
another source of authority.

## Requirements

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

### Requirement: Readers reach the owning section from one entry

The repository SHALL provide one concise human entry and bounded Agent entries,
each leading to the one task map without repeating its topic inventory, and
Contributing SHALL be the one maintainer entry. For data qualification,
analysis, delivery, communication, delegation, or rule revision, the route SHALL
identify the applicable normative topic, scope, decision owner, and next action
without unrelated reading, and the urgent route SHALL come before routine routes.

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
- **THEN** the task map owns that inventory, and the repository opening leads
  from purpose to the map without carrying a second topic table
- **AND THEN** any historical note remains explicitly non-normative.

#### Scenario: A work question leads only to a broad topic

- **WHEN** the task map routes shared-data work, an important update, an emergency,
  or a completion decision
- **THEN** the primary link SHALL reach the section that owns that action
- **AND** shared-data related reading SHALL expose modeling responsibility and
  consumer migration beneath that work question, not in unrelated late links
- **AND** the urgent route SHALL be available before routine work routes.

#### Scenario: A high-risk task needs its boundaries

- **WHEN** a member starts a production, sensitive-data, destructive, or
  externally binding task
- **THEN** the task's six boundaries can be found without reading unrelated
  topics.

#### Scenario: A contributor needs one governance boundary

- **WHEN** a contributor needs to edit, publish, prepare ETHOS, or admit a
  runner
- **THEN** Contributing leads to that boundary's owner and its existing
  procedure, keeping the owner's authority, obligation strength, permissions,
  and evidence limits
- **AND** the contributor does not need unrelated implementation detail before
  identifying the responsible owner and required evidence
- **AND** no second maintainer entry routes the same boundaries.

### Requirement: Reading needs no installation and the Skill only routes

Members and Agents SHALL be able to read and apply the guidelines without
installing software. The repository SHALL publish one Skill that routes an Agent
to the task map. Installing the Skill SHALL stay optional; the Skill SHALL state
no rule and carry no copy of the guidance, and an Agent without it SHALL reach
the same task map.

#### Scenario: A reader needs a work rule rather than maintenance tools

- **WHEN** a member or Agent follows a work-guidance route
- **THEN** current documentation is available without any installation.

#### Scenario: An Agent works in another repository

- **WHEN** an Agent with the Skill receives department work in a project that
  names a release of the guidelines
- **THEN** the Skill leads it to the task map at that release
- **AND** an Agent without the Skill reaches the same task map from the
  project's own link.

#### Scenario: A duty is revised

- **WHEN** a Change alters a work duty in a topic
- **THEN** the Skill's files stay unchanged.

### Requirement: Reader interpretation is reviewed without staged adoption theater

Representative member and Agent tasks SHALL be walked through the task routes
for correct rule selection and interpretation limits. A staged team-use trial
SHALL NOT be a release gate or substitute for naturally observed use.

#### Scenario: A member or Agent follows a task route

- **WHEN** a representative task requires a decision, data qualification, or
  delivery boundary
- **THEN** editorial review verifies that the task route selects the relevant
  rule and states its interpretation limit
- **AND THEN** this review is not reported as actual team adoption.

### Requirement: A reader can tell what binds and whom

The charter SHALL give the stop rule, the reading of rules, and the shared roles
and records a section and anchor each, and SHALL say how a rule names whom it
binds. Each topic SHALL open with when to use it and a route to its sections,
and its opening, terms, labelled examples, link lists and pointer sections
SHALL state no rule.

#### Scenario: A reader meets a sentence in a topic's opening

- **WHEN** a member or Agent reads a sentence before a topic's first body section
- **THEN** the sentence binds no one
- **AND** the topic's rules on that matter stand in its body sections.

#### Scenario: A project cites a shared rule

- **WHEN** a project's rules link to when to stop, how to read a rule, or the
  decision owner
- **THEN** the link resolves to the charter section that holds that rule or term.
