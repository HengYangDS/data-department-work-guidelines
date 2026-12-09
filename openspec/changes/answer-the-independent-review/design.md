## Context

See [proposal.md](proposal.md). The reviewer read `e1b2ebe7..653f1bdf` in this repository and
`72dd72a..031fa42` in the playbook, and verified the day's checks against their sources rather than
re-running them.

## Goals / Non-Goals

**Goals:**

- Every finding the reviewer classified as should-fix or nit is answered in the file it names, or
  with its reason.

**Non-Goals:**

- Re-opening the archived Changes' decisions. Only sentences are corrected; no behaviour,
  requirement or task state changes.
- The playbook's three findings, which are corrected in that repository.

## Decisions

- **Archived designs are corrected in place, with the Change recording that they were.** The archive
  is the record of what was delivered; leaving a false sentence in it makes a later reader trust it,
  and a note appended elsewhere would not be read where the sentence stands. The correction names
  the source it replaces it with, so the record shows what was wrong and why the new sentence is
  right. UNDO: a Change restoring the earlier sentences.
- **The film reference is stated as that repository records it.** Its beta.12 Change lists
  `installed-image-bytecode-refuses-hook-install` under the known open defects at the tag, with the
  instruction never to run that interpreter without `-B`; its beta.14 Change applies the workaround
  and does not report meeting the defect. **The risk sentence says who the paragraph binds.** "Use
  the installed ETHOS product" and the `ethos status` sentence come before the file-change sentence,
  so they bind whoever changes this repository; the README's promise that the guidelines can be read
  without installing software describes a reader, and both hold. **The duties list adds the task
  map's sentence** rather than being relabelled as examples: the reviewer found a rule on the same
  act, and a complete list is the stronger statement. **The two over-long lines in the archived
  design are wrapped to 100 columns**, since the file is already being edited for its sense.

## Risks / Trade-offs

- [A reader takes a corrected archive for the original] → The new Change names each corrected
  sentence, and `git log` on the file shows the correction alone.

## Migration Plan

Edit, run the repository's check and the full proof, then propose, read both Forges' runs, land and
publish `dev`. To roll back, restore the earlier sentences in a new Change.
