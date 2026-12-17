# Tasks: repair-two-stale-pointers

- [x] 1.1 Replace the bare path to the record form in `docs/decisions/README.md` with a link to
      that section of the locked ETHOS release. Met when the sentence holds one Markdown link
      whose target is `https://github.com/HengYangDS/ethos/blob/v0.2.0-beta.15/docs/governance/docs-registry.md#decision-records`,
      no bare `docs/governance/` path remains, and no other line of the page changes.
- [x] 1.2 Show `v11.0.0` as `README.md`'s example of an exact edition. Met when the example names
      `v11.0.0`, the sentence keeps its rule, and no other line of the page changes.
- [x] 1.3 Record both edits under `Unreleased > Changed` in `CHANGELOG.md`, each naming what moved
      and why. Met when two entries appear there and a released section is untouched.
- [x] 2.1 Run `mise run check` on the committed head. Met when it reports `pass` with every gate
      passing and the head it names is the committed one. 893d09ca passes with every gate
      passing.
- [x] 2.2 Prove the committed head with `ethos prove --execute --full --change
      repair-two-stale-pointers --expect-head OID --json`. Met when its candidate and accepted
      results both pass and it issues an Attestation for that head. 97fa8da7 proves `pass` with
      an Attestation, every gate passing under the host ticket.
