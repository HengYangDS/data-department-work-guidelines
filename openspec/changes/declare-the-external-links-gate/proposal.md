## Why

Step 5 of the release procedure in `CONTRIBUTING.md` runs
`ethos prove --host --execute --gate external-links`. On 2026-10-28 ETHOS moved that gate out of
the registry it ships to every repository and into its own, so installed ETHOS 0.2.0-beta.12
refuses it as an unknown proof gate; the 10.3.0 release on 2026-11-30 met this. The same step's
fallback, two direct Lychee commands, failed on GitHub's `503` answers: the repository's Lychee
increment re-checks every external link online with no retries and without the GitHub handling
of the policy ETHOS ships. The department head decided on 2026-11-30 to open a Change for it.

## What Changes

- Declare the `external-links` gate in a repository gate registry, `system/gates.toml`, which
  `.ethos/profile.toml` names. It runs installed ETHOS's provider and stays out of both proof
  sets, so the documented command runs again.
- Remove `.config/checks/lychee/lychee.toml`. Every option it sets is already passed by ETHOS or
  set by the shipped policy, except `max_retries = 0`, which makes a passing link fail online.
- Step 5 runs the gate alone and says how to read failures on an unavailable unselected peer.
  The two direct Lychee commands go.
- `docs/governance/checks-and-ci.md` and `docs/governance/configuration.md` name the declared
  gate and the shipped Lychee policy.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. The requirement "Live links qualify the published edition" in the quality specification
already says what the gate does; this Change restores the command that meets it and uses the
official no-spec marker.

## Impact

`.ethos/profile.toml`, the new `system/gates.toml`, the removed `.config/checks/lychee/lychee.toml`,
`CONTRIBUTING.md`, two governance pages and `CHANGELOG.md`. No guidance page or rule changes. The
next release follows the new step 5.
