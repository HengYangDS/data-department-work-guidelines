# work-practice Specification

## Purpose

Define point-of-use decision, data, collaboration, coaching, and feedback duties
for department work without adding authority or certifying team adoption.

## Requirements

### Requirement: Point-of-use analysis, data, and Agent boundaries

Analysis SHALL use a consistent classification basis at each level, cover the
governing decision's needs, and expose material gaps, relationships and
cross-cutting constraints. Shared, production or decision use SHALL require
meaning, quality, permission and reproducibility. Agents SHALL review complete
current claim-matched results and report evidence, limits and delivery state;
people SHALL retain responsibility. Delivery coordination SHALL NOT replace
other owners' professional judgments.

#### Scenario: A verification summary omits a finding

- **WHEN** a batch check exits successfully but a finding elsewhere in its
  native result reports that an input source was skipped
- **THEN** the collaboration topic requires the Agent to inspect the complete
  selected result before summarizing or retaining decisive excerpts
- **AND** a successful summary or exit status does not replace that inspection,
  and no new report store or approval step is required.

#### Scenario: A current state has no comparison baseline

- **WHEN** a member frames material work or an Agent plans its execution
- **THEN** problem framing names the comparison baseline as well as the current
  state, target, scope, constraints, and completion condition
- **AND** the Agent builds the smallest sufficient model before expanding
  details; neither collected material nor a long list replaces that model.

#### Scenario: An analysis is split into parts

- **WHEN** a member decomposes a material problem before proposing options
- **THEN** the decision topic requires a consistent classification basis at each
  level, coverage of every part needed for the decision, a link from each part
  back to that decision, and explicit material gaps, shared causes, and
  cross-cutting constraints without double-counting an effect
- **AND** the charter's limit against forcing reality into a single model
  applies
- **AND THEN** a longer list or polished prose does not substitute for the
  missing model.

#### Scenario: A change targets an unverified environment

- **WHEN** a member or Agent is about to make a change
- **THEN** members and Agents SHALL verify the actual target
  location, version, environment, current state, concurrent work, and recovery
  path before the change
- **AND** the collaboration topic links to that execution contract; a familiar
  name or successful check elsewhere does not verify the intended target.

#### Scenario: Decision readiness is mistaken for approval

- **WHEN** a proposal has sufficient evidence and options for a decision
- **THEN** its readiness SHALL NOT establish approval or acceptance
- **AND** the authorized decision owner SHALL decide separately before an action
  that requires that approval proceeds.

#### Scenario: Exploratory work enters a shared path

- **WHEN** exploratory code or temporary data is proposed for shared,
  production, or decision use
- **THEN** the data topic requires qualified meaning, quality, permission, and
  reproducibility before that promotion
- **AND THEN** exploration remains available without being mislabeled as an
  admitted asset.

#### Scenario: Exploratory data is acquired, processed, or used

- **WHEN** a member or Agent proposes acquiring, processing, or using exploratory
  data
- **THEN** exploration SHALL require permission for acquisition, processing, and
  intended use; Agents SHALL also stay within their delegated scope
- **AND** missing or unclear permission SHALL stop the affected action and be
  escalated to its authorized decision owner through existing authority
- **AND** unknown meaning, quality, or historical availability cannot supply that
  permission or extend an Agent's delegation.

#### Scenario: An authorized study lacks meaning, quality, or historical evidence

- **WHEN** acquisition, processing, and intended use are permitted, an Agent stays
  within its delegation, and meaning, quality, or historical availability remains
  unresolved
- **THEN** unknown meaning, quality, or historical availability MAY limit
  exploratory claims without stopping otherwise permitted exploration
- **AND** exploration may continue with matching limits on its conclusions,
  without requiring full durable-asset admission or a new approval procedure
- **AND** later promotion into shared, production, or decision use still requires
  qualification and authorization for that use.

#### Scenario: An Agent completes delegated work

- **WHEN** an Agent reports completion or hands work back to a person
- **THEN** the collaboration topic makes the subject, actual changes, current
  verification, evidence location, risks, assumptions, unresolved matters, and
  next responsible actor and time explicit
- **AND** the report names its goal, scope, and actual delivery state; partial
  or deferred work does not bypass completion conditions
- **AND THEN** a member checks the actual authority, inputs, changes, completed
  current-version verification, evidence limits, and follow-up ownership before
  accepting the consequential result; the author's or Agent's account cannot
  substitute for that inspection.

#### Scenario: Delegated work reaches review and acceptance

- **WHEN** an Agent returns delegated work
- **THEN** the member SHALL examine the actual work and evidence before presenting
  them to the authorized acceptor
- **AND** acceptance SHALL compare the agreed conditions: unmet work returns for
  revision within the delegation; met work is accepted, recorded and handed off
