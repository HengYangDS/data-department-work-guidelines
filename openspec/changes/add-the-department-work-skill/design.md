# Design

## Context

See proposal.md for why. The design follows the expert committee's review of 2026-12-01, which read
the installed ETHOS 0.2.0-beta.12 source and Skills Manager, and a trial run of the installed
`skills` check on a throwaway clone with these files (D3). Read at `e6085fba`.

## Goals / Non-Goals

**Goals:** an Agent doing department work in any repository can reach the task map at the edition
its project names, through a Skill or without one; the Skill is checked in the full proof and both
Forges' CI; no rule gains a second statement.

**Non-Goals:** Skills for maintainers, for single topics or for kinds of task; an Agent route on the
task map; installing the Skill in a project, which follows the next release; changes to ETHOS or to
Skills Manager.

## Decisions

### D1. One public routing Skill

The Skill routes: it chooses the release, opens its task map, takes the route and reports what it
read. For what else to read and when to stop it names the task map's "Follow the Work Through"
section instead of saying it again, and its trust boundary ends at "grants no permission", so a
change of duty never changes the Skill. Its triggers follow the task map's routes, the urgent one
and those for coaching and assessment included; the guidelines themselves say what an Agent may not
do there.
Alternatives:

- **Maintainer Skills.** They would repeat ETHOS's packaged `ethos-repository-work` Skill, the
  official OpenSpec Skills and Contributing.
- **A Skill per topic or per kind of task.** Each would summarize rules that the topics own, which
  DR-0007 rules out.
- **No Skill.** An Agent elsewhere reaches the guidelines only when a member pastes a link.

Installed ETHOS's Skill rules add a Skill only for a repeated, repository-specific procedure that a
general Agent would miss; finding and applying the right edition's section is that procedure here.
A second Skill waits for evidence that this one is used and falls short.

### D2. The consumer chooses the edition

The Skill names only paths that stay stable across editions (`docs/README.md`, the repository
address) and asks for the release the project or the person names, or else the newest tag on the
repository's tag list, stated as an assumption. It has no relative link: Skills Manager and `npx skills` install the Skill
folder alone, where a link to `../../docs/` would break.

### D3. The `skills` check joins both proof sets through the repository registry

The packaged `skills` gate declares no paths it is required for, so installed ETHOS's full graph
does not select it for this repository; `ethos plan` asks for it on changes under
`.agents/skills/**` only. The profile's inline gate list cannot carry it, because a profile that
binds a gate registry may not also declare inline gates. The registry therefore copies the packaged
declaration, with the packaged provider and no repository command, and lists it in both proof sets.

The trial ran `ethos prove --host --execute --gate skills` on a throwaway clone with these files at
`e6085fba`; after the README was added and the package digest filled in, the check passed. Whether
the full proof selects it is confirmed in this lane by task 1.2.

The activation record matches only the Skill's own folder, so `ethos plan` does not offer the
Skill to a maintainer who edits the task map, and its post-check runs the gate rather than
previewing it.

The declared entry leaves when installed ETHOS selects the `skills` check for `.agents/skills/**`
itself; that change was requested from ETHOS on 2026-12-01. Until then the registry entry is the
only place the repository turns the check on.

### D4. The package digest is copied from the check's report

`package.toml` must carry the SHA-256 digest of the files it includes (`SKILL.md` only, whose
front matter also declares MIT; the package manifest's schema has no licence key). Installed
ETHOS computes it and refuses a mismatch, so a stale digest fails the check rather than passing
silently. A maintainer who edits `SKILL.md` copies the new digest from the check's report. ETHOS
filling it in itself was requested on 2026-12-01.

The manifest also declares the `skills` proof command, which the installed check requires of every
package; an Agent using the Skill elsewhere runs nothing.

### D5. Distribution

The signed release tag is the Skill's version. Skills Manager installs from a GitHub address at a
tag (`…/tree/vX.Y.Z/.agents/skills/data-department-work`); from another host it follows the default
branch, so the README gives the GitHub address. `npx skills add` takes the repository and tag. Both commands come from the tools' source and documentation and have not been run: running them
needs a released tag. The maintainer who installs the Skill in the first project after the next
release runs both against that tag and records the result with that adoption, before any claim that
the Skill is in use. Copies in an Agent host's own Skill directory are untracked projections of
`.agents/skills/`.

### D6. `AGENTS.md` points, the topics state

`AGENTS.md` keeps two pointers: department work starts at the task map at the edition a project
names, and changing this repository starts at `ethos status` and Contributing. Its other sentences
repeat the human–AI collaboration topic, the charter and Contributing. `docs/human-agent.md` keeps
its link to the Agent entry for Agents working in this repository.

## Risks / Trade-offs

- [The description is in English] → A Chinese request may not trigger the Skill. Task 3.1 includes
  one; if it fails, the description gains the Chinese terms in a later Change, with evidence.
- [A copied gate entry and a hand-copied digest] → Both are derived values kept by hand until ETHOS
  supplies them; both fail closed, since the check refuses a missing gate result and a wrong digest.
- [Skills Manager cannot pin a tag from GitLab] → The README gives the GitHub address; a request to
  Skills Manager's maintainers is outside this repository.
- [The walkthrough found gaps in the guidelines, not in the Skill] → The task map has no route for a
  completion report, and "the person who must decide" in the risk escalation section is defined
  nowhere a link reaches. Both belong to the content Changes that follow; the Skill does not paper
  over them.

## Migration Plan

None for readers: nothing they read moves. A project adopts the Skill by installing it at a release
tag and naming that tag in its own `AGENTS.md`.
