# Reading a release

Procedure only. The topics at the selected release state the rules.

1. **Choose the tag.** Use the tag the project's rules name, else the tag the
   person you work for names. If neither names one, take the highest semantic
   version among the `v` tags, for example with `git tag --sort=-v:refname` in a
   clone or `gh release list --repo HengYangDS/data-department-work-guidelines`
   outside one. Say when you assumed it.
2. **Read the task map at that tag.**
   - In a clone: `git show TAG:docs/README.md`.
   - If `git show` reports an unknown revision, run `git fetch --tags` once and
     retry.
   - Without a clone, read the raw file:
     `https://raw.githubusercontent.com/HengYangDS/data-department-work-guidelines/TAG/docs/README.md`.
   - If the raw file fails, the rendered page is
     `https://github.com/HengYangDS/data-department-work-guidelines/blob/TAG/docs/README.md`.
3. **Stop when the release cannot be read.** If no step above reaches the tag,
   say that the guidelines could not be read and why; do not reconstruct the
   rules from memory.
4. **Follow the map.** Its first route is the urgent one. Take the route for the
   question, then read the section it reaches and the section above a
   subsection.

Worked example: a project names `vX.Y.Z` and asks whether a dataset may support a
decision. `git show vX.Y.Z:docs/README.md` reaches the map; the route "Qualify a
data asset" links the section that resolves the question at that release. Report
that release, that section, the parent section when the route lands in a
subsection, and what you did not read.