- **AND** those roles MAY belong to the same person unless current authority
  requires a separate reviewer; no extra person or team is added for a label
- **AND** delegation and acceptance SHALL NOT expand permission or transfer
  responsibility; the complete decision remains readable without a diagram.

#### Scenario: A task lead delegates the final judgment

- **WHEN** a task lead delegates analysis or execution and sends the result to
  another authorized decision owner
- **THEN** the collaboration topic keeps the goal, boundary, risk, final
  judgment, end-to-end result, and escalation with the task lead
- **AND** the lead's judgment of delegated work does not replace other owners'
  professional judgments or decisions about permitted use
- **AND** that responsibility does not itself grant decision or acceptance
  authority.

#### Scenario: Parallel Agents inspect one task

- **WHEN** independent Agent subtasks are assigned in parallel
- **THEN** parallel Agents SHALL default to read-only work with explicit scope
  and stop conditions
- **AND THEN** one integrator SHALL own the combined result, and a person SHALL
  remain responsible for consequential acceptance.

#### Scenario: Shared Agent work lacks coordination or known ownership

- **WHEN** multiple Agents may change one shared source or worktree, or another
  Agent's session has unknown ownership
- **THEN** the collaboration topic prohibits uncoordinated edits and closing,
  overwriting, or cleaning up owner-unknown work
- **AND** deadline pressure or an integration role does not grant that authority.

#### Scenario: A later query is presented as historical availability

- **WHEN** a researcher analyzes historical data
- **THEN** historical analysis SHALL distinguish first availability to the
  relevant user or system from a later query time
- **AND** a query of a revised value cannot alone establish point-in-time
  validity; when first availability is unknown, exploratory work may continue
  within that stated evidence limit.

#### Scenario: A value became available after a simulated decision

- **WHEN** evidence establishes that a value first became available after the
  decision time simulated in historical research
- **THEN** the data topic identifies use of that value as information available
  at that earlier decision as invalid, rather than merely unproved
- **AND** it requires replacement or exclusion of the affected values and a new
  run of the affected analysis before the result can support use admission
- **AND** it distinguishes that demonstrated defect from missing availability
  evidence without granting the Agent permission or certifying adoption.

#### Scenario: A data-state label hides an unmet completion condition

- **WHEN** a member or Agent assigns or reports the state of a dataset
- **THEN** data states SHALL reflect every completion condition
- **AND** the data topic requires an exploratory, temporary, limited-use, or
  awaiting-verification label, not a fully qualified asset label, when
  operational observation, identifiable ownership, or another condition is missing
- **AND** a limited use needs its own evidence and permission; deployment or
  permission for that use does not satisfy the missing condition.

### Requirement: Feedback combines events and periodic review

Material task transitions SHALL be checked and high-risk signals escalated.
The department head or appointed maintainer SHALL review judgment, mechanisms,
and the net benefit of practices and capability development. Reviews SHALL
reuse sufficient existing carriers, assess mechanisms rather than rank people,
and respect metric limits. Managers SHALL resolve cross-domain conflicts and
long-standing open decisions in time for work to proceed.

#### Scenario: Weak signals accumulate without an incident

- **WHEN** periodic review is due or observed gaps require it
- **THEN** the responsible owner SHALL inspect real work samples and accumulated
  weak signals with the people who use the practices
- **AND** the review SHALL distinguish judgment calibration, mechanism
  correction, and net-benefit and capability assessment, with an actionable result
- **AND** any adjusted interval SHALL preserve those purposes and be revisited
  when work volume, risk, change, or feedback quality changes
- **AND** a trial or high-risk task SHALL be reviewed before its evidence or
  authorization expires; an urgent signal SHALL NOT wait for that review
- **AND** sufficient existing carriers SHALL be reused without a fixed sample
  count, meeting duration, or additional all-member meeting or report
- **AND** stricter applicable review requirements SHALL remain in force.

#### Scenario: A routine metric is used to rank people

- **WHEN** a manager uses a metric in individual feedback or review, including
  Agent-correction counts
- **THEN** the evolution topic keeps the review focused on mechanism problems
  rather than ranking people
- **AND** case-based feedback and coaching remain available.

#### Scenario: A local data metric stands for whole-system value

- **WHEN** a local metric is used to assess work or system value, including a
  pipeline's record count, without the use, quality, or cost boundaries of that
  judgment
- **THEN** local metrics SHALL NOT represent overall work or system value
- **AND** the metric remains available for its stated decision, source, period,
  and boundary; no new evaluator or ranking is required.

#### Scenario: Prevention is needed before the first failure

