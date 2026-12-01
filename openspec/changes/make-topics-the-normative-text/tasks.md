# Tasks

## 1. Make the topics the only statement of a duty

- [x] 1.1 Add DR-0007 and its row in the decision register; done when the `docs-registry` gate
      passes.
- [x] 1.2 Write the deltas: retire `work-practice`; modify "Task-oriented guidance discovery",
      "Unique normative owner" and "Reading guidance is independent of tool installation"; remove
      "Task routes preserve the work-quality contract" and "New verified facts govern current
      work"; done when `openspec validate make-topics-the-normative-text --strict` passes.
- [x] 1.3 Drop the work-practice row from `openspec/specs/README.md` and add the proposal and specs
      rules to `openspec/config.yaml`; done when the `markdown-links` and `openspec` gates pass.
- [x] 1.4 Record the department head's disposition of each difference in design D3 and of the rules
      in D4, and make any topic change the department head decides; done when every row of D3 and
      the rules of D4 have a disposition, and the proposal and the Changelog name each duty that a
      disposition changes.
- [x] 1.5 Add the Changelog entries under `Unreleased`; done when they name DR-0007, the retired
      capability and the two removed requirements.

## 2. Verification

- [x] 2.1 `openspec validate make-topics-the-normative-text --strict` passes, and the fast gates
      pass on the final commit.
