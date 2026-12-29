# Design

## Context

See `proposal.md` — Why. Three kinds of statement are restated away from their owner: the
amendment list of the one history rewrite, the `skills` gate's expiry condition and the
publication protections. Everything else is a reference that does not cover the text that
uses it, or a page whose steps a reader cannot scan. The owners already hold the facts:
DR-0006's front matter lists DR-0008, DR-0010 and DR-0014 under `updated_by`; DR-0010's
lists DR-0012 and DR-0013; DR-0008's lists DR-0010. `system/gates.toml:7-9` and
`openspec/specs/verification/spec.md:35-41` state the `skills` gate's place in the proof
sets. `openspec/specs/publication/spec.md:92-95` states the protections.

## Goals / Non-Goals

**Goals:**

- Each listed fact has one owner; the other places link to it.
- Every placeholder a guide or CONTRIBUTING command uses is defined in
  `docs/guides/README.md#identifiers`.
- `docs/guides/land-and-publish.md` is scannable by stage without losing a sentence of its
  procedure.

**Non-Goals:**

- Editing any decision record or its front matter; the records are accepted history.
- Editing `system/gates.toml`, the verification specification, or `docs/decisions/README.md`.
- Deleting `docs/reference/rewrite-map.md`; DR-0008 and DR-0010 keep the accepted branch
  tracking it until the next edition after the rewrite is released.
- Deploying the Skill on this host; only the README that tells a maintainer how changes.

## Decisions

### 1. The requirement names the front-matter chain, not the records

The publication requirement said "as DR-0008, DR-0010, DR-0012 and DR-0013 amend it", which
disagrees with DR-0006's `updated_by` list (DR-0008, DR-0010, DR-0014): it names DR-0012
and DR-0013, which update DR-0010, and omits DR-0014. The requirement now says "its `updated_by` chain of
decision records": the chain is DR-0006 to DR-0008, DR-0010 and DR-0014, and through
DR-0010 to DR-0012 and DR-0013, so the sentence stays under the 500-character limit
`openspec validate --strict` enforces on a requirement. Each record stays the
owner of what it allows; a new amendment edits front matter only and no requirement text.
Alternative considered: correcting the list to read "DR-0008, DR-0010, DR-0012, DR-0013 and
DR-0014" in both places. That restates the same fact in two texts and would drift again at
the next amendment.

### 2. `docs/guides/publish-a-release.md` links DR-0006 and the requirement

The guide's opening paragraph keeps the DR-0006 link and the requirement link and drops the
four per-record links; the requirement now carries the reachable chain.

### 3. `CONTRIBUTING.md` keeps the action, links the condition

The maintenance bullet keeps "Once it does, remove `skills` from both proof sets" with the
links to the gate registry and the verification requirement, and drops the restated
condition. The "CI and runners" section replaces its restated protection sentence with a
link to the publication requirement's anchor.

### 4. `docs/guides/land-and-publish.md` states the trust requirement as a link and splits

the procedure into six numbered stages

The procedure keeps every sentence; six stages name what the reader does: prove and land;
publish to GitHub through the proposal ref; check the commit's identity; observe each
Forge's run; retire the proposal ref; archive the Change. The trust sentence links the
publication requirement instead of "CI and runners". Alternative considered: leaving the
single paragraph. It had no headings in 51 lines, while the sibling guide has numbered
stages.

### 5. `docs/guides/README.md` defines the six missing placeholders

`WORKTREE`, `PATHS`, `ARTIFACT`, `PATH`, `DIGEST` and `RUN_ID` are added to the Identifiers
list, and the list's opening says these are the values the reader supplies. They are the
only uppercase tokens in the commands of the guides and CONTRIBUTING that are neither literals,
environment variable names nor file names. `publish-a-release.md` drops its partial
re-listing and points to the same anchor.

### 6. `docs/reference/rewrite-map.md` stops echoing counts

The table rows and the old-projects paragraph keep their descriptions and drop the numbers;
`rewrite-map.json` and `old-projects.json` hold them. The map itself stays: the owner asked
its necessity be proven and it stands on DR-0008 and DR-0010 as the accepted branch's aid
to resolve a citation of an original id until the next edition after the rewrite.

### 7. `.agents/skills/README.md` adds `skills deploy`

`skills install` adds the Skill to the library and deploys nothing; the README adds the
`skills deploy --agent AGENT` line and says so. The deployed host copy on this machine is
named by this same step.

## Risks / Trade-offs

- The transitive reading of `updated_by` is a convention no check enforces; a record that
  amends another without its front matter would drop out. Mitigation: the decisions index
  row lists the same relation, and review checks front matter when a record amends one.
- Reformatting the guide can alter line breaks only; the prose gate and `ethos lane format`
  check the result.
- The placeholder list can fall behind a new token. The list defines a convention; a
  command added later that uses a new token needs a bullet in the same edit.
