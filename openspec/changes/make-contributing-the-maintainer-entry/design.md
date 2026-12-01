# Design

## Context

The proposal gives the reason and the scope. Three facts shape the approach. The retiring pages
mostly restate what already has an owner: the specifications hold the promises about SemVer, the
Changelog, release operations, download retention, runner isolation, links and prose; the
declarations under `.config/`, `.ethos/` and `system/` hold the values; installed ETHOS holds
admission, proof and publication and names its contracts in `ethos status --json`. The
2026-12-01 committee assigned each kind of statement one home
(`build/evidence/expert-committee-20261201-repo/synthesis.md`, section 三). And the department
head's plan sets the limits: Contributing at most 150 lines, the maintainer files at most 300
(`build/evidence/retrospectives/2026-12-01.md`, B3a); D6 records why Contributing exceeds 150.

## Goals / Non-Goals

**Goals:**

- One maintainer entry that leads to every boundary's owner and holds every procedure.
- Each statement of the retiring pages and of the current Contributing has one owner after the
  change, or a recorded reason to leave.
- The carriers of plan item A2 and the commit-message rule of the 2026-12-02 retrospective land.

**Non-Goals:**

- Values written in prose, and `system/gates.toml` (B3b); the specifications' size and remaining
  transport traces (B3c); topics and charter (B4).
- New promises: a statement that no owner holds yet and that is not a procedure stays out of this
  change unless the map below gives it an owner that already exists.

## Decisions

### D1. Contributing follows the maintainer's journey

Sections in order: owners, set up, make a change, check, prove and land, publish a release, retire
superseded downloads, CI and runners. Where installed ETHOS returns the next command
(`ethos status`, `land`, `publish`, `lane archive-change`), the guide names the command and says to
follow ETHOS's result; it does not restate ETHOS's contract. A value is named by its role and its
declaration is linked.

Alternative: keep a slimmer governance index beside Contributing. Rejected: an index is a second
maintainer entry, the cause the committee found (`synthesis.md`, table "治理目录").

### D2. One positive rule replaces the negations

The clauses that say what a check, host or Forge result does not establish give way to one link
to the charter's fourth boundary, "Do not claim false completion"
(`docs/charter.md#four-non-negotiable-boundaries`), in the owner table of Contributing, with the
clause that no check, host or Forge stands for another. A negation that carries a procedure the reader must follow (for
example, a broken link on the selected peer fails the release) is rewritten as that procedure.

### D3. Where each statement goes

The statement map is `build/evidence/b3a-maintainer-text/mapping.md`. Its classes and their
treatment:

| Class      | Meaning                                                    | Treatment                                       |
| ---------- | ---------------------------------------------------------- | ----------------------------------------------- |
| COVERED    | A specification, declaration or ETHOS contract says it      | Leaves; Contributing links the owner where a step needs it |
| PROCEDURE  | A step a maintainer performs                                | Contributing                                    |
| HISTORY    | What happened in a past release or migration               | Leaves; the Changelog, decision records and Git keep it |
| NEGATIVE   | Says what something does not prove or grant                 | D2                                              |
| NAVIGATION | Routes to another page                                      | Leaves, or becomes the owner table of Contributing |
| UNCOVERED  | A promise or rule with no other owner                       | Listed below with its owner                     |

The map counts 234 rows: 140 COVERED, 11 PROCEDURE, 2 HISTORY, 17 NEGATIVE, 56 NAVIGATION and
8 UNCOVERED, which are six distinct statements (U1 to U6). Contributing also lacked two procedure
steps (P1, P2). Their owners after this change:

| Item | Statement | Owner |
| --- | --- | --- |
| U1 | The Changelog names no peer, because every peer receives the same file | Contributing, step 5 of making a change: a rule for whoever writes the entry |
| U2 | Cite a file no longer in the tree by its full commit and exact path | Contributing, step 4 of making a change |
| U3 | What an authorized risk decision on a supplied artifact identifies, where it is kept, and that it covers no other artifact; the supply approvals of Mise stay with Mise | Contributing, check, starting from the source sentences |
| U4 | ETHOS audits its own release supply and publishes its findings | Leaves: it describes another product, and ETHOS's shipped documents do not say it |
| U5 | The spelling increment is temporary, until shared spelling qualifies the corpus | A comment in `.config/checks/vale/vale.ini`, beside the setting |
| U6 | A capability path names durable behavior, not a package or a task | Leaves: official OpenSpec's proposal instruction asks for a durable behavior and a cohesive boundary, not the work of a change; "not a package" follows, since a package is not a behavior |
| P1 | ETHOS reads each peer's web repository from the clone's Git configuration: `remote.<name>.forgeRepository` first, else an `http` or `https` URL | Contributing, set up |
| P2 | Review a change to a check's input with its consumers and findings | Contributing, step 4 of making a change |

Three COVERED rows rest only on the shared workstation rules outside the repository: no root
evidence folder is required, a later success does not release a required failure, and `build/` is
not a permanent archive. They govern the maintainers' workstations, not a clone, so they leave
with the pages. The map's other findings are settled by the retirement, since each contradicting
statement leaves: the pending link qualification (C2), the use-evidence fields (C4), GitLab
downloads (C5), the "native binary" clause (C6) and the "retained repository checks" (C7). One
is not: the quality scenario "Formatting and links consume native policy" names concern-local
TOML files that the repository no longer has (C3); the reduction of the specifications (B3c)
takes it up.

