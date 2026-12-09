Every command named here is light, except the repository's check and the full proof: each of those
runs as the child of one host ticket. No task changes a check, gate, specification or topic.

## 1. Entry

- [x] 1.1 Open `AGENTS.md` with the `agents_entry` paragraph of installed ETHOS 0.2.0-beta.14, word
      for word, keep the task-map pointer, and reduce the entry's own change sentence to its pointer
      to Contributing. Done when the 0.2.0-beta.14 runtime's paradigm report over the lane's tracked
      files names no `agents-entry` gap. Met 2026-12-09 15:32:14: no reported gap.
- [x] 1.2 Change the `Unreleased` Changelog entry that says the Agent entry only points the way so
      that it states what the entry now holds. Done when `ethos lane format --check --json` passes.
      Met 2026-12-09 15:32.

## 2. Verify

- [x] 2.1 Run the repository's check on the lane head. Done when `mise run check` passes. Met on
      `992a54be`, 2026-12-09 15:39:14 to 15:39:29, exit 0, nine gates.
- [x] 2.2 Run the full proof on the lane head. Done when it reports `proven`. Met on `992a54be`,
      2026-12-09 15:40:15 to 15:40:38: `proven`, nine gates.
