# Proposal

## Why

The five decision records and their index are not in the form that installed ETHOS 0.2.0-beta.12
publishes (`docs/governance/docs-registry.md`, section "Decision records", in the installed
product):

- each record's front matter has `decision_date` and `relations.canonical_for` where the form has
  `date` and `relations.current_owner`, and its subject is `<repository>:DR-NNNN-<topic>` where the
  form has `<repository>:decision:<topic>`;
- each title ends with "(Accepted)", a status that the form keeps only in front matter;
- the index's table has two columns (record, question) where the form has three (record, status,
  date); it has a section of rule text, and no row for DR-0002 and DR-0003, which were removed on
  2026-09-25, while the form says no record is ever removed;
- DR-0005 owns a current rule, the withdrawal mark for tasks, while the form says a record never
  owns current behaviour and names the owner that does.

The installed `docs-registry` check detects none of these (read from its code under
`ethos/repository/registry/docs/`, not run). New records therefore copy the old form: DR-0006 and
DR-0007, written on 2026-12-01, did.

## What Changes

- Each record's front matter takes the form's keys in order: the subject
  `data-department-work-guidelines:decision:<topic>`, `date` with the same day, and
  `relations.current_owner` naming the file that owns the current rule. Titles lose "(Accepted)".
- Each record's Evidence and Revisit names who decided, by role, where the record says it: DR-0005
  names the repository owner, whose direction its Context records; DR-0006 and DR-0007 already do.
  DR-0001 and DR-0004 name no one; the repository owner is asked who decided them, and each record
  names the role given or states the gap.
- DR-0005 keeps its ruling as the reason. The rule it states for current work, how open tasks are
  judged before archive, how a withdrawn task is marked and which delta requirements merge, becomes
  two rules in `openspec/config.yaml`, its current owner.
- The index takes the form: a Purpose sentence, a See also sentence, a three-column table with a
  row for each number from 1 to 7, and the legend. DR-0002 and DR-0003 are listed as removed, each
  with the commit that holds it, returning with the engine that reads other statuses. The section
  of rule text leaves; the form owns it.
- `docs/governance/checks-and-ci.md` links the index instead of the section that leaves.

No ruling changes. The form allows this change once, in the Change that brings a repository to it
(section "The life of a record", item 1).

Work duties of members and Agents: none is added, altered or removed.

Specifications: `openspec/specs` was searched for decision records ("decision record", "DR-",
"register"). guidance-discovery "Governance and decision reading follow the reader's task" asks
records to keep durable choices with alternatives, a basis and a revisit condition, and its scenario
"A review proposes another decision record" says existing records keep their identity and choice,
and that the decision register routes to an existing choice or its official Change instead of
adding a record. This change keeps both. The register still routes: its table finds the existing
choice, and its See also sentence leads to the OpenSpec workspace and to the form, which says when
a record is written and that a command, task or release result is not one. No requirement is
contradicted or narrowed, and `skip_specs` is set.

Out of scope: returning DR-0002 and DR-0003, which waits for an engine that reads other statuses;
the front matter of pages that are not decision records; a check of the form, which was requested
from ETHOS on 2026-12-01.

On its own this change would make a patch edition: no duty, route or command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None.

## Impact

- `docs/decisions/`: the five records and `README.md`.
- `openspec/config.yaml`, `docs/governance/checks-and-ci.md`, `CHANGELOG.md`.
