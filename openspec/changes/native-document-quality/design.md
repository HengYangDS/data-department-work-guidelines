# Design

## Context

This Change begins from edition 6.1.1 at
`1a9d69448e9221f15a0dbe978cab2ed98dc95510`. That source split English checks
across CSpell, textlint, write-good, and local terminology rules. Textlint also
parsed decision content and license sections, so replacing the prose command
alone could not retire it.

The retired guideline blob is `ce3d090be258e65534781769e3e2fd5ab7439ef8`. Its
numbered duties, actor and authority boundaries, qualifications, and evidence
limits are comparison inputs, not current authority. The prior comparison
([GitLab][baseline-review-gitlab] · [GitHub][baseline-review-github]) is an
index to those clauses, not certification of equivalence.

The complete pre-consolidation design is preserved at
`fd54e2eb2403a7edeb78498cd943a346229212e4`, path
`openspec/changes/native-document-quality/design.md`
([GitLab][previous-design-gitlab] · [GitHub][previous-design-github]). It
retains dated diagnoses, review boundaries, and rejected approaches. Current
task actions, completion checks, and checkbox state belong only in
[the task checklist](tasks.md). Original execution results, review coverage,
and acceptance evidence stay with their producers; Git history remains
unchanged.

## Goals / Non-Goals

Deliver useful English work guidance grounded in applicable instructions,
verified facts, and current department needs. Retain binding duties and justify
changes or removals; preserving every earlier clause is not the goal. Give
each quality concern one native executable owner, each configuration one
semantic owner, and local/offline execution a complete source-bound supply.
Publish coherent signed source and frozen bytes independently on both Forges.
Retire replaced implementations and proved-disposable residue together with
their migrated consumers.

Do not create another lifecycle, private scope, evidence ledger, installer,
retention controller, universal meeting, mobile site, or staged adoption trial.
Credentials, selected models, active services, and foreign lanes are outside the
migration. Local checks cannot certify accepted shared-product behavior,
whole-guidance equivalence, historical execution, or actual team use.

## Decisions

### Review original duties at seven topic owners

Use the retired source to find omissions; it is not current authority or a
restoration target. Read each original clause and the complete current topic,
including chapter introductions, diagrams, action cards, templates, and final
checks outside numbered subsections. Compare actor, action, obligation strength,
permission, condition, authority, evidence, escalation, and revisit limit. Keep
applicable duties intact. Explain every replacement, change, or removal in its
existing clause disposition from current instructions, verified facts, and
department needs. Unexplained loss fails review. Native prose quality, source
hashes, and heading counts establish neither semantic coverage nor a complete
review.

Review the current topics for substantive fitness, not just correspondence with
the retired text. A duty needs applicable authority, a current work purpose,
clear conditions and actions, and proportionate cognitive and maintenance cost.
Keep, clarify, merge, replace, or retire it on that basis. The seven-topic layout
does not establish that its contents are sound. A model, form, review schedule,
or writing technique does not become mandatory because an early draft used it.
Keep the disposition at the existing review owner rather than adding another
policy or progress ledger.

Each duty belongs at its point of use. The charter owns authority and hard
boundaries; the other six topics own their task-specific judgments and actions.
The [guidance requirements](specs/guidance-discovery/spec.md) define the full
observable contract, including cadence, data responsibilities, and adverse
cases. The task map routes readers to those owners rather than restating their
rules. This keeps a correction from creating competing policies.
The [quality](specs/quality/spec.md) and
[repository-governance](specs/repository-governance/spec.md) deltas cover the
executable checks and governance boundaries.

The common data-quality contract covers acquisition, production, analysis and
modeling, data science, platform engineering, infrastructure, product governance,
and operational delivery. Preserve each role's responsibility; the shared
contract is not a transfer of professional judgment or authority. Feedback
revisits the value hypothesis, data meaning, and quality assessment without
granting a new use.

Ground operational guidance in quantitative data work and stated department
responsibilities. An illustrative example explains a condition; it does not
establish a real incident or authorize work outside that remit. Incident
containment addresses invalid downstream results, data-production failures,
permissions, and compliance. Organizational protection for members who expose
problems is a different management duty. Do not carry a generic physical-safety
scenario into data incident response merely because it appeared in earlier text.
This is a correction to the current scope, not certification of the old wording.

State the core meanings of fidelity, clarity, and elegance before their
applications. Fidelity preserves intended meaning without distortion; clarity
begins with accurate understanding and conveys it clearly and fluently; elegance
concerns expressive beauty, aesthetic judgment, taste, and artistic and cultural
refinement suited to the subject and audience. Precision, restraint, concise
wording, and visual structure are techniques, not substitute definitions. The
inherited restriction of elegance to accuracy and restraint must yield to the
user's explicit aesthetic requirement. This corrects the guidance rather than
certifying the old wording as complete. Do not add philosophical definitions or
concepts absent from the guidance; source checks cannot certify aesthetic quality.

Preserve the reason a decision waits: missing information and a timing condition
are different gaps, and each needs a resolution action and revisit time. Review
should expect every task to meet its commitment and hard boundaries, not require
an exceptional outcome from every task. Keep these duties at the decision and
evolution topics rather than adding another checklist or review ceremony.
Problem framing states the comparison baseline. Agent execution builds the
smallest sufficient model before expanding detail; neither a vague present-state
label nor a longer list substitutes for these original duties.

Independent reviews cover fixed source, not a moving summary. Review all
original numbered subsections and surrounding groups, then challenge the revised
duties with concrete adverse cases. Earlier no-finding judgments remain dated
evidence when a later counterexample corrects them. A source-based editorial
crosswalk is not an automated equivalence proof. Keep reviewer coverage and
failed routes with their producing evidence; mark only the corresponding task's
observed completion. Do not invent a committee quorum or another meaning
validator.

### Give native quality concerns one owner

Dependency policy, complete native audit evidence, and its bounded approval live
in `tools/docs/dependencies.mjs`, not the CI topology checker. Audit tests share
one fixture and separate policy, execution, and evidence duties. The public test
command discovers all Git-selected `tests/**/*.test.mjs` inputs, excluding fixture
modules; native Node retains two workers and the existing deadline. Move callers
directly to the responsible module rather than retain a compatibility export.

The official OpenSpec report consumer lives in `tools/docs/openspec.mjs`, not
in process and source-selection utilities. Its tests keep telemetry, native
root identity, complete findings, and the real official diagnostic journey
together. The general runtime has no compatibility export.

Decision validation lives in `tools/docs/decisions.mjs`; configuration and
reader-route checks keep their own governance owner. Source tests group metadata,
selection, and links separately; Markdown semantics and spacing, native formatting,
prose diagnostics, and process execution have focused suites. Shared fixtures
retain their original source and cleanup behavior, and the public test command
discovers the complete hierarchy without loading fixtures as tests.

