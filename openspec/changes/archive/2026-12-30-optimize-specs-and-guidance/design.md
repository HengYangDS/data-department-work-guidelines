# Design

## Context

See `proposal.md` — Why. The governing rules are `docs/governance/charter.md` (only body sections
bind; labeled examples state no rule), `openspec/specs/guidance-discovery/spec.md` (one normative
owner per duty) and `openspec/specs/verification/spec.md` (verification and repository code).

## Goals / Non-Goals

**Goals:**

- Every duty named in the proposal has a body section as its normative owner.
- The verification specification states one obligation per requirement.

**Non-Goals:**

- Rewording or restyling the topics; the writing pass follows.
- Adding a check; installed ETHOS owns the checks.

## Decisions

### 1. Move rule sentences; keep examples illustrative

The new data.md section "Retire an Interface Only After Its Consumers Migrate" owns the retirement
rules; the worked change keeps the comparison method as illustration. The Agent limit on use
admission joins the controlled-use section, and the failed-run rule joins decide.md's diagnosis
section. The task map route names the new section.

### 2. Split verification by responsibility

"Verification is installed ETHOS's full proof" keeps the proof obligation and its contributor
scenario. A new requirement, "Repository code serves only a duty no installed check owns", owns the
rule against repository code, checks and gates, with the two scenarios that test it. Each
requirement then has one subject and one falsifying scenario set.

### 3. State each owner where the reader looks

The charter names its stage and subject topics and links the grow rule it quotes; SECURITY links the
publication requirement; the guides and gate comment state the `skills` gate condition without
calling it an expiry; the corrections file and `PATH` are described where a maintainer meets them.

## Risks / Trade-offs

- Moving sentences could change emphasis without changing meaning → the moved text keeps its words;
  the examples keep the concrete cases.
- Splitting the requirement changes its anchor → `CONTRIBUTING.md` links the new requirement and the
  old requirement keeps its text for the proof obligation.
