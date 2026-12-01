# Agent Skills

[`data-department-work`](data-department-work/SKILL.md) routes an Agent doing
Data Department work in another repository to the task map at the edition that
project names. It states no rule; the topics do.

Copies under an Agent host's own Skill directory are untracked projections of
this directory. Install the Skill at a release tag, then reinstall at the next
tag to upgrade:

```text
skills-manager-cli skills install https://github.com/HengYangDS/data-department-work-guidelines/tree/vX.Y.Z/.agents/skills/data-department-work
npx skills add HengYangDS/data-department-work-guidelines@vX.Y.Z --skill data-department-work
```

A project names its edition in its own `AGENTS.md`, for example: "For Data
Department work, follow the [task map](https://github.com/HengYangDS/data-department-work-guidelines/blob/vX.Y.Z/docs/README.md)
at vX.Y.Z."