The offline-tool CLI selects the existing modes; it does not re-export a library.
Artifact validation, native npm binding, bundle construction, cold installation,
and Forge acquisition each have a module under `tools/ci/offline/`. Tests follow
those responsibilities and share their original fixtures. Preserve native
diagnostics, license notices, reservations, cleanup, and exact source binding.
Cold commands must load before dependency installation; the native Markdown
parser remains confined to build-time license inspection.

Native supply tests separate platform selection, installation, transport, and
cache ownership. Governance tests separate profile, configuration, contributor,
and reader journeys; Changelog tests separate grammar, tags, release selection,
and peer navigation. Shared fixtures retain their original declarations and
cleanup. The full test command discovers each focused suite and excludes the
retired monoliths and fixture carriers.

#### Source selection and observations

The existing source verifier reports its real repository, commit and tree,
tracked-change state, Node version, platform, process architecture, observed
host name, and mounted workspace capacity once. Use
Node's native filesystem and OS interfaces, exact integer byte counts, and the existing
bounded Git executor. Propagate native read errors. This is job-time observation,
not VM identity, isolation, throughput, or a capacity admission threshold; runner
qualification remains with its owner. Add no diagnostic controller or proof gate.

Git supplies tracked and non-ignored candidate source. Directory names do not
waive checks on selected source beneath normally ignored paths; ignored
untracked state remains excluded. Current prose and link selection preserve the
official archived-Change boundary. Formatting and native lint retain their
historical-format controls.

#### Prose and native Markdown checks

Vale owns spelling, repeated words, selected terminology, and diagnosed concise
or stock-phrase defects. Native policy and vocabulary own selection; the current
caller supplies explicit source, verified binary, and native arguments. Accept
reviewed domain terms and normal inflections narrowly. Keep misspelled
near-matches and real negative examples; no wildcard baseline or inherited
blacklist replaces judgment.

Reject a native prose finding before unrelated Changelog history and official
OpenSpec execution. A known refusal does not need 39 Git starts before it can
return. The successful path still runs every declared check and distinct native
ancestry operation; the existing failure-order regression guards that boundary.
This reduces demonstrated duplicate work on refusal, not the full test scope,
and does not establish the unique cause of a hosted timeout.

The two native style rules carry their own examples. Official Vale coverage must
fail when a loaded rule no longer matches its diagnosed defect. Project-level
tests retain Markdown, configuration, real invocation, and warning controls.
Rule coverage does not establish factual or semantic accuracy.

Markdownlint core reads the single concern-local TOML through its public
configuration API with the existing TOML parser. Native ordinary configuration
objects retain rule options and comment behavior. Git-selected literal filenames
need no CLI2 glob/discovery layer; preserve native filenames, line numbers, rule
IDs, details, duplicate-heading rules, and width checks.

Native Markdown tokens identify actual quality-control comments, DR structure,
and license sections. Reject real Vale suppression controls, including nested
or wrapped comments, without rejecting code or explanatory prose. Native
formatter ignore controls may preserve byte-exact examples. The shared
implementation has one owner; the prose caller does not copy its parser.

#### Formatting and semantic preservation

Prettier's public file-information and configuration interfaces select supported
Git source regardless of usual code directories or ambient ignore files.
Unsupported source formats fail explicitly. Prettier owns supported code,
Markdown, JSON, YAML, and quote structure; dprint's format-only TOML Wasm plugin
owns TOML through its public formatter interface. Keep exact locked supply,
syntax/configuration diagnostics, comments, key/array order, and meaningful
multiline bytes. Missing supply cannot fall back to a raw scan.

Use one reader-block separator. Treat a list as one parsed container: preserve
tight items and nested blocks, and retain one semantic separator in loose or
multi-paragraph items without making every item loose. A fence alone does not
make a list loose. Separate-list boundaries retain their meaning. Prettier alone
owns Markdown spacing, including quote separators and container layout; native
Markdown lint retains non-spacing checks without overruled formatting or a
second spacing verdict.

Remove the replaced remark bridge, its unused dependencies, and
the formatter-comment vetoes in the same migration. Vale comment controls remain
invalid because they suppress the governed prose checks, not formatting.

Verify the public fix and check commands on the same Git-selected inputs and
an unchanged second fix pass, including nested quotes and byte-exact examples
protected by native ignore.

Keep the general text owner's English and justified plain-text hygiene. Remove
duplicate raw scans of Markdown, source code, and structured data. Meaningful
blank lines inside fenced/indented examples, strings, scalars, and nested
literals remain data, not padding.

The known-vulnerable Taplo binary is not added. The format-only TOML plugin
requires no installer or host imports; its native Wasm API supplies the complete
original MIT notice. Verify that notice against the locked identity and complete
grant without fabricating a sidecar or claiming general safety.

Each formatting attempt creates one fresh native TOML formatter for file matching
and output. Standalone target discovery retains its native default acquisition;
there is no cross-attempt cache. Native diagnostics, preservation policy, parsed
data comparison, source selection, and process deadlines remain unchanged.

### Choose the reading form by the question

#### Task routes and topic hierarchy

The task map groups related questions under direction, data and delivery, and
collaboration. Link each topic beside the decision it supports rather than
separating question, title, and reading outcome across a comparison table.
These groups aid discovery; they neither prescribe a workflow nor move a rule
away from its seven existing topic owners. Keep repository maintenance in a
separate final section. Inspect the whole page, not only the linked labels.

Separate each task-map destination from its related reading through native
nested lists. Give urgent failures an immediate route and escalation its own
entry instead of appending them to routine improvement. Keep fidelity, clarity,
and elegance as individually navigable subsections; separate each aim from its
editing practices without dropping a sentence or reducing elegance to polish.
Give important updates their own subsection and route both entries directly to
its conclusion, basis, decision request, and next action; purpose classification
stays available without becoming a detour. Inspect the actual Forge reading
measure before changing a preview width; local CSS is a review aid, not shipped
style or hosted acceptance.

Compose each topic around the reader's next decision. Keep its use statement
short, then state the stop and verification boundaries in a distinct paragraph.
Give long sections meaningful subheadings instead of relying on emphasis or
additional padding. Place an example beside the practice it illustrates. Keep
table rows when readers need to compare the same properties; use a list when
they need to identify duties. Move edition and stewardship detail after the
charter's work rules. Preserve each actor, condition, responsibility, claim
limit, and referenced section anchor. These are reading choices, not new policy,
roles, approvals, or proof of aesthetics. Inspect complete current-source pages
and follow member and Agent paths before recording the editorial judgment.