- **WHEN** a key judgment depends on tacit knowledge held by one or a few people,
  or forgetting or repeated Agent work creates material error, loss, repeated
  rescue, or coordination risk without a recorded failure
- **THEN** the evolution topic requires the lightest effective prevention in its
  existing owner, without waiting for an incident
- **AND** improving or linking sufficient existing prevention SHALL be preferred
  to creating another asset; repetition alone SHALL NOT require another file
- **AND** admission as department practice remains subject to its observed
  failure mode, bounded trial, ownership, and net-benefit checks.

#### Scenario: A data incident needs immediate containment

- **WHEN** a data error, production failure, or permission or compliance breach
  threatens data, production, downstream use, or compliance, and completing a
  record first would delay containment
- **THEN** whoever discovers it takes containment steps within existing authority
  and notifies the responsible data or production owner
- **AND** the person responsible for the affected work, usually the task lead,
  owns the response and follow-through
- **AND** inputs and versions needed to establish impact and verify a correction
  remain available
- **AND** a response beyond current authority is escalated to the decision owner;
  urgency does not grant permission or make an uncertain result reliable
- **AND** truth, accountable responsibility, and permission and compliance limits
  remain binding throughout the response
- **AND** the temporary decision records its maker, facts, authority, expiry,
  takeover owner, and rollback condition once the immediate risk is controlled
- **AND** verification covers affected data and dependent uses, and records and
  cause review are completed; repeated exceptions of the same kind become a
  mechanism problem
- **AND** organizational safeguards for members who expose problems remain
  distinct from data-incident containment; no ungrounded physical-safety scenario
  is introduced.

#### Scenario: Cross-domain owners cannot resolve a conflict

- **WHEN** a cross-domain conflict or long-standing open decision prevents
  affected work from proceeding
- **THEN** managers SHALL resolve it in time for work to proceed
- **AND** clarifying the participants or scheduling a later review alone does
  not discharge that responsibility.

#### Scenario: Downstream results do not reach their owner

- **WHEN** results, anomalies, or actual-use effects remain with a downstream
  consumer and the responsible owner cannot act on them
- **THEN** managers ensure that feedback returns promptly to that owner
- **AND** a later scheduled review does not substitute for the active feedback
  interface.

### Requirement: Decision framing preserves operational constraints

Problem framing SHALL name time, cost, compliance, technical, and resource
constraints. Each concept SHALL keep one meaning per discussion. Execution
plans SHALL name resources, costs, milestones, and checkpoints. Each decision
SHALL be recorded with its choice, authorized owner, actual date, and basis in
the existing work record. Analytical conclusions SHALL name confidence, limits,
and next verification; revision triggers or implementation steps SHALL NOT
replace that check.

#### Scenario: An analytical conclusion omits its next check

- **WHEN** a supplier-name matching analysis recommends keeping the current
  method, states confidence and sample limits, and names possible contrary evidence
  but no next verification action
- **THEN** the analysis topic requires that next check in the conclusion
- **AND** an implementation step or revision trigger does not satisfy that
  verification duty, and no new template or report is required.

#### Scenario: A proposed plan hides a limiting constraint

- **WHEN** a proposal omits a cost, compliance, technical, or resource limit
  that could change the decision
- **THEN** the analysis topic requires that limit in the problem frame
- **AND** the delivery plan makes its cost and intermediate commitments visible.

#### Scenario: A deadline is presented as a decision record

- **WHEN** a record names a future decision deadline or a fact cutoff but omits
  when the authorized person actually made the choice
- **THEN** the analysis topic requires the actual decision owner, date, and basis
- **AND** the deadline does not establish approval or authorize execution.

### Requirement: Data roles retain operational responsibility

Domain owners SHALL define meaning, quality, suitable use and judgment.
Production owners SHALL ensure reliable long-term operation. Platform owners
SHALL abstract repeated cross-domain capability. Governance owners SHALL operate
admission, permissions, lineage, review, veto and exit in the workflow. Delivery
owners SHALL expose priorities, resources, dependencies, risks and open decisions.
Shared interfaces SHALL NOT transfer responsibility or authority. Owners SHALL
remain accountable.

#### Scenario: Research does not need a production feed

- **WHEN** a proposed use is a bounded research study rather than an operational
  feed
- **THEN** the data topic SHALL qualify meaning, quality, permission,
  reproducibility, and the research claim without requiring production operation
- **AND** any later promotion into production SHALL require matching operational
  safeguards and authorization before that use begins
- **AND** the data-use questions SHALL NOT impose a mandatory linear pipeline.

#### Scenario: Work is performed outside data production

- **WHEN** a department member or delegated Agent works in a function other
  than development and production: information acquisition, analysis and
  modeling, data science, platform engineering, infrastructure, paradigm
  research, product governance, or operations and delivery