The map marks 21 COVERED rows "Weaker": their owner states less than the page did. Five keep a
home in Contributing: change-and-release 86-87 (one untagged dated heading, only until the cut is
tagged) and 90-91 (only source jobs at the cut commit qualify it) in release step 3; checks-and-ci
26-27 (the runner's identity, resources and isolation) and 109-112 (read the architecture each job
log reports) in CI and runners; checks-and-ci 72 (working edits) in check. The other sixteen leave,
because their owner states the rule and the page added an example or described ETHOS's own
mechanism: change-and-release 59-60 (GitHub's linear-history setting, an instance of the
repository-governance rule that provider rules admit the graph), 80 (bracketed headings, part of
Keep a Changelog 1.1.0) and 105; checks-and-ci 23-25, 27-28, 46, 57, 62-63 (the three refused
proxies are examples of the verification requirement on reader review), 87-88 and 103;
configuration 47; `openspec/README.md` 5-6, 23-25 and 36-37; `openspec/specs/README.md` 6-7 and 18.
The clause that a mounted workspace may differ from the guest root volume (checks-and-ci 27), which
the map has no row for, leaves with checks-and-ci 26-28: checking a runner's identity and resources
covers it.

The current Contributing (`b8510106:CONTRIBUTING.md`) was compared line by line with the new one,
and with its review (task 3.2). What it said goes as follows:

- In Contributing, reworded: the Mise floor, keeping the global configuration unchanged, trusting
  only a reviewed checkout, the two Mise variables, commit identity and signatures, the order of
  status, admission and the Change, front matter, English and literals, the Skill digest, the
  commit subject, each check and gate command, moving the locked ETHOS release, the release steps
  (preparing under the Change, archiving only after the delivery obligations have evidence, and
  the release check after the tag), the GitLab settings, unattended calls, and the retirement
  procedure.
- Leaves, with its owner: the Changelog's structure (publication requirements, and
  `ethos status --json`); what each gate owns and that DDWG keeps no second implementation
  (installed ETHOS and the verification requirements); that native Vale severity decides what
  blocks and that advisory findings stay in the report (Vale's own exit status, with the
  severities that the shipped and the repository Vale configurations set; ETHOS's prose provider
  reports that status); what generated CI does with the directories of Mise
  (`.config/ci/verification.toml`); `ethos --version`, since every ETHOS result reports the bound
  release in `summary.runtime.product_version`; that the Mise bootstrap package stays only while a
  rollback needs it, an instance of keeping the preceding version for a rollback of current CI.
- Leaves as history: the clones before 8.0.0, the withdrawal of 2026-11-01, and editions up to
  7.0.12.
- Leaves as a negation (D2): what a plan, a host check, a style check or a decision record does
  not grant or prove.

### D4. Links to retired pages

Links in current pages point to the new owner. Released Changelog sections keep their text and
write a retired path as code: the page existed at that release, and a link to it would break. The
Forges' release notes are not touched. In DR-0004, an accepted record, only the links and the words
that name each owner change, and the meaning stays, as ETHOS's record form allows: its `current_owner` moves from `openspec/README.md` to the
repository-governance specification, whose requirement "DDWG selects native source and branch
parameters" holds the lifecycle rule; the owner of publishable refs, runner boundaries and default
gates becomes the repository-governance and publication specifications and the gate registry,
each named for what it already owned.

The guidance-discovery requirement "Unique normative owner" and DR-0007 still say "repository
governance" for the place of contributors' duties. They name a role, not a page, and Contributing
now fills it, so neither changes.

### D5. Rules for written accounts

Admission comes before any tracked write, as ETHOS's mutation rules require: `ethos lane prewrite`
admits the files of a Change that does not exist yet, and other paths take `--change` once the
Change exists. This was tried on this lane on 2026-12-02 with
`ethos lane prewrite openspec/changes/probe-admission/proposal.md --editor-root <lane> --json`,
which returned `pass`, and the same path with `--change probe-admission`, which returned `block`
for the missing Change; the results are kept in the maintainer's local evidence, not in the repository.

The change steps of Contributing say to write each artifact from `openspec instructions` and that a
commit message states only what its diff and cited sources show; a moved rule starts from its
source sentence. The release section opens by saying to read its steps afresh. The shared context
of `openspec/config.yaml` adds the moved-rule clause, so that every artifact's instructions carry
it.

## Risks / Trade-offs

- A link from outside the repository to a retired page breaks. Tracked files of `ddwg-film` and
  `ddwg-essentials-film` link none of the six paths (`git grep`, 2026-12-02); other readers learn
  of the move from the Changelog entry.
- A shorter guide can drop a step a maintainer needs. The map accounts for every statement, and
  task 3.2's independent walkthrough checks change, proof and release from Contributing alone.
- ETHOS may expect a README in `openspec/`: ETHOS's source allows but does not require one
  (`repository/openspec/audit.py`, read by the map), and `mise run check` passed without them on
  the lane at 02:11 on 2026-12-02 (`build/evidence/b3a-maintainer-text/check-3.out`).
- The statement map lives in the ignored `build/evidence/`, so it does not outlast the
  maintainer's workstation; this design keeps its conclusions.

### D6. The line target gives way to the rules

The plan that the department head approved on 2026-12-01 set Contributing at most 150 lines; its
condition for done is at most 300 lines in the maintainer files and a walkthrough from
Contributing. The first draft held 149; the independent review then found eight rules of the old
guide missing, and five steps that could not run as written or contradicted another. Restoring and
correcting them brings Contributing to 159 lines. Rather than cut rules again, the maintaining
agent decided on 2026-12-02 to accept the excess, as part of carrying the plan's Changes to `dev`
without asking, as the department head asked on 2026-12-01, and reports it to the department head;
the reviewer agreed. The 300-line condition holds (`wc -l` on the lane). A later Change can undo the
decision by shortening the guide.
