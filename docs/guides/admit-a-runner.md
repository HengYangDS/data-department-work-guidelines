---
subject: data-department-work-guidelines:admit-a-runner
role: how-to
state: canonical
relations: {}
---

# Admit a runner

On GitLab, Runners take tagged jobs only, review Runners at access level `not_protected` and
protected Runners at `ref_protected`. To admit a runner, run a job of the generated pipeline on it,
read the architecture its job log reports, check its identity, resources, isolation, and any
throughput it claims, and observe its registration, polling, and clone paths separately; an
unencrypted path needs an authorized risk decision bounded to an isolated network. For a protected
Runner, also check that it refuses a job from an unprotected proposal ref and runs one from a
protected ref once its project binding and account isolation are verified.

The [verification requirement](../../openspec/specs/verification/spec.md) states what review and
protected jobs must not share, and the [runner declarations](../../.config/ci/runners.toml) list
each Forge's command prerequisites.
