# Design

## Context

See [proposal.md](proposal.md). The form is the section "Decision records" of ETHOS's docs registry
at `v0.2.0`; "item N" below is an item of its list "The life of a record". The last versions of the
removed records are in Git:

| Record                | Last version                                                                                          | Removed by |
| --------------------- | ----------------------------------------------------------------------------------------------------- | ---------- |
| DR-0002               | `25d8a3bdc2df9b5262939e4d7d2f14a2d9ae28af:docs/decisions/dr-0002-reader-experience.md`                | `056c1b00` |
| DR-0003               | `816309a47002de9528328e75facb8c0e318c6a3f:docs/decisions/accepted/DR-0003-local-rollout-readiness.md` | `f4242fb5` |
| DR-0004 of 2026-07-12 | `816309a47002de9528328e75facb8c0e318c6a3f:docs/decisions/accepted/DR-0004-ethos-adoption.md`          | `f4242fb5` |

`git log dev` over every path named as a numbered record shows no other record that left. DR-0001
was renamed and kept its number and date.

## Goals / Non-Goals

**Goals:**

- Every decision that was once on the accepted branch is in `docs/decisions/` under one number.
- No page declares a retired relation, and the paradigm reports no gap.
- The next move of the ETHOS release does not leave a reported gap without an owner.

**Non-Goals:**

- No ruling is re-decided, and no returned record is translated or modernized.

## Decisions

### D1. The records return as they last were

Item 7 asks for the last version with the form's front matter, `restored_from` and the banner. The
body changes only as the form allows:

- Status and date lines leave, because the front matter carries them.
- The title takes the form's ASCII colon, and in DR-0011 its new number.
- A link to a file that left the tree becomes its full commit and path, and the link from DR-0003 to
  DR-0002 follows that file's name.
- The old quotation with the purpose and the references becomes plain paragraphs, so the banner is
  the only quotation.
- In DR-0011, two command names and one chain of branches lose their code format, because the docs
  registry admits no inline command in a record.

DR-0003 and DR-0011 stay in Chinese, since `CONTRIBUTING.md` keeps historical text; their index rows
add an English gloss.

The banner stands under the title and again under each section heading, as the form's text says.
ETHOS's own superseded records carry it once; the text of the form is followed, not that practice.

### D2. DR-0002 and DR-0003 are deprecated, not superseded

DR-0002 said `superseded` when it was removed, and named the Change `guidance-semantic-convergence`
as what superseded it. In the form, `superseded_by` names a record, and `deprecated` is the status
of a record without a successor. No record succeeded DR-0002: the Change replaced the root text with
the topics. Naming DR-0007 as its successor was rejected, since DR-0007 decides between the topics
and the specifications, not how readers enter.

DR-0003 has no successor either. The design of that Change retired it "because it records a
trial-readiness state", and its adoption package left the tree the same day: the templates in
`f4242fb5` and the readiness script in `016a0b23`.

### D3. The earlier DR-0004 returns as DR-0011

The Change of 2026-09-25 meant to keep one decision: its design (`f4242fb5`, "Let decisions carry
only necessary rationale") says that DR-0004 "retains the official OpenSpec/ETHOS boundary" with its
old details amended, and that identifiers "are never reassigned". The text it wrote has another
title, date and ruling. The form, which came later, fixes a record at acceptance and makes a changed
ruling a new record, so the tree owes a reader two.

The later record keeps the number, because current pages, archived Changes and other records cite
DR-0004 with that meaning. The earlier one takes the next free number, as the form asks of any
record, and `formerly` names its old identity. Its topic is `repository-governance-adoption`, the
words that its old front matter used for what it covered; `ethos-adoption`, from the old file name,
fails the spelling check of ETHOS's name in `subject`.

DR-0004 supersedes it, since it carries what remained in force: the official lifecycle, the local
branches, the roles of the two Forges, and ETHOS's part in admission, proof and publication. DR-0004
was accepted before the form and is fixed, so it does not list what differs or restate the earlier
ruling among its rejected alternatives; DR-0011 keeps both.

Three alternatives were rejected. Leaving DR-0004 as one amended record would keep a ruling out of
the directory that the form says must stay. A second file numbered DR-0004 fails the docs registry
(`docs_decision_id_duplicate`). A note in the index alone would leave the earlier text in Git only,
which item 7 excludes.

### D4. The native repair writes the thirteen pages

`ethos lane repair-paradigm --apply` writes exactly the edits it previews. `relations` stays as an
empty mapping, because the docs registry requires the key on every page. What a page owns is still
stated: `.ethos/profile.toml` lists the eight topics under `normative_sources`, and the indexes link
the other pages.

### D5. The release move takes up what the paradigm reports

Four moves of the release read the thirteen gaps and left them, because Check in `CONTRIBUTING.md`
did not ask for more. The rule joins the acts that Check already lists for such a move.

It covers what the paradigm reports, so it would not have brought back the removed records, which no
report names. No other row in the index waits on an engine now, and ETHOS has been told of the
missing report. A register of deferred work was rejected: it would be a second ledger beside the
Changes.

## Risks / Trade-offs

- [A reader takes a returned record for a current rule] → its status, its banner under every heading
  and its index row all say that it no longer governs.
- [An outside citation of DR-0004 from before 2026-09-25 means the earlier decision] → DR-0011's
  `formerly` and its index row name its old identity.
- [The rebuild record `remove-generated-line-from-history` is bound at `e7b2c34d`] → this landing
  advances `dev` outside that Change, so the next Change moves its `base` to the landed head.

## Migration Plan

The edits to front matter and to `CONTRIBUTING.md` can be reverted. The returned records cannot
leave again, because the form keeps every record, and the number DR-0011 stays used. Once `dev` has
carried a status other than `accepted`, the form forbids moving the ETHOS pin below 0.2.0-beta.16.
