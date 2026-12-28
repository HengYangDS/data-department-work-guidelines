# Design

## Context

The publication requirement "Published history changes only by the recorded decision" holds nine
scenarios and 113 lines at `d35f9e5a`. Six of them record the mechanics of the one rewrite that
DR-0006 records: original metadata, trees, message lines, private peer identities, quoted ids,
recreated tags and commit citations. "The rewrite would change more than the line" lists what the
exception allows. The decision records DR-0006, DR-0008, DR-0010, DR-0012 and DR-0013 already
state what it may change, and each amendment edited both a record and the requirement. The
rewrite has run: Change `remove-generated-line-from-history` applied it at `8ebe79c3`. OpenSpec
validation refuses a MODIFIED requirement that omits a scenario the main spec has, so shortening
the requirement in place is not open; only a REMOVED and an ADDED requirement can replace it.

The architecture review and the repository audit of 2026-12-28 found four more places where one
statement lives twice or a pointer is stale: the charter's "From Principle to Action" repeats
the task map's topic inventory; the "Prove and land" section of CONTRIBUTING carries the landing procedure
beside the two guides in `docs/guides/`; `docs/decisions/README.md` links the decision-record
form at ETHOS v0.2.0 while the pin is 0.3.0-beta.3; and the `Unreleased` translation entry says
Chinese stays in the archived OpenSpec Changes that the same section's `Removed` entry says left
the tree. The owner accepted these recommendations on 2026-12-28.

## Goals / Non-Goals

**Goals:**

- The requirement carries the promise; the decision records carry the conditions.
- Each statement lives once; the two stale statements read true.

**Non-Goals:**

- Changing what the recorded rewrite allowed or kept.
- Changing a work duty, gate, profile section or released Changelog section.
- Rewriting or deleting an archived Change's citation.

## Decisions

### 1. The requirement is renamed and its promise names the records

The old requirement is REMOVED and the new name "Published history changes only by a recorded
exception" is ADDED, with the same promise and its exception read from the records: "except in the
one rewrite DR-0006 records, as DR-0008, DR-0010, DR-0012 and DR-0013 amend it, which SHALL
change only what they allow". Three scenarios stay: "A governed integration reaches both peers",
"A change goes beyond the recorded exception" (shortened from "The rewrite would change more than
the line"), and "Another rewrite is proposed". The six mechanics scenarios leave; DR-0006 as
amended holds their content. The requirement "An edition is released on a Forge by that Forge's
own evidence" names the old requirement in its scenario "A tag is recreated in the decided
rewrite", and a MODIFIED block carries it with the new name and refers to the records that set
the exception. The guide `docs/guides/publish-a-release.md` and `SECURITY.md` name the new
requirement; CHANGELOG history, the five decision records and the archived Changes keep the old
name as the record of their time.

### 2. DR-0014 records the new owner of the conditions

DR-0014 records the owner's acceptance of 2026-12-28 that the requirement is replaced under its
new name, and states that the conditions of the one rewrite are those of DR-0006 and the records
that amend it. DR-0006's sentence that the requirement "sets what the rewrite must keep" gains
"(Replaced by DR-0014)", and its `updated_by` gains DR-0014. The decision index gains the row.
DR-0008, DR-0010, DR-0012 and DR-0013 keep their text: what they allow does not change.

### 3. The charter routes to the task map

"From Principle to Action" keeps the three-layer shape: this charter is the core; three topics
cover the stages of any work; four topics each cover a subject with its own owner and lifecycle;
the task map names them and routes each work question. The list of eight topic links leaves.

### 4. The landing procedure moves to `docs/guides/land-and-publish.md`

The procedure text of "Prove and land" in CONTRIBUTING moves to a guide in `docs/guides/`, whose
links are made relative to that directory. CONTRIBUTING keeps the section and its anchor, and
states the route and two invariants: never push around a refusal; count a Forge delivered only
after its own run at the head ended. `docs/guides/README.md` lists the new guide.

### 5. Two stale statements are corrected

`docs/decisions/README.md` links `docs-registry.md` at ETHOS v0.3.0-beta.3, the pinned product.
The `Unreleased` translation entry no longer names the archived OpenSpec Changes. This Change
gets its own `Unreleased` `Changed` entry.

## Risks / Trade-offs

- A reader of the requirement no longer sees the rewrite's conditions on that page; the sentence
  names the records, and the decision index finds them.
- The new guide, the shortened charter section and the changed links are read by the
  `markdown-links`, `docs-registry` and `prose` gates; the anchors used elsewhere stay.
- DR-0006 keeps its text with one marked replacement, so its reason and evidence stay as
  written.