- **THEN** the data-quality topic SHALL apply its shared requirements to that
  work as to development and production
- **AND** each function's professional responsibility and each owner's action
  authority remain distinct under these shared requirements.

#### Scenario: The data topic names the department's functions

- **WHEN** the data topic states where its obligations apply
- **THEN** it SHALL name nine functions: six vertical functions along the data
  value chain (information acquisition, development and production, analysis
  and modeling, data science, platform engineering, infrastructure) and three
  horizontal functions across them (paradigm research, product governance,
  operations and delivery)
- **AND** it SHALL state the data that development and production, analysis
  and modeling, and data science each own professionally, and which four
  vertical functions also hold the production, semantic, capability, and
  resource centers for all data
- **AND** it SHALL state how a data item's domain, production, platform,
  governance, and delivery responsibilities fall to the functions by default,
  where they MAY be held together but none SHALL absorb another
- **AND** it SHALL present the functions as areas of responsibility, not
  departments or an organization chart, and keep platform engineering apart
  from infrastructure.

#### Scenario: Feedback challenges the reason for using data

- **WHEN** observed use challenges the value hypothesis, data meaning, or
  quality assessment
- **THEN** feedback SHALL revisit those judgments through exploration
- **AND** continued or changed use requires matching evidence and authorization;
  feedback does not grant a new use.

#### Scenario: Coordination substitutes for a domain or governance decision

- **WHEN** cross-domain work is coordinated or data owners share an interface
- **THEN** cross-domain work SHOULD have one task lead, with any departure explained
- **AND** the charter SHALL define shared interfaces by each side's needs and
  delivery evidence
- **AND** domain owners define meaning, quality requirements, suitable use
  cases, and professional judgments; governance owners make asset admission, use
  admission, permissions, lineage, review, veto, and exit operate in the
  workflow
- **AND** when coordination proposes a use without domain judgment or operative
  governance controls, the data topic identifies the owners and missing decision
- **AND** a coordination role cannot grant itself the missing authority.

#### Scenario: One data owner assumes another owner's authority

- **WHEN** a domain owner treats a suitable use case as permission, or a
  governance reviewer changes business meaning through an asset-admission or
  use-admission review
- **THEN** the data topic preserves professional judgment and permission as
  distinct responsibilities
- **AND** suitable use, technical approval and passing tests SHALL NOT grant
  permission
- **AND** a shared interface or accountable task lead cannot grant the missing
  authority.

#### Scenario: Data-change criteria are defined but never accepted

- **WHEN** a production, shared-asset, or critical management-chain change is
  proposed, executed, or reported; a critical management chain is a data chain
  that feeds key management decisions or reports
- **THEN** production, shared-asset, and critical management-chain changes SHALL
  have actual acceptance against agreed criteria before the result can be
  treated as an accepted change
- **AND** tests, a written checklist, or a deployment cannot substitute for it;
  acceptance follows the work's existing authority and does not add a ceremony.

#### Scenario: Data work assigns responsibilities

- **WHEN** department work assigns outputs, activities, ownership, decisions or
  acceptance
- **THEN** the data topic SHALL explain that they may overlap in one person or
  team and are not an exhaustive list of department jobs
- **AND** these responsibilities SHALL NOT be presented as mutually exclusive
  departments
- **AND** existing organizational role and authority assignments SHALL select
  actual owners without a second seat or reporting matrix in these guidelines
- **AND** each result or decision of L1 or L2 work SHALL have an accountable
  owner, decision mandate and acceptor in the existing work or product record
- **AND** work SHALL distinguish outputs, activities, accountable ownership,
  decision mandates and acceptance
- **AND** business and data modeling, development, product management and
  technical management SHALL retain explicit responsibility for their distinct
  decisions
- **AND** the assignments SHALL NOT require a new team, record or approval step.

#### Scenario: A cross-domain model change preserves syntax but changes meaning

- **WHEN** an issuer-identifier change keeps a schema valid but changes report
  joins or exposes conflicting domain definitions
- **THEN** business-model owners SHALL settle the intended entities, relations,
  rules and metric meanings within their mandates
- **AND** a named data-model owner SHALL reconcile grain, identity, keys,
  constraints, time and version rules with that meaning across domains
- **AND** development SHALL test the implementation and affected interfaces;
  technical management SHALL settle architecture and compatibility within its
  mandate
- **AND** a task lead SHALL retain unresolved decisions rather than infer one
  owner's approval from another owner's successful check.

#### Scenario: A shared product is retired while a consumer still depends on it

- **WHEN** a shared dataset or interface is changed or proposed for retirement
- **THEN** its product owner SHALL identify intended consumers, use, value and
  acceptance, and own consumer impact, versioning, migration or deprecation
  notice, and retirement evidence
