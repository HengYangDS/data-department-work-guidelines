## Context

See the proposal for why. Two facts decide the edit shape: `ethos publish --help` lists
`--probe-remote` as "Probe the declared peers' current refs", and the same page already carries it
in the retirement probe (`CONTRIBUTING.md:121`) and in the release publication
(`CONTRIBUTING.md:154`). The example at line 106 is the only one without it.

## Goals / Non-Goals

**Goals:**

- The command in that example runs as written and returns a publication request.

**Non-Goals:**

- Not changing the command, its flags, or the two examples that already carry the flag.
- Not adding a check that would catch a similar omission: this is one line of prose, and
  `CONTRIBUTING.md` step 4 already requires the `--help` check that would have caught it.

## Decisions

1. **Add the flag, keep the sentence.** The example is the instruction a maintainer copies; a note
   beside it would leave them to add the flag themselves, which is what failed on 2026-12-08.
2. **No parenthetical explanation of the flag.** The page says three lines above that each publication
   previews and its `next` applies, and the two other examples use the flag without comment, so an
   explanation here would state the same fact a third time.

## Risks / Trade-offs

- **A reader may not expect a remote read from a preview** → the page already says each publication
  previews and the `next` command applies, and the retirement and release examples do the same read.

## Migration Plan

Prose only; no migration. Rollback: revert the two lines.