Route the task map and topic openings to the decisive section, not only the
page title. A link naming admission, completion, decision-document order, or
readiness must land on that subject's actual owner. Move completion and durable
admission ahead of their supporting reference tables; preserve the complete
conditions and qualifications. Expose compound action groups only where they
help the next decision, rather than turning every paragraph into a checklist.
Keep the market-history example explicitly illustrative, with a conditional
bounded conclusion and next verification action, not an implied incident,
permission, or adoption result. Check these reader journeys against parsed
links and complete rendered sections.

Expose required inputs and conjunctive admission conditions as short lists at
their topic owners. Give completion a peer heading rather than burying it under
the evidence comparison. Separate existing actors' emergency and management
duties without adding roles or authority. The list form does not make any
required condition optional or enlarge a limited-use permission.

#### Contributor and governance procedures

Keep tool acquisition mechanics with the existing supply procedure in Contributing.
Governance links to that owner and retains artifact identity, authorization,
qualification, and retirement boundaries. Preserve the original credential,
cache, extraction, and diagnostic duties when moving their instructions; do
not create a second supply page or policy.

Keep the six release stages as numbered native subheadings in Contributing,
with a short task index to its existing procedures. Separate supply inputs,
source proof, release-cut identity, tag admission, publication, and independent
download checks without changing their instructions or sequence. This takes more
vertical space than one long list but gives each stage a navigable boundary.
Separate execution observations, official reports, artifact scans, project-lock
scans, retained downloads, and local evidence at their current owners. Agent
instructions use distinct paragraphs for modeling, safe mutation, verification,
and interruption rather than a single compound block. These changes add no
policy, procedure owner, permission, or acceptance claim.

#### Work examples and whole-page review

An ordered list explains the working loop. The existing data-stage table puts
use decisions beside their evidence. Neither needs a second diagram that
repeats the same sequence. Retain every stage, return condition, judgment, and
authority limit when removing those duplicated views.

Human–Agent collaboration needs a clear account of who delegates, executes,
returns evidence, checks the work, and accepts it. The role table defines each
person's powers and retained duties. Four ordered steps explain the handoff and
the unmet/met acceptance branches without repeating the table as a sequence
diagram. People retain direction, authority, and responsibility; an authorized
acceptor may be the task lead when authorized. The reading form creates no new
role, permission, or acceptance ceremony.

Keep complex analysis steps readable as modeling, observations, hypotheses,
and conclusion. Separate coaching alignment, decision review, and the next
improvement; group a handoff by work, verification, and limits. Split long
examples at the change from facts to containment to a decision request. These
choices increase vertical space but expose the judgments a reader must make;
they preserve the existing instructions and add no required carrier or stage.

Keep a member's output check beside the shared execution and acceptance steps;
place Agent execution and parallel work in their own peer section. Give coaching
and controlled shared/production data changes direct task-map routes to their
existing rules. Show full source checks before conditional runtime and native-tool
preparation in Contributing, without hiding prerequisites or acquisition limits.
Represent the charter's existing authority priority as an ordered list; its
waiver and fact-authority limits remain binding. These forms change navigation
and reading order, not powers, procedures, or acceptance.

Keep the root reading action immediately after its purpose. General
delivery-risk review and management duties are peers of coaching and cadence,
not their subtopics. The three writing aims stay together; decision-document
order and sending review have separate peer sections, with reordering and
appendix limits beside the order they qualify. Place pre-action and completion
gates before the working-loop reference. Keep minimum duties apart from the
conditional exceptional-performance standard, with its applicability limit
beside it.

Keep documentation-editing duties outside the source-check procedure in
Contributing. Separate download staging, cache publication, cleanup,
child-process controls, and archive extraction into their existing semantic
boundaries.

Link the OpenSpec entry to accepted requirements and the current proposal,
design, and sole task ledger. Keep completed-source retirement obligations at
the retirement owner rather than under decision form, and give the proposal's
source-review item distinct paragraphs for clause review, prevention and
coaching, and review-cycle limits without splitting its obligation.

Preserve each original sentence and anchor when moving it. Actual rendered
composition, not heading-level tests, determines whether the reading form
improves.

Use a diagram only when its relationships are clearer than the corresponding
steps or table. Keep any editable diagram source beside its authoritative rules
and complete text equivalent; use native grammar rather than private CSS or
manually positioned arrows. Inspect the complete rendered section and actual
peer reading routes at desktop widths without inferring screen-reader acceptance
or improved team outcomes. Derived review artifacts belong to ignored `build/`,
not a second published diagram source.

### Keep configuration with its consumer

`.config/checks/` owns native check policy, `.config/supply/` owns the single
native-tool manifest, and `.config/release/` owns frozen artifact identity.
Executable rules stay at their existing implementation owner. Contributing owns
setup, fix/check, commit, and release procedures; governance owns authority and
acceptance limits. The configuration README explains the declared native rules,
including spacing and prose controls. Link to these owners rather than repeat
policy or implementation details in each route; this adds no registry, rule, or
progress ledger. Preserve existing anchors and release-step dependencies during
editing, then review complete before/after source for lost obligations.

Native `.gitignore` owns shared editor and Finder exclusions. A fresh repository
with isolated Git configuration and an empty `info/exclude` must exclude those
untracked files while preserving tracked guidance. Do not treat this host's
Git-common exclusions as contributor policy or add another selector.

Keep original images, diagrams, and media in `assets/` when an actual reader or
product uses them. Program-consumed non-code inputs may need `resources/`.
Native settings stay in `.config/`; reproducible renders and bounded local work
stay in ignored `build/` subdirectories. ETHOS's `system/` carries its machine
contracts; adopters do not need to copy it. Create directories for real content
and named consumers, not to complete a template.

Source ownership and package inclusion are separate. A native package may
project selected canonical files into its resource tree while preserving their
source hierarchy and loading contract. That publication closure is not another
source authority or a requirement for a root `resources/` directory. Any
executable resource remains code governed by the supply and execution boundary.
Do not keep a source copy or alias after its canonical owner moves.

ETHOS's resource and asset contract is pending integration. Qualify its accepted
source and installed consumer before moving this repository's supply or bundle
inputs. Update imports, package inclusion, tests, contributor routes, CI, and
offline loading together; verify exact bytes and retire the old paths in the
same migration. Do not copy schemas, add empty scaffolding, keep aliases, or
move obsolete records into a new directory.

Prettier and lychee read native TOML; Markdownlint and dprint receive parsed
values through each tool's public configuration interface. Vale requires INI,
YAML styles, and plain-text
vocabulary. The cold installer reads supply and release
JSON before npm dependencies exist. Keep those native formats rather than
introduce TOML converters, bootstrap parsers, package-embedded policy, ambient
overrides, or parallel records.