- **AND** governance SHALL retain permission and exit controls, while production
  SHALL retain release and recovery responsibility
- **AND** no local passing test SHALL substitute for an unresolved consumer
  migration or the required permission.

#### Scenario: Engineering and professional work requires verification

- **WHEN** work includes engineering, professional judgment or a model
- **THEN** professional owners SHALL verify their judgments and models
- **AND** engineering owners SHALL retain implementation and verification
  responsibility rather than hand quality to a separate testing stage
- **AND** engineering owners SHALL retain responsibility from requirements and
  design through implementation, verification, release, operational feedback and
  improvement as applicable
- **AND** existing work evidence SHALL identify agreed criteria, affected interfaces and
  migrations, actual inputs, version, environment, method, results, failed and
  uncovered cases, their disposition and unresolved-risk owners
- **AND** risk-based specialist or independent review SHALL follow current
  authority without transferring implementation responsibility or requiring a
  separate testing team
- **AND** verification SHALL NOT grant acceptance, use admission or release
  authority; a passing local test SHALL NOT establish consumer acceptance,
  permission for use or release authority while an affected interface or
  migration remains failed or unverified.

### Requirement: Communication and coaching preserve judgment

Communication SHALL state its purpose in an objective, measured tone.
Meetings SHALL refocus on their decision; deadline risks SHALL name escalation
owners and triggers before harm grows. Managers SHALL demonstrate judgment and
communication with concrete work examples and SHALL NOT normalize recurring
rescue. Writing and coaching SHALL preserve factual meaning, expressive quality,
member reasoning, and the existing decision authority.

#### Scenario: A manager sets standards only through abstract requirements

- **WHEN** a manager explains work standards only through abstract requirements
- **THEN** the evolution topic requires concrete work examples showing how the
  manager judges and communicates
- **AND** abstract expectations alone do not discharge the demonstration duty.

#### Scenario: Task-start calibration omits its counterpart

- **WHEN** a responsible member begins capability-building work with an
  individual interpretation of its subject, boundary, and success criteria
- **THEN** the evolution topic requires the responsible member and supervisor
  to align jointly at task start
- **AND** later periodic review does not replace that shared understanding
- **AND** no new meeting or approval gate is required.

#### Scenario: A simple delegation is already clear

- **WHEN** a low-risk request already makes its goal, scope, and completion
  condition clear
- **THEN** an Agent SHALL confirm the applicable boundary without a separate
  recital or another work record solely to demonstrate compliance
- **AND** extended or interrupted work SHALL retain the state needed for
  continuation in its existing work record.

#### Scenario: Fluent delivery hides the purpose or the judgment owner

- **WHEN** an exchange leaves its purpose unstated, uses slogans instead of
  reasoning, substitutes the supervisor's conclusion for the member's, or
  leaves an Agent's deliverable ambiguous
- **THEN** the communication and evolution topics require a clear purpose,
  measured expression, and preserved member judgment
- **AND** recurring intervention requires a management-system correction.

#### Scenario: A discussion clarifies the problem without a decision

- **WHEN** a discussion improves the shared model but no option is approved
- **THEN** communication SHALL name what became clearer and the remaining
  question without treating that understanding as approval or resolution
- **AND** an important update SHALL provide the decisive facts needed for its
  conclusion, not a fixed count of facts.

#### Scenario: A decision waits for the right time rather than more evidence

- **WHEN** an option has sufficient information but a timing condition prevents
  action
- **THEN** the decision topic identifies that condition and the action or
  observation that will resolve it, with a revisit time
- **AND** deferred work does not imply that evidence is always missing.

#### Scenario: An editing technique is mistaken for the writing standard

- **WHEN** an author treats removing filler, using precise words, or keeping a
  measured tone as the complete meaning of elegance
- **THEN** the communication topic's definition applies, under which those
  techniques are means to elegance, not its definition
- **AND** revision attends to wording, structure, rhythm and transitions, and
  layout while preserving actors, conditions, responsibilities, evidence, and
  limits
- **AND** source checks or a shorter draft do not establish aesthetic quality
  or semantic equivalence; a reader other than the writer finding the text
  natural and fitting is the check.

#### Scenario: A draft decision could be mistaken for acceptance

- **WHEN** a member presents an analysis, proposal, or decision document
- **THEN** its title names the subject, purpose, and document status
- **AND** its content or work-state claims do not substitute for visible
  document status.

#### Scenario: A shorter draft removes information needed to act

- **WHEN** an author shortens or reorganizes a draft before sending it
- **THEN** the communication topic asks whether the shorter version is clearer
  and still preserves the facts, reasoning, limits, and responsibilities
