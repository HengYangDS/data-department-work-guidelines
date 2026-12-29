# Design

## Context

The 2026-12-29 architecture review, run with the improve-codebase-architecture skill, proposed
five deep modules; the owner asked to deepen all five and accepted the recommended choice for
each. The review read the owners: `docs/communicate.md` holds the restatement principle; the
guidance-discovery specification holds "Unique normative owner", "Evidence-bounded use claim"
and the one-entry requirement; `docs/evolve.md` owns practice admission; DR-0005's front matter
names `../../openspec/config.yaml` as `current_owner`; the verification specification's
gate-registry scenario already carries the exception clause for a gate the full graph does not
select. `system/gates.toml` states the `skills` gate's condition only as a comment on
`[proof_sets]`.

## Goals / Non-Goals

**Goals:**

- Each rule has one live statement at its owner; the other pages route to it.
- The maintainer placeholders are defined once.

**Non-Goals:**

- Editing `openspec/config.yaml` (the live rule owner) or adding a field to `system/gates.toml`.
- Rewriting the ETHOS error details in `docs/guides/land-and-publish.md`.
- Adding a `GLOSSARY.md`; no new domain term was settled.

## Decisions

### 1. CONTRIBUTING step 4 keeps only the edit rules it owns

The restatement clause paraphrased communication's "keep actors, conditions, responsibilities,
and limits intact"; it becomes a link. The Skill `digest` procedure moves to
`.agents/skills/README.md`, the Skill package's own README, with a route from step 4. The
other edit rules stay, because the review found no other owner for them: the front-matter copy,
the width and its exceptions (the number itself comes from `.editorconfig`), the citation of a
removed file by commit, the rendered read, the check-input review and the `--help` check.

### 2. DR-0005 cites the closure rule in `openspec/config.yaml`

DR-0005 names `../../openspec/config.yaml` as `current_owner`; its Decision's four outcomes, the
withdrawn mark and the delta-merging sentence are nearly the same text as that file's
`rules.tasks` and `rules.specs`. The Decision keeps the decision itself and points to the
owner; Context, Alternatives Rejected, Consequences and Evidence and Revisit stay. The
`(DR-0007)` citation in `openspec/config.yaml` stays, as a citation.

### 3. The task map routes; the specification states the claims

`docs/README.md` "Maintain This Repository" keeps routes to practice admission
(`docs/evolve.md`), the evidence-bounded use claim, Contributing, decision records and the
rewritten history map. `README.md`'s sentence listing check, acceptance, publication and team
use is removed. The link to the claim names the specification's requirement heading so the
reader lands on the owner.

### 4. The `skills` gate's expiry condition is named

The verification requirement and its gate-registry scenario already carry the exception. The
CONTRIBUTING Check bullet now names the `skills` gate, says where the condition sits (the
`[proof_sets]` comment in `system/gates.toml`) and gives the action when the installed product
selects `.agents/skills/**` itself: remove it from both proof sets. No field is added locally;
a shared registry mechanism belongs to ETHOS.

### 5. The guides index defines the placeholders once

`docs/guides/README.md` gains an `## Identifiers` section with the ten placeholders the
maintainer procedure uses. `CONTRIBUTING.md` Check and `docs/guides/publish-a-release.md`
point there; the GitLab host and unattended-call notes stay in the release guide.

## Risks / Trade-offs

- Anchor links: the new links to `docs/communicate.md#write-for-fidelity-clarity-and-elegance`
  and the guidance-discovery requirement must resolve; `mise run check` runs `markdown-links`
  with fragment checks.
- Index length: `docs/guides/README.md` gains lines and `docs-registry` bounds an index README's
  non-blank lines; the check reads it.
- Prose: new text passes the prose gate (Codespell and Vale increment).