Migrate source, tests, commands, contributor guidance, and Change references in
one batch before removing the mixed old directory. Repository placement checks
guard this repository's topology; they do not copy the ETHOS product schema or
add a proof gate.

### Keep decisions durable and executable evidence at its producer

DRs retain stable unique IDs, lowercase filenames, matching titles, accepted
metadata, and exactly five ordered root sections with readable content. Native
tokens reject added/nested headings, code blocks, task markers, and execution
content under any wrapper. Whitespace, thematic breaks, and reference
definitions do not make an empty section meaningful.

Use own properties for command classification so ordinary rationale beginning
with an inherited JavaScript property cannot crash. One pinned non-evaluating
shell lexer supplies quoted words, operators, globs, variables, and comments.
Preserve glob objects as operands and recognize supported literal, variable, and
end-of-options invocation forms. Read no ambient variables and execute no
inspected text.

Bare evidence paths, meaningful links, ordinary interpreter prose, decision
lists/tables, and quoted rationale remain valid. Recognizing supported native
operators does not parse every shell dialect or a complete here-document.
Editorial review still owns durable reasoning and unsupported language cases.

A missing DR sequence number, command change, release, or implementation result
does not require a new decision. The two current records retain their accepted
choices, actual dates, consequences, serious alternatives, and revisit limits.
Move transient readiness and acceptance narration to its Change or producer; do
not soften the decision or add task-report sections.

Current filenames and relation descriptions use the accepted topic name. Moving
DR-0001 to `dr-0001-human-ai-collaboration.md` preserves its stable subject,
numbered identity, decision date, and reasoning; update the current incoming
index link without an old-path alias. A descriptive path is not a second
decision identity.

### Resolve reader routes and links from their native meaning

Use the locked native Markdown compiler and existing HTML parser to inspect
actual GFM anchors. The engine owns reference-definition precedence and Unicode
identity. Code, comments, escaped examples, unused/shadowed definitions,
unlinked images, and unresolved references cannot supply a reader route.

An anchor needs readable text or descriptive linked-image alt text. Whitespace,
invisible format characters, and optional titles alone do not label a route.
Preserve emphasis, legitimate titles, references, character decoding, relative
normalization, and first-definition semantics. Read the first visible topic
paragraph for its cue; preserve one task map and reject repeated actual routes.

Use the official GFM table syntax and HTML extension shared by the native
consumers. CommonMark-only compilation can count links that the Forge table
renderer discards. Preserve escaped pipes and reference links without local cell
splitting. One direct locked engine version and native npm overrides bind
consumers; no second parser or renderer is introduced.

Lychee still owns extraction, existence, fragments, and explicit online checks.
The existing link owner also binds each local target to Git-selected source
within the repository. Check requested and resolved identities so ignored
aliases cannot borrow a tracked target, and tracked aliases cannot borrow
outside files or caches. Preserve source directories, encoded paths, and
delivered internal aliases.

Converted HTML is syntax evidence, not whole-document visual qualification.
Inspect actual task tables and reading routes when their presentation changes;
record the exact surface without claiming universal reader understanding.

### Preserve native execution and complete validation evidence

#### Official reports and source requirements

The official OpenSpec command owns validation and lifecycle. Its consumer checks
the complete native report: actual resolved root, report version, unique typed
item identities, issue arrays, and counts for both categories selected by
`--all`, including empty categories. INFO, WARNING, ERROR, incomplete reports,
totals-only results, standard error, and wrong roots fail while their original
diagnostics remain visible.

Captured Vale reports and lychee extraction select the existing strict
standard-error behavior. Preserve the native result before refusal and stop
dependent link checks; an otherwise valid report cannot hide an unapproved
process warning. Do not change native report formats or rerun tools for cleaner
output.

Only the OpenSpec child's official telemetry option suppresses offline
telemetry/update requests. Remove inherited case variants before setting that
value; preserve parent environment and global settings. Exercise both actual
child selection and the pinned request behavior of the CLI.

Before official synchronization, rebuild every changed capability through the
official merge and validator. Resolve all diagnostics, including long
requirement statements, without waivers. Keep concise obligations with their
existing scenarios; do not drop an actor, permission, or counterexample to
meet a size check. An already-removed requirement is not a pending deletion:
retain its original Git evidence and remove the redundant current delta.

#### Same-attempt diagnostics

The existing process owner retains command identity, native cause, exit status,
signal, standard output, and standard error on creation failure, timeout, or
nonzero exit. Replay piped diagnostics once across capture and strict modes.
Attach a cause only when a native error exists; exit-only refusals keep their
shape. Preserve missing-command/timeout code and path.

Timeout evidence must match the original attempt, including termination before
output. A one-second fixture deadline cannot require fixed progress text that
the child never emitted. Non-timeout cases keep exact expected text; capture
modes, diagnostic counts, deadlines, and single execution remain unchanged.

#### Isolated tests and command startup

Native npm admission fixtures resolve the selected CLI once, reuse the existing
isolated npm environment, and retain every child status, signal, native error,
and partial stream before asserting rejection or success. A missing status is
not a native refusal. Keep install, `ci`, run, allowed effects, and their original
deadlines; qualify the hosted Windows journey rather than infer its failure's
cause from an assertion that lost the process result.

Each test establishes its own filesystem prerequisites. Source-link fixtures
create their ignored parent; concurrent-install fixtures model the regular
exclusive-copy target; format/lint fixtures carry the source Git ignore policy.
Git configuration isolation supplies an owned regular empty file, not a
runtime-specific null device that another native consumer may not accept.
Native filesystem resolution compares Windows short aliases without waiving
wrong-root rejection or registering dependency junctions as source. Git-failure
fixtures confine discovery to their own repository, even in cold scratch beneath
another worktree; preserve their native errors and cleanup.

Git-failure assertions observe the same native child result. Require its failure
status and complete unchanged diagnostic, not language-specific wording. Do not
force a locale, rerun Git for a comparison, or discard standard error. Retain
the original localized cold-verification failure.

The complete discovered standalone test inventory uses two workers and the
existing outer deadline. Batch only independent native inputs; reject known
source defects before unrelated prerequisites, while valid source still runs the
full graph. Narrow telemetry tests call the real invocation owner rather than
repeat unrelated repository setup. No case or assertion is dropped.

Load quality modules at their selected command, not at every CLI startup. The
test entry discovers all standalone tests through native Git without loading
unrelated document, formatter, CI, or bundle checks first. Complete verification
still executes every declared check and the same test inventory. This removes
unnecessary startup dependencies; it does not prove a runner is quiet or repair
resource contention. Qualify hosted timing separately with the original failures
and unchanged worker count and deadline.

