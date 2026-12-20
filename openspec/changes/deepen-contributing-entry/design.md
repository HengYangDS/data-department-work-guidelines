# Design: deepen-contributing-entry

## Context

See [proposal.md](proposal.md) for the friction and the scope. The repository's three stored
specifications and installed ETHOS's docs-registry contract bound the edits.

## Goals / Non-Goals

- Goals: one owner per statement; Contributing stays the one maintainer entry; the two release
  procedures live in the `how-to` role home `docs/guides/`.
- Non-Goals: DR-0005 and DR-0007 keep their Decision text. The docs-registry contract fixes a
  record at acceptance and lets it change afterwards only by a repair with no change of
  meaning; deleting the rule text from those records would change their meaning, and the
  operative rules already live at their `current_owner` (`openspec/config.yaml` and
  `openspec/specs/guidance-discovery/spec.md`). The two moved-section pointers in
  `docs/evolve.md` stay: the publication requirement makes the old heading with one line
  pointing to the new place the form of a moved section. The Skill's proof command stays in
  both `.agents/skills/activation.toml` and `package.toml` until installed ETHOS accepts a
  capability reference in `post_checks`; that request goes to ETHOS. The decision index stays a
  hand-kept table until ETHOS renders it from front matter; that request also goes to ETHOS.

## Decisions

- Release procedures move to `docs/guides/`. The paradigm's role homes make `guides` the home of
  `how-to` pages, and `docs/guides/README.md` is the directory's index with `role: index`, as
  the docs-registry directory entrypoint rule requires for a directory with two content pages.
  The guides are leaves under Contributing, not a second entry: Contributing keeps the heading of
  each moved section and one line to the new page.
- The Check section keeps one command, `mise run check`. Its steps are the tasks in
  `.config/mise/config.toml` and the gates in `system/gates.toml`; a contributor reads a failed
  result's next action for the command that repairs it. The placeholder definitions of `OID` and
  `PEER` stay there because Prove and land uses them; the definitions of `ACCEPTED` and
  `RELEASE` move to the release guide, where their commands are.
- The gate registry's values and reasons stay in `system/gates.toml`, and the rule that a
  declared gate stays outside both proof sets unless the full graph does not select it stays in
  the `verification` scenario. `CONTRIBUTING.md` and `.ethos/profile.toml` only point to the
  registry. The release-move step in Check adds the registry's expiry check so the temporary
  `skills` listing is reviewed when the locked ETHOS release moves.
- DR-0008's `current_owner` changes from `../../CONTRIBUTING.md` to
  `../guides/publish-a-release.md`: a path repair that follows the procedure it names. Its body
  and link stay unchanged; the old heading keeps the anchor the link reaches.

## Risks / Trade-offs

- [A contributor cannot find `mise run fix` or a single-gate command] → the check result's next
  action names the repairing command, `mise tasks` lists every task with its description, and
  the release guide keeps its `external-links` command. Revisit if a contributor's result names
  no next action.
- [Existing links to `CONTRIBUTING.md#publish-a-release` land on a pointer line] → the pointer is
  the publication requirement's form for a moved section, and its link reaches the procedure in
  one step.
- [The new guides are not yet checked by the role-home rule] → installed ETHOS plans that check
  after 0.2.0; the pages declare `role: how-to`, `state: canonical` and their home, as the rule
  will require.

## Migration Plan

One commit moves the two sections, adds the guide pages and index, edits the Check section, the
profile comment, DR-0008's owner path and the Changelog. Reverting it restores the previous
text.
