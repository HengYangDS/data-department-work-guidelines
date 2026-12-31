# Contributing

This guide is the one entry for maintainers who change, check, or publish this repository. Reading
or applying the guidelines needs no installation. Maintaining them needs Mise, Git with an SSH
signing key, installed ETHOS, and the OpenSpec CLI, as [Set up](#set-up) describes, and a release
also needs `gh` or `glab`. The guide holds the procedures for changing, checking and landing, links
the [maintainer guides](docs/guides/README.md) for the release procedures, and links the one owner
of every other kind of statement:

| Statement                                             | Owner                                                                                                                                                 |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| A work duty of members and Agents                     | Its topic section, reached from the [task map](docs/README.md)                                                                                        |
| A promise to readers, citing projects, or maintainers | Its requirement under [`openspec/specs/`](openspec/specs)                                                                                             |
| A change's intent, design, and progress               | Its OpenSpec Change, written under the rules of [`openspec/config.yaml`](openspec/config.yaml)                                                        |
| A value, such as a version, tool, peer, or gate       | Its declaration in `.config/`, `.ethos/`, `system/`, or [`VERSION`](VERSION)                                                                          |
| Admission, proof, acceptance, and publication         | Installed ETHOS, whose contracts `ethos status --json` lists                                                                                          |
| The reason for a lasting choice                       | Its [decision record](docs/decisions/README.md)                                                                                                       |
| The evidence that a claim of a result needs           | The charter's [do not claim false completion](docs/governance/charter.md#four-non-negotiable-boundaries); no check, host, or Forge stands for another |

## Set up

Install Mise through your machine's existing installation owner, at or above the `min_version` of
the [project configuration](.config/mise/config.toml), and keep its global configuration unchanged.
If Mise does not trust this reviewed checkout yet, run `mise trust .config/mise/config.toml`. From
the root, `mise run bootstrap` installs the locked ETHOS release and
`mise exec --locked -- ethos status --json` reports it; `mise --version` shows Mise at or above
`min_version`, and `mise exec --locked -- ethos --version` and `openspec --version` show the other
two. Run this guide's commands the same way or with Mise activated. Install the OpenSpec CLI
through the same owner as Mise for the `openspec`
commands of [make a change](#make-a-change): installed ETHOS validates and archives Changes with
the OpenSpec it bundles, which it does not put on your path. Leave `MISE_CONFIG_FILE` and
`MISE_OVERRIDE_CONFIG_FILENAMES` unset: they make Mise treat the global `github.credential_command`
as project-local and reject it. Configure your clone's author, committer, public SSH signing-key
path, and protected external trust anchor (`gpg.ssh.allowedSignersFile`, a file outside the
checkout) with your own identity, and keep host paths and credentials out of source. ETHOS finds
each peer's web repository in your clone's Git configuration, never in a tracked file: in
`remote.<name>.forgeRepository` when it is set, as an SSH remote needs, else in the URL of an
`http` or `https` remote without credentials. Check each commit's trusted signature and
attribution before acceptance.

## Make a change

1. Run `ethos status --json` in the intended worktree and follow it to an owned Work Lane.
2. Before writing any tracked file, the Change's own included, obtain passing
   `ethos lane prewrite PATHS --editor-root WORKTREE --require-editor-root --json` admission; paths
   outside the Change also take `--change CHANGE_ID`. The installed Git-common hooks enforce commit
   and push admission.
3. Create the Change with `openspec new change CHANGE_ID`, write each artifact from
   `openspec instructions ARTIFACT --change CHANGE_ID`, and keep progress only in its `tasks.md`.
4. Edit. A `docs/` page copies a current page's YAML front matter and leaves one blank line before
   its H1 title. Write new text in English with the department's terms; keep quoted originals,
   historical text, and literals, and keep generated output out of Git. Wrap the repository's own
   text within the width `.editorconfig` declares; a line whose only long part is one literal, such
   as a URL, a literal command or a value, keeps its width, and so does a table row. The
   `ethos publish` command under [Publish a release](docs/guides/publish-a-release.md) is such a
   line: it runs past the width, and splitting it would break a command a reader copies. Cite a file
   no longer in the tree by its full commit and exact path, and check its bytes there.

   Read the changed page as rendered at the desktop reading width, in its reading order, and its
   meaning against [communication](docs/governance/communicate.md) and the topic that owns it. When the
   [charter](docs/governance/charter.md), another topic, or a higher layer holds a rule, a topic states it
   only by linking to it and states only what differs; its route may link to any page.

   When a page or section moves, update its incoming links in the same edit, keep no pointer page
   at the old path, and list the moved paths and anchors in the Changelog
   ([publication requirement](openspec/specs/publication/spec.md#requirement-versions-follow-the-compatibility-of-the-public-surface)).
   When a Change adds, moves or retires a `role: policy` page, update `.ethos/profile.toml`
   `normative_sources` in the same edit.

   When a rule is moved, rewritten in place, or restated where that is allowed, as when a spec
   delta restates a requirement it modifies, or in the Changelog, start from the source sentence
   and follow
   [communication](docs/governance/communicate.md#write-for-fidelity-clarity-and-elegance); it changes only
   what its new place requires or what its Change's proposal names. Review a change to a check's
   input with its consumers and current findings, and check each command the change adds or
   alters against its installed `--help`. After editing the
   [Skill](.agents/skills/README.md)'s `SKILL.md`, follow the digest step in its README.

5. Record the change under `Unreleased` in the Changelog, with no link to a Forge: every peer
   receives the same file. An entry states the reader-visible outcome once and names its Change
   for the detail instead of repeating the Change's enumeration of edits. Update every statement
   the change makes untrue, an earlier `Unreleased`
   entry included. [Check](#check) the edit, then commit with a scoped
   [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) subject, such as
   `docs(guidance): clarify data-use boundaries`. A commit message states only what its diff and the
   sources it cites show. A commit names no agent as author, committer or co-author and carries no
   line such as "Generated with Claude Code"
   ([DR-0012](docs/decisions/dr-0012-remove-agent-co-author-lines.md)).

## Check

Run `mise run check` to check the working files; its tasks are declared in
[`.config/mise/config.toml`](.config/mise/config.toml), and the [gate registry](system/gates.toml)
declares the repository's gates and proof sets. The `prose` gate adds the repository's
[spelling increment](.config/checks/vale/vale.ini); its hold and exit are in
[interim holds](docs/reference/ethos-requests.md#interim-holds-without-a-request).

When a Change moves the locked ETHOS release, do four things on its lane head:

- Run `ethos status --json` on the lane and record in the Change the paradigm gaps it names.
- Run `ethos prove --host --execute --gate external-links --expect-head OID --json` once.
- Run `ethos lane repair-paradigm --json` and repair every gap it lists, required or not. The gaps
  under `repaired_gaps` are only planned until `--apply` writes them. For a gap left open, name in
  the Change who repairs it and when.
- Check the `skills` gate's hold: the installed full graph does not select it for
  `.agents/skills/**`, so both proof sets list it. The
  [verification specification](openspec/specs/verification/spec.md) states the condition, the
  [gate registry](system/gates.toml) records it, and
  [interim holds](docs/reference/ethos-requests.md#interim-holds-without-a-request) gives its exit.

`OID`, `PEER` and the guides' other placeholders are defined in the [guides
index](docs/guides/README.md#identifiers). Follow each result's verdict and next action. The
supply approvals of Mise stay with its own owner. An authorized risk decision on a supplied
artifact must identify the exact artifact and finding, allowed use and distribution, and expiry
or withdrawal condition, with complete reports; keep it with the producing Change and evidence.
An approval for one artifact cannot cover another.

## Prove and land

The landing procedure is in [land and publish](docs/guides/land-and-publish.md): prove the exact
commit, land it, publish it to each Forge, observe each delivered run, and archive the Change.
The [publication requirement](openspec/specs/publication/spec.md) states the protections and
delivery rules it keeps. To review and improve the repository across the installed Skills,
plugins, and CLIs, follow [review and improve](docs/guides/review-and-improve.md).

## Publish a release

This section moved to [publish a release](docs/guides/publish-a-release.md#publish-a-release).

## Retire superseded downloads

This section moved to
[retire superseded downloads](docs/guides/retire-superseded-downloads.md#retire-superseded-downloads).

## CI and runners

Installed ETHOS generates both Forges' CI files from the
[verification parameters](.config/ci/verification.toml), and `mise run check` refuses drift.
To admit a runner, follow [admit a runner](docs/guides/admit-a-runner.md). The
[publication requirement](openspec/specs/publication/spec.md#requirement-published-history-changes-only-by-a-recorded-exception)
states each Forge's protections of its branches, release tags and history.