- **AND** the author keeps necessary wording and a useful arrangement when
  further cuts or a fixed shape would lose meaning or expressive quality.

#### Scenario: A meeting decision has no execution commitment

- **WHEN** a meeting records a decision but names no owner, deadline, or
  completion criterion because no separate action item was created
- **THEN** the communication topic requires the decision record to name its
  authorized owner, actual date, and basis, and each action to have an owner,
  deadline, and completion criterion
- **AND** a transcript or collective agreement does not establish those duties.

#### Scenario: New facts disprove a stated judgment

- **WHEN** verified new evidence overturns a position already communicated
- **THEN** the communication topic requires immediate correction
- **AND** the author does not defer that correction to the next meeting or
  periodic review, or conceal the disproved position behind background detail.

#### Scenario: A routine task meets its agreed outcome

- **WHEN** a task meets its commitment and hard boundaries without producing a
  transferable method or system improvement
- **THEN** the evolution topic does not require an exceptional result from every
  task
- **AND** essential prevention and agreed completion conditions still apply.

#### Scenario: Published guidance has not entered use

- **WHEN** a revision reaches its agreed publication destination but actual use
  has not been observed
- **THEN** the delivery topic SHALL distinguish publication from effective or
  in-use state, and neither SHALL establish improved team outcomes.

#### Scenario: A member reports a failure or receives a review score

- **WHEN** a member exposes a problem honestly or receives scored feedback
- **THEN** managers protect honest disclosure and do not penalize honest
  uncertainty; scores describe delivery risk rather than label people
- **AND** exceptional practice requires evidenced net benefit, transferable
  methods, lower long-term complexity, and improved capacity for others.

### Requirement: Review cadence remains purpose-bound

Weekly calibration, monthly mechanism review, and quarterly practice/capability
review SHALL be the active-work defaults. The department head or appointed
maintainer MAY adjust an interval from work volume, risk, change, and feedback
quality, recording a reason and next review time in existing work. All three
purposes SHALL remain covered without another mandatory meeting or report.

#### Scenario: An owner changes the review interval

- **WHEN** work volume, risk, change, or feedback quality justifies another
  interval
- **THEN** the responsible owner records the reason and next review time in the
  existing work record while preserving judgment, mechanism, and net-benefit
  and capability review
- **AND** urgent signals do not wait for the schedule, and trials or high-risk
  work are reviewed before evidence or authority expires.

### Requirement: Writing serves fidelity, clarity, and elegance

Writing SHALL serve fidelity, clarity, and elegance (信、达、雅) exactly as the
communication topic's single definition states them, including the order in
which they prevail when they conflict. Techniques SHALL serve these aims, not
replace their meanings. An editing fraction or fixed document shape SHALL NOT
become a writing standard.

#### Scenario: Editing removes necessary meaning or expressive quality

- **WHEN** an author revises a draft before sending it
- **THEN** wording that serves neither understanding, judgment, nor action is
  removed while facts, reasoning, limits, responsibilities, and expressive
  quality remain
- **AND** sentence rhythm, transitions, and form serve the audience; a shorter
  draft or source check does not prove semantic equivalence or aesthetic quality.

#### Scenario: Another page restates the principle in its own words

- **WHEN** a page outside the communication topic names fidelity, clarity, and
  elegance
- **THEN** it links to the communication topic's definition and does not
  restate or paraphrase it
- **AND** the communication topic quotes the definition word for word, without
  a reading of its own.

### Requirement: Delegation and coaching retain member judgment

Responsible members SHALL confirm subject, boundary, and success criteria with
the existing task owner. Supervisors SHALL coach that reasoning in
capability-building work without deciding for members. Routine work within an
established mandate SHALL NOT require extra supervisor approval. Agent
delegation SHALL name output format, destination, audience, and detail.

#### Scenario: Clear routine work needs no additional approval

- **WHEN** a member or Agent receives an already clear task within an established
  mandate
- **THEN** the applicable boundary is confirmed without another recital, work
  record, or supervisor approval merely to demonstrate compliance
- **AND** capability-building work retains joint task-start understanding, while
  extended or interrupted work keeps its continuation state at its existing owner.

### Requirement: A piece of work and a member's performance are judged separately

The department SHALL judge one piece of work by a work score, a member's work
over one period by a tier read at the member's own grade, and the responsibility
a member has shown they can reliably carry by a grade. All three SHALL rest only
on work the member did. A tier SHALL NOT be set from one piece of work in place of the period's records, nor a grade from one period.

#### Scenario: One strong piece of work is offered as a tier

- **WHEN** a reviewer proposes a tier from a single strong deliverable
- **THEN** the work keeps its work score and the tier rests on the period's
  records
- **AND** a tier does not change a work score, and a grade does not change a
  tier.

