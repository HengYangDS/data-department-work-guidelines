## Context

The proposal carries the reason and the release facts. Two constraints shape the edit. The
2026-12-08 Change of the same kind (`move-the-ci-supply-to-2026-12-5`, landed as `3fc8f021`) took
this line to 2026.12.5 and recorded the cooldown with one exception to it, so this Change moves the
same line again and needs none. And `mise run check` refuses projection drift
(`ethos lane project --check`), so the workflow's line must come from `ethos lane project` rather
than from an edit.

## Goals / Non-Goals

**Goals:**

- The GitHub verification job installs 2026.12.7, with the workflow line generated from the
  declaration.

**Non-Goals:**

- Not moving the `jdx/mise-action` pin, whose source is installed ETHOS's CI model and whose next
  SHA arrives here through an ETHOS release and a rebind (D5).
- Not raising `min_version` and not running `mise lock` again: neither follows from a Mise release the
  CI installs.
- Not touching the GitLab pipeline's Mise. Its jobs install with the guest's own Mise and the
  generated file carries no version line.

## Decisions

1. **Take 2026.12.7 rather than 2026.12.6.** It is the newest stable release and is itself past the
   cooldown — about 38 hours old at 09:51 CST — so the cooldown rule holds without an exception,
   unlike the 2026-12-08 move that preceded it.
2. **Name both releases in one Changelog entry.** The declaration had stayed at 2026.12.5 through
   2026.12.6, so this move crosses two releases; an entry naming only 2026.12.7 would leave a reader
   unable to place 2026.12.6, and two entries would describe one line's move twice.
3. **Change the declaration first, then regenerate.** `mise run check` runs
   `ethos lane project --check`, and a hand-edited line is exactly the drift it refuses.
4. **No repository check for the cooldown.** The 2026-12-08 design's reason stands: the rule's owner
   is the department head, and a check restating it would turn his instruction into a refusal.

## Risks / Trade-offs

- **A release that names no breaking change may still change behaviour this repository relies on** →
  the hosted job is the test. It installs Mise without `install` or `cache`, runs
  `mise install --locked`, then the full proof on the exact commit, so a regression fails that run;
  the rollback is one value and one regenerated line.
- **2026.12.6 changes `mise lock` and task freshness** → this repository declares one `http:` tool and
  three plain `run` tasks, runs `mise lock` only when a tool moves, and sets no freshness option;
  none of the changed paths is declared here.

## Migration Plan

Land on `dev` and publish; the next GitHub run of `dev` installs 2026.12.7. Rollback: set
`mise_version` back to `2026.12.5` and regenerate.
