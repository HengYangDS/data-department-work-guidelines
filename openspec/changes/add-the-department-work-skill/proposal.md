# Proposal

## Why

An Agent doing Data Department work in another repository has no route to these guidelines.
`AGENTS.md`, the only Agent entry, is loaded only by Agents working in this repository, and the
repository has no Skill. The department head asked on 2026-12-01 for the Skills this repository
lacks. Two requirements stand in the way:

- "Reading guidance is independent of tool installation"
  (`openspec/specs/guidance-discovery/spec.md`) says "The repository SHALL ship no package,
  maintenance toolkit, or offline bundle of its own", and installed ETHOS requires a package
  manifest for each Skill.
- "Proof uses only installed shared checks" (`openspec/specs/verification/spec.md`) lets the
  repository gate registry declare a gate only outside both proof sets. Installed ETHOS
  0.2.0-beta.12 ships a `skills` check, but its packaged declaration names no paths it is required
  for (`ethos/resources/system/gates.toml` in the installed product), so a repository that binds
  its own gate registry gets no `skills` check in its full proof or CI unless the registry lists it.

## What Changes

- `.agents/skills/` holds one public Skill, `data-department-work`, with its activation file,
  package manifest and a README for people who install it. The Skill tells an Agent how to choose
  an edition, reach it, and take the task map's route; it states no rule, copies no guidance and
  has no relative link, since an installed copy holds only its own folder.
- `system/gates.toml` declares installed ETHOS's `skills` check with its packaged provider and
  lists it in both proof sets, so the full proof and both Forges' CI check the Skill package.
- guidance-discovery: "Reading guidance is independent of tool installation" promises the Skill,
  keeps reading free of installation and keeps the bar on repository code; "Task-oriented guidance
  discovery" allows more than one Agent entry, each leading to the one task map.
- verification: "Proof uses only installed shared checks" lets the registry list, in both proof
  sets, an installed ETHOS check that the installed product does not select for the paths it
  governs.
- `AGENTS.md` becomes a pointer: department work starts at the task map at the edition a project
  names; changing this repository starts at `ethos status` and Contributing.
- README, Contributing and the two governance pages that list the repository's packages and gates
  name the Skill and the `skills` check.

Work duties of members and Agents: none is added, altered or removed. `AGENTS.md` drops two
sentences that restate duties owned elsewhere: that people retain authorization, acceptance and
responsibility for consequences (`docs/human-agent.md`, the opening of Human–AI Collaboration) and that completion claims bind to
current evidence (`docs/charter.md#four-non-negotiable-boundaries`, "Do not claim false completion"). Both stay in
their topics unchanged.

Out of scope: Skills for maintainers or for single topics; installing the Skill in a real project,
which needs a released tag; an Agent route on the task map; the ETHOS changes that would make the
copied gate entry and the hand-copied package digest unnecessary.

The next edition is a minor one: the change adds a route for Agents and a published Skill, and no
duty, existing route or command changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `guidance-discovery`: "Task-oriented guidance discovery" and "Reading guidance is independent of
  tool installation".
- `verification`: "Proof uses only installed shared checks".

## Impact

- New: `.agents/skills/README.md`, `.agents/skills/activation.toml`,
  `.agents/skills/data-department-work/SKILL.md` and `package.toml`.
- Changed: `system/gates.toml`, `AGENTS.md`, `README.md`, `CONTRIBUTING.md`,
  `docs/governance/checks-and-ci.md`, `docs/governance/configuration.md`, `CHANGELOG.md`, and the
  two specifications at archive.
- The full proof gains the `skills` check. No topic under `docs/` other than the two governance
  pages changes.
