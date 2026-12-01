## ADDED Requirements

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

## REMOVED Requirements

### Requirement: Task-oriented guidance discovery

**Reason**: Replaced by "Readers reach the owning section from one entry", which keeps its routes and adds
Contributing as the maintainer entry. Its scenarios on how a topic opens and reads, and shows when to start,
stop and verify, leave this specification: the communication topic states a weaker general form, and a
later Change brings them into the charter. Step 4 in Contributing asks that a changed page be read as
rendered at the desktop reading width. Its rules on diagrams and SVG labels govern no diagram in `docs/`,
and its rule that no code example, unused reference, hidden label or image stands in for a route leaves,
since README and the task map route only by links today, and the links check resolves each one.
**Migration**: None for readers; design D2 maps each statement.

### Requirement: Reading guidance is independent of tool installation

**Reason**: Replaced by "Reading needs no installation and the Skill only routes". Its maintenance
prerequisite and its rule on repository code move to "Verification is installed ETHOS's full proof" in
`verification`, which names the locked Mise configuration that installs ETHOS. Its rule that the
repository ships no maintenance toolkit or offline bundle moves to that requirement's rule on repository
code and to release step 4 in Contributing, which attaches no download or bundle.
**Migration**: None.

### Requirement: Semantic coverage requires editorial review

**Reason**: It compares the topics with the former unified guideline and a retired draft, a migration
that is finished. Its remaining rule, one current owner or an authorized removal for each duty, is held by
"Unique normative owner" (scenario "A Change alters a duty").
**Migration**: None for readers. A Change that removes a duty names it and what happens to it in its
proposal, as `openspec/config.yaml` asks.

### Requirement: Governance and decision reading follow the reader's task

**Reason**: Its maintainer-entry promise, with its scenario and the rule that Contributing keeps each owner's
authority, obligation strength, permissions and evidence limits, joins "Readers reach the owning section
from one entry". Its rules on decision records are installed ETHOS's documentation registry rules, which
the decision register follows.
**Migration**: Contributing remains the one maintainer entry; `docs/decisions/README.md` routes decision
records.