The public prose/integrity regression uses a compact native Git repository,
the actual executable and policy bytes, and positive source with complete local
links. It exercises both commands, ignored and force-tracked source, every
missing anchor, repair, and cleanup without cloning unrelated history or
rechecking the whole document corpus. The full repository verifier separately
checks all actual source. A smaller fixture must not narrow that selection or
replace native Vale, lychee, or Git with a fabricated report.

Native format and lint fixtures likewise keep executable, policy, and dependency
carriers present but outside their temporary Git source inventory. Every explicit
sample, ambient-ignore counterexample, literal, archive input, and force-tracked
source remains selected. Force-track the formatting fixture's observed Markdown
TOML policy so its unchanged-byte assertion still exercises a selected source.
Native Git inventory assertions bind each fixture to its declared inputs.

#### Native history resolution

Resolve the complete Changelog reference selection in one native Git
`cat-file --batch-check` call with native line-delimited input and output. The
existing reference grammar excludes control characters, so the default batch
protocol needs no newer Git option or raised runtime minimum. Require one
valid commit observation per selected reference, then keep native
`merge-base --is-ancestor` for every distinct resolved pair and exact tag/HEAD
identity. Missing objects, incomplete output, non-commit types, and native
diagnostics fail. The existing process owner supplies stdin without a shell;
there is no custom ancestry graph, history cache, or relaxed deadline.

### Supply exact tools without a second installation plane

The guidelines are directly readable; members and Agents need no repository
software installation. The optional offline bundle is a maintenance toolkit
for quality checks, not an installable guideline product. ETHOS remains a
separate installed governance dependency.

#### Runtime and compatible assets

Source and offline workflows configure Node through one explicit version input.
They resolve the latest stable release in the declared major and disable
automatic package-manager caching.
The existing CI owner rejects alternative version-file inputs and undeclared
setup options. Require an immutable upstream action commit, then read and install
npm from its native declaration; an action's interpreter is not the selected
project runtime. Preserve complete upstream advisory evidence and assess the
actual configured path rather than treating a newer action as vulnerability-free.

Select the native tool asset independently of the Node process architecture.
Prefer a declared exact-platform asset; on Windows ARM64 only, use a declared
pinned x64 tool when no ARM64 asset exists. One selection function at the existing
runtime owner serves the installer, managed-cache identity, and offline bundle.
Cache identity and test fixtures use that selected asset, not the Node process
architecture. Keep supply and verification in the same selected process
environment. Do not duplicate asset pins or claim a new native ARM64 binary.
The host's native Node may launch x64 tools under Windows emulation; actual source
and offline jobs must qualify that combination and timeout behavior before it
is accepted.

