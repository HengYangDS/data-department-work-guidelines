---
subject: data-department-work-guidelines:review-and-improve
role: how-to
state: canonical
relations: {}
---

# Review and improve the repository

A maintainer runs these steps after a batch of work lands, or when the owner asks for a full
review, to find defects and opportunities across the installed Skills, plugins, and CLIs and to land their fixes
at the owning source. The cycle ends when a fresh pass finds no further repository change.

1. **Survey what applies.** Compare the repository's artifacts with the installed Skills, plugins,
   and CLIs. Record each candidate, the part of the repository it can judge, and each one left
   out with its reason.
2. **Run the review lenses independently and read-only.** Give each lens the artifacts and a
   read-only bound; it changes no file. Use architecture review for the layout, an AI code
   reviewer for configuration files, a whole-repository audit for risky or dead content, runbook
   and writing reviews for the guides and prose, simplification for repeated statements, and the
   specialists for configuration drift, worktree state, and the owner's intent. When a batch
   adds, removes or renames a task-map route or changes the rule a route selects, walk one
   representative member task and one Agent task through the task map, record the rule selected
   and its interpretation limit with the Change, and report this neither as team adoption nor as
   a release gate. Every finding names its file and line and a concrete case.
3. **Verify each finding against current evidence.** Re-read the file or run the command a
   finding rests on. Drop a false positive and keep the evidence in the review record; a finding
   about generated files or product-owned schemas goes to that owner, not to a local patch.
4. **Fix at the owner.** Sort the verified findings into required fixes and opportunities.
   Correct each at the file that owns the fact: a value in its declaration, a procedure in its
   guide, a promise in its requirement, a trigger in the Skill. When one instance is found,
   correct its same-kind instances in the same Change, and add no parallel authority.
5. **Land each batch through the normal procedure.** Put a batch in one OpenSpec Change and Work
   Lane under [CONTRIBUTING](../../CONTRIBUTING.md), keep the evidence for the Change, and record
   the work in the Changelog.
6. **Re-review the landed result.** Run a second lens over the new commit, record what it finds,
   and put the fixes in the next batch. Stop when a fresh pass returns no repository change and
   every candidate is either applied or recorded as not applicable.
7. **Persist what outlasts the Change.** What a future maintainer needs goes into the owning
   guide, requirement, or Skill; the run's evidence stays with the Change; generalizable product
   gaps go to ETHOS or the tool's owner.
