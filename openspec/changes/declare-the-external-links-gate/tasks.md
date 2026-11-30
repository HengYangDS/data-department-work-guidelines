## 1. Live link check

- [ ] 1.1 Declare `external-links` in `system/gates.toml` and name it in `.ethos/profile.toml`;
      done when `ethos prove --host --execute --gate external-links` runs on the lane head and a
      full proof composes the registry.
- [ ] 1.2 Remove `.config/checks/lychee/lychee.toml`; done when `markdown-links` and
      `external-links` each report the shipped policy only and pass.
- [ ] 1.3 Modify the verification and quality requirements; done when
      `openspec validate declare-the-external-links-gate --strict` passes.
- [ ] 1.4 Rewrite step 5 of the release procedure, the setup section and the two governance pages,
      and add `Fixed` and `Changed` entries under `Unreleased`; done when the repository check and
      the eight single gates pass.
