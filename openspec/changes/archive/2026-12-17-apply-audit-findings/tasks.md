# Tasks: apply-audit-findings

- [x] 1.1 Name the signature cause of a refused push in `CONTRIBUTING.md` beside the check cause,
      with its `verification.reason`, the statement that a run cannot clear it, and the repair that
      does. Met when [Prove and land](../../../../CONTRIBUTING.md#prove-and-land) states both causes and a
      reader can tell from that section alone that the proposal-ref route does not apply to the
      second.
- [x] 1.2 Drop the `.ethos/state/` line from `.gitignore` and the clause of its comment that spoke
      of native local state. Met when `build/` is the only entry under "Generated output." and the
      diff touches no other line of the file.
- [x] 1.3 Correct the 11.1.0 `.gitignore` note in `CHANGELOG.md` under `Unreleased`, replace its
      count, and record each change of this one. Met when the released 11.1.0 section is
      byte-identical to `v11.1.0`'s, the `Unreleased` entry corrects the `.ethos/state/` claim and
      states no tracked-file count that `git ls-tree -r --name-only HEAD | wc -l` contradicts, and
      an entry under Changed states each of the five changes.
- [x] 1.4 Reduce the "Assess a period" entry in `docs/README.md` to its link and purpose. Met when
      the entry names no assessor and its line links to `grow.md#assess-fairly`, which still states
      the split.
- [x] 1.5 Drop the release-age comment in `.config/mise/config.toml`. Met when
      `minimum_release_age = "24h"` keeps its value and the setting block states no rule about
      which tools it governs.
- [x] 2.1 Run the repository's own check (`mise run check`) on the committed head. Met when it
      exits 0 with every gate passing.
