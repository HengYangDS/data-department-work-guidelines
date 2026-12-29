# Agent Skills

[`data-department-work`](data-department-work/SKILL.md) routes an Agent doing
Data Department work in another project to the task map at the release that
project names. It states no rule; the topics do.

After editing a Skill's `SKILL.md`, run `mise run check`, copy the `digest` that the `skills`
gate reports into `expected_digest` in that Skill's `package.toml`, and run it again.

Install it at a release tag. To upgrade, point the same library entry at the next tag with
`skills-manager-cli skills set-source --git-url` and the tree URL of the code block below. When
the new tag's content differs from the entry's, `set-source` refuses until you pass `--force`;
confirm with the owner before forcing.
`skills-manager-cli skills install` adds the Skill to the library and deploys nothing;
`skills-manager-cli skills deploy --agent AGENT hengyangds--data-department-work` links the
library entry into each named Agent's Skill folder, whose key `skills-manager-cli agents list`
shows. A deployed link follows the library when the entry is updated. The Skill's description and
"When to Use" list mirror the routes of the [task map](../../docs/README.md), so a route added
there needs a trigger here too. Deployed links and other copies an Agent host keeps in its own
folder come from these files and are not tracked here.

```text
skills-manager-cli skills install https://github.com/HengYangDS/data-department-work-guidelines/tree/vX.Y.Z/.agents/skills/data-department-work
skills-manager-cli skills deploy --agent AGENT hengyangds--data-department-work
npx skills add HengYangDS/data-department-work-guidelines@vX.Y.Z --skill data-department-work
```

A project names its release in its own `AGENTS.md`, for example:

```text
For Data Department work, follow the task map of
https://github.com/HengYangDS/data-department-work-guidelines at vX.Y.Z.
```
