---
subject: data-department-work-guidelines:configuration
role: reference
state: canonical
relations:
  current_owner: checks-and-ci.md
---

# Configuration

Use this map to find the native input for a check. [Contributing](../../CONTRIBUTING.md)
owns the commands; [source checks and CI](checks-and-ci.md) owns their
boundaries. Common rules come from the installed ETHOS product, not this map.

| Check or operation                        | Current native input                                                                                                       |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Markdown, code, JSON, and YAML formatting | [Installed ETHOS](checks-and-ci.md#proof-and-configuration), using its shipped Prettier policy                             |
| Configuration syntax and formatting       | [Installed ETHOS](checks-and-ci.md#proof-and-configuration)                                                                |
| TOML formatting                           | [Installed ETHOS](checks-and-ci.md#proof-and-configuration), using its shipped Taplo policy                                |
| Non-spacing Markdown checks               | [Installed ETHOS](checks-and-ci.md#proof-and-configuration), using shared native policy                                    |
| English prose and department terms        | Installed `prose`, with a temporary [spelling increment](../../.config/checks/vale/vale.ini) and vocabulary                |
| Committed local links and fragments       | Installed `markdown-links`, using its shipped Lychee policy                                                                |
| External links at release                 | `external-links` in the [repository gate registry](../../system/gates.toml), using installed ETHOS's shipped Lychee policy |
| Agent Skill package                       | `skills` in the [repository gate registry](../../system/gates.toml), using installed ETHOS's packaged provider             |
| ETHOS installation                        | [Mise configuration](../../.config/mise/config.toml) and [lock](../../.config/mise/mise.lock)                              |
| Generated CI parameters                   | [Verification parameters](../../.config/ci/verification.toml)                                                              |
| CI runner command prerequisites           | [Runner declarations](../../.config/ci/runners.toml)                                                                       |

## Change a native input

Use the consumer's supported format. Vale requires INI for its main
configuration and text for vocabulary. The shipped policy owns common styles;
the repository retains only a temporary spelling increment pending shared
corpus and vocabulary qualification. Do not add format converters or duplicate
declarations.

Mise installs only the locked ETHOS release; ETHOS supplies its own Node and
native tools. Mise discovers the project configuration and adjacent lock, then
scopes ETHOS to its child command. [Making ETHOS available](../../CONTRIBUTING.md#make-ethos-available)
owns setup and CI isolation. The installed common model generates both Forges'
pipelines from the verification parameters; `mise run check` refuses drift.

Run `mise run check` before a commit, and `mise run fix --expect-head OID` with
the current commit OID to apply formatting. Both invoke installed ETHOS's native
formatter, and `check` then runs every planned gate; preview uses
`ethos lane format --json`. Fix requires exact Work Lane admission before
writing. Native formatting preserves literal examples and prose wrapping; a
style check does not establish factual accuracy or semantic fidelity.
For wording and reader judgment, use the [communication guidance](../communicate.md).

Review an input change with its consumers and current findings. Keep each
native check until its accepted replacement qualifies the same source and
execution boundaries, then retire the replaced input and its references in
that migration. [Tool supply](checks-and-ci.md#tool-supply)
owns artifact approvals and their limits. This map adds no second rule or
exception policy.
