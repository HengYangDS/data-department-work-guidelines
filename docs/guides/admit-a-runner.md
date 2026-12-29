---
subject: data-department-work-guidelines:admit-a-runner
role: how-to
state: canonical
relations: {}
---

# Admit a runner

A maintainer runs these steps before a job of the generated pipeline depends on a runner; the
generated pipeline already exists. The [verification requirement](../../openspec/specs/verification/spec.md)
states what review and protected jobs must not share, and the [runner declarations](../../.config/ci/runners.toml)
list each Forge's command prerequisites. The runner is admitted when steps 1 to 4 are read and
the evidence of step 5 is kept.

1. **Check what the runner accepts.** On GitLab, Runners take tagged jobs only, review Runners
   at access level `not_protected` and protected Runners at `ref_protected`.
2. **Run one job of the generated pipeline on it** and read from its job log the architecture,
   its identity, its resources, its isolation, and any throughput it claims.
3. **Observe its registration, polling, and clone paths separately.** An unencrypted path needs
   an authorized risk decision bounded to an isolated network.
4. **For a protected Runner, check the refusal.** Once its project binding and account isolation
   are verified, check that it refuses a job from an unprotected proposal ref and runs one from a
   protected ref.
5. **Record the evidence.** Keep the job log and each reading with the Change; the runner is
   admitted when every step above is read and recorded.