### Requirement: One professional sequence of eight grades

Every member SHALL be on one professional sequence of eight grades in four
bands: tools 器 (apprentice 学徒, associate 专员), craft 术 (junior 初级,
intermediate 中级), method 法 (senior 高级, staff 资深), and direction 道 (expert
专家, chief 首席). A grade SHALL state what it shows and the responsibility it can
carry, and SHALL NOT be a management level. A member below senior SHALL NOT lead
a team, and a chief SHALL NOT lead one.

#### Scenario: Years in a grade are offered as a reason to promote

- **WHEN** a manager cites time in a grade as the reason for a promotion
- **THEN** the guidelines do not treat years in a grade as a requirement, and years do not replace the promotion evidence
- **AND** "independently" means the next person can use the delivered work as
  it is, with what was not checked stated.

### Requirement: A tier describes performance at the member's own grade

A tier SHALL describe a member's work in one period at their own grade, with one
definition per tier across the department. There SHALL be five tiers: B the
performance the grade expects, S and A above it, C the passing line, and D below
it. Tiers at different grades SHALL NOT be compared, and a tier SHALL be assessed
against the definitions declared for its period. Pay SHALL follow the grade and
attainment; rewards and sanctions MAY take the tier as one of their grounds.

#### Scenario: Two members' tiers at different grades are compared

- **WHEN** someone compares an apprentice's S with a staff member's B
- **THEN** the guidelines read each tier only against its own grade's row
- **AND** the tier is used to show the member where they stand and where to go
  next, to recognize good work, and to plan development.

#### Scenario: Assessors decide between adjacent tiers

- **WHEN** assessors decide between two adjacent tiers
- **THEN**, after D's conditions, which are read first, each tier answers one
  yes-or-no question: whether every requirement has an accepted and used result
  (C); whether each has one in which the key judgment is the member's own (B);
  and, of a period that meets B, whether the same item that the next grade's "What the grade shows" adds shows in at least two different pieces of work (A) and whether a responsibility that the next
  grade's "Responsibility it can carry" adds was delegated and carried for a full
  cycle (S)
- **AND** A and S each require B and rest on the value their users record, S
  does not require A, and when one of D's conditions holds the period reads D.

#### Scenario: A 资深 member's records show work the grade already asks for

- **WHEN** a staff member turned a method into a review rule that other teams
  use
- **THEN** the guidelines read it toward B, because the staff row asks for it
- **AND** A needs an item that the expert row's "What the grade shows" adds, and S
  a responsibility that its "Responsibility it can carry" adds, delegated and
  carried for a full cycle, each with its users' record of value.

### Requirement: Tier assessment is evidenced and fair

The same grade and the same evidence SHALL lead to the same tier. A SHALL rest on
at least three independent pieces of evidence from at least two pieces of work,
S on its delegation, full cycle, and users' record of value, and D on the records
of the condition it names. The department SHALL NOT set a quota or forced
distribution. A tier SHALL NOT be cited without its period, scope, and record,
and SHALL NOT be published with a name, placed in a file an Agent reads, or
computed automatically.

#### Scenario: Two assessors disagree

- **WHEN** two assessors, judging separately from the original records, are
  two or more tiers apart, other than B and S when every assessor's written
  judgment answers A's question no
- **THEN** they record "insufficient evidence" and name what to examine next,
  without averaging or using half tiers
- **AND** an S adds an assessor from another domain, and the member may ask for
  one review with new evidence.

#### Scenario: A tier would feed pay or a sanction

- **WHEN** a decision on pay, a reward, or a sanction cites a tier
- **THEN** pay follows the grade and attainment
- **AND** the decision takes the tier with its records as one of its grounds.

### Requirement: Promotion follows sustained evidence and carried responsibility

A member SHALL NOT be promoted unless they have reached S or A at their grade in
at least two consecutive periods and already carry one of the next grade's
responsibilities, other than leading a team while below senior, in their actual
work, read from the same delegation records as S; the count SHALL restart after
a grade change. Entering senior or expert SHALL also require the evidence the
guidelines name. Years, calendar time, and a single high score SHALL NOT replace
any of this evidence.

#### Scenario: A member is proposed for 高级

- **WHEN** a promotion to senior is reviewed
- **THEN** the record shows, in each of at least two different pieces of work, a
  method the member designed that another person adopted, that ran a full cycle,
  and that held when conditions changed; the methods need not be the same
- **AND** it shows, at least once, that the member predicted, before the result
  was known, where a piece of their work was most likely to fail, that the
  result bore the prediction out, and that another person used the member's
  conclusion directly
- **AND** after the first year of use, the department reviews how many
  consecutive periods promotion requires.