Supply and host qualification are distinct. The manifest carries macOS x64
assets, but the declared CI matrices do not execute that ABI. Windows ARM64
runner acceptance records the actual host, Node-process, and tool
architectures, and qualifies their combination under the [tool-supply
boundary](../../../docs/governance/ethos.md#tool-supply-and-offline-execution).

GitLab shell jobs use original Mise with a project-owned configuration under
`.config/supply/` and its native six-platform runtime lock. Native read-only
templates obtain the Node compatibility line and exact npm version from
`package.json`; the npm backend checks the selected archive's SHA-512 before
installation. Select the configuration with the native project filename setting,
not its global config override. Run supply and verification commands through
`mise exec --locked`. Late native tool-path evaluation places the selected npm
ahead of Node's bundled npm, respecting the Windows native prefix layout.
This is process-scoped tool selection, not a new installer or a machine PATH,
service-account, or VM-isolation change. Keep existing review and protected
identities separate and preserve the complete verifier and project resource.

Windows jobs append the OS-native machine Path to their inherited process Path
before resolving the existing Mise application. Inherited entries retain their
priority; no installation directory is encoded in repository source. Record
the resolved application, its version, and the execution identity before the
unchanged locked installation and verification commands. This bounded shell
entry does not write the registry, change the service account, install a second
Mise, or relax isolation. Actual protected and offline jobs must establish
whether stale service environment caused the original missing-command failure;
local pipeline checks alone do not confirm that hypothesis.

Cold checks receive already supplied tools; they neither install Mise nor
acquire a missing runtime. Qualify the actual Windows ARM64 process and all
tool combinations before claiming platform acceptance.

#### Bound inputs and atomic installation

The existing native manifest owns versions, host/ABI assets, sizes, digests,
version output, and original notices for Vale, lychee, and OSV Scanner. Native
raw binaries and archives use that same supply owner. The bundle carries the
complete npm cache, every declared native asset, and upstream notices, bound to
edition, Node major, full package manifest, lock, and native supply.

Local installed or locally supplied verification needs no remote service. GitLab
uses its own project registry and CI identity; GitHub uses its independent
declared acquisition route. Refuse missing input or wrong bytes before
extraction/execution rather than fetch a substitute. Do not forward credentials
across redirects or providers.

Each acquisition verifies an exclusively owned temporary output before native
exclusive publication. A concurrent call may reuse a verified target but cannot
overwrite or remove it. Reject linked managed parents, binaries, or archives
before remote access or staging. Respect repository confinement and native
Windows casing; preserve an existing binary's permissions. These checks do not
claim protection against hostile same-user replacement after inspection.

An exclusively published candidate has already passed its pinned supply and native
version checks. Link that complete candidate atomically within its destination
directory; do not expose a partially copied final entry. Preserve its
pre-execution bytes and verify complete equality and the owned POSIX mode after
publication, rather than restart the same binary to
obtain the same version. Independently verify a pre-existing or concurrently
installed target without changing its mode. The actual audit, prose, and link
consumers still execute the installed tool. This reduces redundant startup; it
does not prove historical host-pressure causality or admit skipped checks.

Managed-cache selection verifies pinned executable bytes before running explicit
paths or PATH selections. Valid caches remain reusable, while independently
managed host tools retain their own admission. Each declared download size is a
positive bounded integer; the actual stream accepts that size and rejects one
extra byte.

Await native asynchronous cleanup of the installer's own extraction stage,
including bounded native removal retries. Failure still propagates and success
cannot precede cleanup. Cancel an unread rejected response body before HTTP
failure, awaiting native cancellation and retaining a failed cancellation as its
cause. CLI error rendering retains native causes without repeating streams.
Public GitHub download errors retain their native cause. GitLab download errors
intentionally omit credential-bearing transport details.
Keep status, success limits, digests, and concurrent output unchanged;
add no network retry, endpoint fallback, or download abstraction.

Archive extraction retains the executor's ownership through the native
no-same-owner option. Preserve hashes, confinement, notices, permissions, and
strict diagnostics instead of granting a rootless container extra capability.
Exclude/reject host archive attributes. Listing success does not prove
extraction under the actual capability limit.

#### Cold execution and hosted qualification

Keep one exact native package-manager contract. A historical multi-npm
compatibility scenario cannot compete with current exact admission. Preserve
actual npm observation, install effects, cold execution, and audit boundaries. A
fresh HOME, separate empty user/global npm configuration files, and a clean
environment establish cold execution. Deny remote connections; permit only local
connections required by the real HTTP regression.

This is a qualification environment, not an effect of npm configuration alone.
Hosted jobs install Node/npm and acquire their exact asset before offline
installation; they do not prove network isolation. The builder deliberately
installs locked npm packages online to prime its cache, but never acquires
missing native assets or notices implicitly. Its bounded npm execution uses the
existing native executor so errors, warnings, and partial output remain visible.

Resolve fixed-source review findings at the existing installer, bundle, audit,
and documentation owners, retaining every disposition and original failure by
reference. Qualify focused regressions, full source, cold installation,
exact-HEAD proof, both Forge source/offline matrices, and the actual Linux and
Windows Runner jobs. Retire qualification packages only after jobs are terminal
and their complete results are preserved. Source qualification is not a signed
Release.

Use the [source observations](#give-native-quality-concerns-one-owner) to
identify the actual process; they do not establish VM identity or isolation.
Retain original runtime observations and failed job evidence with task 2.38;
temporary diagnosis has no permanent CI owner. Do not add a controller, raise
deadlines, or replace real public-command regressions with mocks.

### Bind risk approval to the actual subject

OSV Scanner owns one complete raw scan. Preserve the exact lock, native policy,
report, standard streams, and exit status on success or failure. The scanner
receives an empty disposition for raw collection; the existing input owner
checks the original report against the exact approved development finding.
Unapproved findings, expiry, failed scans, malformed reports, and input drift
remain failures. No filtered second scan or blanket waiver is admitted.

The human approved four separate subjects: exact npm `braces` 3.0.3 development
checks and distribution; one digest-bound Node Trixie image for controlled
development CI; the pinned Vale, OSV Scanner, and npm tool group with its
hash-bound development bundle; and the five pinned Lychee 0.24.2 platform assets
for trusted local checks, controlled development CI, and identical assets in the
offline maintenance toolkit. The braces, tool-group, and Lychee approvals end at
2026-10-18 00:00 UTC. These are not production or cross-repository approvals.
The image and native tools need their own artifact evidence; the project-lock
scan cannot qualify them. Lychee source-lock vulnerability and maintenance
advisories, including aliases, are not a complete shipped-binary inventory.
Retain its full reports, asset hashes, and actual platform qualification.

Until a formally accepted and installed ETHOS successor exposes the actual
subject contract, keep this bounded compatibility at the existing input owner.
It binds the braces version and integrity to development-only paths, checks the
native finding identity, and rejects expired, withdrawn, fixed, or absent
findings until the disposition is retired. Validate the native object fields
actually used by this decision without duplicating the OSV schema. Online
qualification also observes the public npm stable release with the existing
native npm entrypoint, isolated configuration, fresh cache, and explicit online
freshness. Preserve its command, configuration, streams, and status with the
unfiltered scan. If the stable release changes, retire the disposition and
qualify the inputs again.
A clean report with no disposition remains valid after an old expiry. Source
checks do not renew artifact use or distribution authority. Migrate the actual
consumer, qualify the accepted
product behavior, and remove the compatibility in the same integration. No
private risk schema, extra gate, or permanent second policy is introduced.

For the KaTeX inherited-option finding, the native math extension selects the
patched renderer through an exact npm override. Keep the official parser and
renderer. Qualify actual Markdownlint tokens, inline and display math, explicit
trust, and refusal of inherited renderer settings. Native npm generates the
lock; functionality, resolved identities, licenses, and source-bound offline
supply still require acceptance.

Use the official Node image's current stable Debian base, not a refreshed digest
of its older distribution. Pin the full `node:<major>-trixie` variant by its
multi-platform index digest. Native repository checks need Git, which the slim
variant does not supply. Retain component findings separately from exact Runner
image admission; a current base is not a clean audit or installed Runner proof.
Image-bundled npm does not qualify the later npm upgrade.

The project-lock audit does not cover components bundled inside npm, Node,
native tools, or ETHOS. Audit actual Node, npm, and native executable components
separately with native extractors. Retain raw component and binary-symbol
reports separately; name missing coverage. Qualify each exact approval by
artifact, use, period, and producing evidence. Artifact authenticity, complete
bytes, checksums, credentials, actual function, and target-platform qualification
remain required.

Check upstream bounds, parser behavior, licenses, install effects, and raw
advisory deltas before rebuilding supply. Do not keep or recreate the removed
private risk-admission mechanism when shared ownership is integrated.

### Keep both publication peers complete and coherent

The common CI graph, platform intent, admission, quality actions, and release
qualification have one CUE owner. GitLab and GitHub are independently selectable
peers; their YAML files are generated projections, not separately authored
policy. Keep event mapping, permissions, runner selection, credentials, and asset
transport in the peer adapters. Shared actions call the same existing native
executors. Copying equivalent script lists into two CUE branches does not remove
the duplicate authority.

Use the accepted ETHOS projection contract and the original stable CUE compiler.
Generation check compares the declared source and projections without writing;
both peers reject hand-edited drift before shared quality or release work. Keep
local verification and installed offline tools independent of either Forge.
Source inputs and signed commit identity remain explicit. A single selected peer
cannot claim the unavailable peer's acceptance.

The installed product's public adopter generation and drift-check route is an
integration prerequisite, not an assumed capability. Pending that route, retain
the current executable pipeline and original failures; do not create a copied
compiler, second controller, or reader installation requirement. Replace the
duplicated repository YAML policy implementation in the same qualified batch.

Consume the shared inclusive 512-line admission at its accepted owner: code is
measured in ELOC; Markdown is measured in non-blank physical lines. Qualify 512
passing and 513 refusing without mutation. Split oversized source, tests, design,
and specifications by real semantic responsibility, preserving requirements and
test discovery. Conserved release notes stay with their versioned owner; moving
them to a catch-all history directory or excluding a required input does not
close the limit. Do not minify, hide lines, duplicate policy, or mint a private
exemption to pass. Qualification remains pending until the shared gate and the
actual source journey are observed.

Local verification/install are independent of either remote. GitLab is the
organization publication plane; GitHub is an independent complete repository and
CI/CD plane. Each must qualify its own source, Release object, downloaded bytes,
and declared offline hosts. One plane's success supplies no result to the other.

GitHub source and offline jobs select the same Linux x64, Linux ARM64, macOS,
and Windows hosts. Actual job results qualify each host; matrix membership is
not execution evidence. Branch dispatch explicitly selects a signed SemVer
release tag matching native Forge tags, events, and source. Invalid inputs or
mismatched source fail before acquisition.

GitHub source updates may proceed through native admission and that peer's
actual checks while GitLab is unavailable; qualified releases remain
distributable there. A new edition still requires both release-cut matrices.
Preserve this distinction without narrowing GitHub to a snapshot or inventing
evidence for the unavailable peer.

Keep one Changelog with neutral local version headings and clearly labeled
GitLab/GitHub history links. Native `publication.peers[].forge_repository` owns
web coordinates; do not infer ports from Git transport. Each native route
identifies the same comparison refs or oldest tag. Preserve original notes,
SemVer, dates, annotations, prepared-release, and ancestry checks.

The existing Changelog owner rejects missing, duplicate, unused, mislabeled,
credential-bearing, cross-peer, wrong-repository, and divergent-ref links.
An online link pass does not authenticate a Forge destination. The contributor
route requires each provider's native comparison response at the declared
repository, with the History row's actual base and head identities. It links
the existing four-host GitHub offline workflow rather than copying its matrix
into a new release field. Preserve the intentional HTTP deployment and keep
source bytes identical rather than add host detection, redirects, or
Forge-specific rewrites.

Preserve one signed commit graph on both peers. Native contribution merges keep
parent provenance; `accepted_ff` advances accepted and release refs to that
already proved descendant. It does not impose linear history. GitHub's
single-parent restriction conflicted with GitLab's merge policy and rejected an
otherwise admitted signed integration. Correct that property through its native
branch-protection API while preserving required checks, trusted signatures,
administrator enforcement, and the prohibition on force pushes and deletions.
Do not rewrite the already accepted graph, waive source checks, or make a
temporary protection bypass. Qualify each exact protected ref and its actual CI
after the correction. A future incompatible remote rule must be reconciled with
its repository-owned contract before publication, not discovered by repeated
pushes. Shared forge-policy parity belongs in ETHOS, not a new local controller.

Reusable peer-navigation and repaired-history admission belong in ETHOS. Consume
applicable declared peers and native reference semantics, including shadowed
definitions. Distinguish a missing link from a wrong target and an owner
notification from a correction. A repaired Forge-event baseline needs accepted
native history/publication relations; no hard-coded SHA, HEAD substitution,
private provider, or ancestry waiver supplies acceptance. Each audited affected
adopter qualifies the accepted source and installed contracts through its own
owners. Preserve complete history conservation, accepted Python evidence,
repaired-baseline contribution admission, and original-plan recovery. Require
both Forge execution and protected acceptance before retiring superseded
identity code; retain original receipts and failures.

### Schedule platform capacity without changing trust

Runnable jobs use symmetric purpose/platform names, with a review qualifier;
hidden native templates own shared source and offline steps. Keep actual runner
capabilities, exact image/native assets, timeouts, source selection, and
commands. Minimal wiring to a declared native command is not a business,
acceptance, installation, or rollback controller.

Before release, an explicit API or web pipeline on protected `dev` or `main`
may set `DDWG_OFFLINE_CANDIDATE` to the tracked bundle digest. The existing
offline jobs then fetch `offline-qualification/sha256-DIGEST` from their own
project, verify the complete frozen bundle, and run offline install plus full
verification. Source jobs are excluded rather than replayed. No new job,
release identity, acquisition controller, or host-access route is needed.
The caller preserves terminal job results and retires that exact temporary
package; formal tag/Release download qualification remains separate.

Restrict GitLab workflow, source, and offline tag routes to the shared release
`v*` tag family, excluding slash-containing tags, before tool supply. A matching
prefix still needs native signed SemVer admission. Keep project locking, tagged-only
scheduling, protected dev/main/tags, and separate review/protected identities,
accounts, workspaces, caches, and credential reachability.

Use one project-scoped GitLab resource group for Windows review,
protected-source, and offline jobs. Its identity cannot vary with ref or event.
It reserves capacity without granting trust or cross-project isolation. Preserve
full discovery, two workers, and existing deadlines. Original overlap and
saturation evidence remain valid limits when later isolated attempts pass.

Registration, polling, clone, and package traffic are separate authentication
and transport boundaries. HTTP-only GitLab's bounded risk decision does not make
a registration tunnel protect every other path. Infrastructure owners keep
runner/service changes and their failed cutovers/rollback evidence.

### Retire replaced source and downloads only after absorption

Migrate prose, decision, and license consumers before removing textlint, CSpell,
write-good, their unused graph, old policy, imports, adapters, commands, and
test interfaces. Remove CLI2 after its core consumers migrate. No optional
retired checker, compatibility parser, alternate selector, or second installer
remains. Verify the resolved graph as well as current source references.

Completed-Change copies may leave the current tree after unique-fact,
obligation, and incoming-consumer review. Preserve original Git objects, signed
tags, release notes, proof, and recovery. The reviewed ancestor archive tree
`cda4b105165ab3a788848f74a58004cbc863edd2` stays at
`1a9d69448e9221f15a0dbe978cab2ed98dc95510`; cited designs use full commit/path
links on both Forges. Returned bytes must match the original objects.

Historical records can describe differing wrapper/lifecycle ordering,
digest-edited representations, or package-manager choices. They do not establish
current rules, corruption, or independently verified historical execution.
Preserve their original bytes and identify any separately edited representation
at its producer. Do not restore retired scope, browser, shell, or
package-manager policy from them.

Tests create their own official archive fixture rather than borrow a completed
real Change. Keep future archive-path format/spacing/lint controls. Review,
recovery, and consumer migration precede deletion; no compatibility route,
history catalog, or second evidence store is needed.

Retain the latest qualified downloadable edition, one qualified rollback, and
tool packages still consumed by retained source or CI. Inventory exact native
IDs, names, bytes, digests, links, active jobs, and consumers before choosing
deletion/preservation sets. Unknown or still-used assets remain.

Retire exact assets/packages through their native Forge owner. Preserve signed
source, original note prefixes, and historical acceptance; append a dated
withdrawal and remove obsolete download links. Verify exact absence, retained
hashes, and both provider inventories. Report reclaimed remote storage only when
provider statistics confirm it. Clean owned scratch in each completed batch;
failed evidence and rollback are not disposable residue.

### Integrate accepted shared ownership without weakening the floor

Keep `docs-integrity` and `markdown-format` as the only default gates and
profile descriptors. The accepted product graph must connect document checks
to the actual native behavior prerequisite and map static/behavior axes to
their real owners. Product-native prerequisites belong to ETHOS's own
dependency closure, not additional profile descriptors or evidence forwarded
through a document command.

Consume the formally accepted schema, not prototype fields or a source-only
probe. Migrate profile, repository validator, tests, and guidance together.
Remove superseded stream-report assumptions, local format
glue, risk guards, and history identity implementations only after their
consumers use the accepted product owner.

Required native semantics, same-attempt diagnostics, complete test selection,
single execution, and subject applicability must be exercised. Syntax success
does not establish JavaScript semantics; selected Node reports can omit
unapproved runtime warnings. Product-defined scopes may jointly cover a
property, so every provider need not cover every language.

Missing/disconnected prerequisites, authored evidence, repeated execution,
unapproved warnings, report overrides, equivalent warning suppression, and
unexercised required subjects must block accepted proof. The product owns graph
validation and diagnostic interpretation; the adopter adds no copied linter,
provider, graph, or lifecycle.

Shared task-authoring diagnostics use the selected official OpenSpec template
and native Markdown structure. The official parser owns task selection and
completion; ETHOS checks the active artifact's conformance through its existing
document-quality and command plane. A successfully parsed checklist must not hide
untracked progress prose or copied results, whether outside a task or indented
beneath it. Verification commands, meaningful links, and wrapped action text
must remain valid. Keep original results at their producer and do not add
a private task schema, local duplicate validator, or default proof gate.
Qualify this shared contract in the same accepted integration before treating
guidance or an official parse as enforced admission.

The affected adopters are this repository (DDWG), AIGW CLI (AI client account
and route management), and Codex Responses Proxy (the local Responses
compatibility data plane). Qualify them against the same accepted product
source and wheel, with each actual installed binding, owned source, exact-HEAD
plan/proof, and acceptance. Version text, another repository's mixed-language
success, or a different source-admission selector cannot substitute. Keep
useful independent work moving while those integration obligations remain open.

This joint qualification is an explicit delivery requirement, not a transfer of
repository ownership. It verifies one shared successor instead of accepting
three divergent implementations. Each adopter's own Change, Work Lane, task
ledger, installer, and acceptance evidence retain authority. This Change records
DDWG integration and consumes the shared product's actual AIGW and Proxy
qualification evidence; it does not track their broader product work or
authorize writes in foreign lanes.

## Risks / Trade-offs

Native delegation reduces duplicate code but does not prove that a consumer
selects the right inputs, preserves diagnostics, or retires its predecessor.
Keep representative journeys through the actual public owner and focused
regressions for diagnosed gaps. Avoid accumulating prohibitions or fixtures that
merely restate native schemas.

Offline and cross-platform acceptance cost more than local syntax checks. Freeze
source and one bundle before the full matrix; compare actual build inputs when a
progress-only commit changes HEAD. Refresh exact-HEAD governance separately
without changing a published tag or replacing its bytes.

Editorial review protects meaning but cannot mechanically certify the complete
work contract or observed adoption. Preserve dissent, failed routes, and the
limits of each supplied snapshot. Tool coverage, a majority, a polished table,
or a shorter document does not resolve those limits.

Existing finite product gaps remain dependencies, not permission to weaken
admission or stop independent work. An authorized emergency exception is bounded
to its authorized effect with preserved cause and immediate
restoration/acceptance; it cannot patch immutable runtime bytes or manufacture a
clean proof.

Classify the final release against the currently effective contract, not the
retired draft. Clarifying a binding duty or fixing a proved omission may be a
compatible fix; adding or changing a duty requires its own compatibility
assessment. The presence of old wording does not establish that assessment.
Existing accepted releases are not rewritten.

## Migration Plan

1. Reproduce the diagnosed gap at its existing owner, preserve native failure,
   and establish a distinguishing regression.
2. Repair owner, tests, guidance, and current references together; migrate
   consumers before retiring duplicate implementation or configuration.
3. Review the fitness of every current topic and the complete retired-source
   comparison. Resolve omissions and obsolete rules through justified
   dispositions; preserve task identities and applicable commitments while
   consolidating existing artifacts.
4. Integrate formally accepted shared quality, formatting, risk, and history
   contracts. Qualify DDWG, AIGW, and Proxy at their actual installed bindings.
5. Freeze one compatible final source and bundle. Run local checks, cold
   verification, trusted signature, exact-HEAD proof, both source/offline
   matrices, independent Releases/download hashes, and every declared offline
   host.
6. Complete the final requirement/evidence audit and official spec sync. Retire
   earlier absorbed resources and exact disposable duplicates after their
   consumer/hash/native-inventory checks. Confirm archive prerequisites without
   checking off its future Git effects.
7. Archive through the official owner, inspect/sign/prove/publish the new OID,
   observe both source matrices, and natively retire this Change's Work Lane,
   any remaining proposal ref, and exact disposable residue from those
   operations.

Proposal refs are disposable publication projections. Once source is accepted on
both peers and its declared jobs pass, retire the absorbed ref through native
CAS; later work may recreate it. The active Work Lane and Change remain until
their obligations close. Ref retirement neither archives a Change nor proves
shared-product acceptance.

The official archive requires completed prerequisite tasks; evidence of its own
future commit cannot be an earlier checkbox. Those subsequent effects remain
post-archive acceptance observed through their native owners. Do not add a
second ledger, reuse old-HEAD proof, falsely close tasks, or declare the Goal
complete before publication and retirement are verified.

## Open Questions

No unresolved choice requires user input. Accepted shared-product distribution
and its authoritative adopter schema remain integration prerequisites, not
assumed implementations or reasons to archive incomplete work.

[baseline-review-gitlab]: http://4358705e2986f0965a8d07ee6cfb92c7.af4b8a395b3e1851cc5b82d01d654646.private-peer.invalid/-/blob/1a9d69448e9221f15a0dbe978cab2ed98dc95510/openspec/changes/archive/2026-09-30-work-guidance-completeness/design.md
[baseline-review-github]: https://github.com/HengYangDS/data-department-work-guidelines/blob/1a9d69448e9221f15a0dbe978cab2ed98dc95510/openspec/changes/archive/2026-09-30-work-guidance-completeness/design.md
[previous-design-gitlab]: http://4358705e2986f0965a8d07ee6cfb92c7.af4b8a395b3e1851cc5b82d01d654646.private-peer.invalid/-/blob/fd54e2eb2403a7edeb78498cd943a346229212e4/openspec/changes/native-document-quality/design.md
[previous-design-github]: https://github.com/HengYangDS/data-department-work-guidelines/blob/fd54e2eb2403a7edeb78498cd943a346229212e4/openspec/changes/native-document-quality/design.md