### Requirement: Hiring reads the same grades

A grade's description SHALL be the bar for hiring at that grade. Interview
evidence SHALL set the entry grade; interview scores SHOULD be read against the
target grade and SHALL NOT convert into a tier. The first tier SHALL come from
the first period in post.

#### Scenario: A strong candidate is offered an S at hiring

- **WHEN** an interview panel proposes an S for a candidate
- **THEN** the candidate joins at the grade the evidence supports, with no tier
- **AND** the first tier comes from the first period in post.

### Requirement: Hiring may weigh declared qualities

Hiring MAY also weigh qualities that growth in post cannot be counted on to
supply. Such qualities SHALL be declared in writing for the role before its
interviews begin, SHALL be read from recorded evidence of how the candidate has
worked, and SHALL bear only on whether to hire, beside the grade's description
and never in place of it, setting neither the entry grade nor a tier.

#### Scenario: A candidate meets the grade but lacks a declared quality

- **WHEN** a candidate's evidence meets the target grade's description but
  shows no sign of a quality declared for the role before the interviews
- **THEN** the hire may be declined on that quality, with the evidence read for
  it recorded
- **AND** if the candidate is hired anyway, the missing quality neither lowers
  the entry grade the evidence supports nor sets a tier.

### Requirement: A confirmed tier is told in person

The decision owner SHALL tell the member in person the confirmed tier and the
records it rests on, and SHALL go through with the member the next step the
tier points to.

#### Scenario: A tier is confirmed

- **WHEN** the decision owner confirms a member's tier for a period
- **THEN** the decision owner tells the member in person the tier and the records
  it rests on
- **AND** goes through with the member the next step the tier points to.

### Requirement: Next-grade responsibility follows shown willingness and ability

A responsibility that the next grade's "Responsibility it can carry" adds, for a
chief member one beyond the chief row, SHALL be delegated only to a member who
has shown willingness to carry it (agreement, and of their own accord a request
or work of that kind) and ability (the member's work records show the capability
it needs), as the authorized owner judges, without A's evidence rules. It SHALL
apply from the first period declared after the edition that publishes it.

#### Scenario: A member asks for a responsibility the records do not support

- **WHEN** a member asks to take a responsibility the next grade adds, but the
  records of their own work do not show the capability it needs
- **THEN** the authorized owner does not delegate it
- **AND** the request shows willingness only; ability still has to show in the
  records.

#### Scenario: The ability shows in a period read B

- **WHEN** a member has of their own accord taken up work of the kind a
  next-grade responsibility involves, the records of one piece of their work
  show the capability it needs, the member agrees to take it, and the period
  was read B
- **THEN** the authorized owner may delegate it
- **AND** an S read from that delegation still does not require A.

#### Scenario: A member shows the ability but no sign of willingness

- **WHEN** a member's records show the ability, but the member has neither asked
  for the responsibility nor taken up such work of their own accord
- **THEN** the authorized owner does not delegate it, even if the member agrees
  when it is offered
- **AND** the member's willingness can still show later, when the member asks
  for it or takes up such work of their own accord.

#### Scenario: A delegation was made before the rule took effect

- **WHEN** a responsibility was delegated before the first period declared after
  the edition that publishes this rule
- **THEN** the delegation stands as it was recorded
- **AND** S and promotion read it as before.

### Requirement: The delegation record names what the judgment rests on

For a delegation the rule above covers, the authorized owner SHALL name in the
delegation record the member's agreement and the records each judgment rests on,
citing no tier. No one reading S or a promotion SHALL re-judge the member's
willingness or ability; a delegation record that lacks these items SHALL be the
authorized owner's lapse and SHALL NOT change how S or a promotion is read.

#### Scenario: A delegation record names no agreement

- **WHEN** assessors read S from a delegation the rule covers whose record does
  not name the member's agreement
- **THEN** they read S from the delegation, its full cycle, and its users'
  record of value, as before
- **AND** the missing record is the authorized owner's lapse, not the member's.

### Requirement: An attempt before delegation is not a delegation

Before delegating a next-grade responsibility, the authorized owner MAY let the
member attempt it in L0 work, within the limits that hold at the member's own
grade. The authorized owner SHALL record the attempt; its records can show
willingness or ability, but it SHALL NOT count as a delegation, give an S, or count as a
responsibility carried for promotion; otherwise it SHALL be read like any other
work of the period.

#### Scenario: An intermediate member tries a senior responsibility

- **WHEN** an intermediate member leads one platform module in local, reversible
  work without an external commitment, as an attempt
- **THEN** the authorized owner records the attempt, which gives no S and does
  not count as a responsibility carried for promotion
- **AND** its records can show the ability on which the authorized owner later
  delegates the responsibility.
