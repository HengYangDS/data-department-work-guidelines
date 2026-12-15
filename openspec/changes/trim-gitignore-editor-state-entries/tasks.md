# Tasks: trim-gitignore-editor-state-entries

- [x] 1.1 Remove `.idea/` and `.serena/` lines from `.gitignore`. Met when `.gitignore` retains
      only `build/`, `.ethos/state/` and `.DS_Store` and the diff touches no other line.
- [x] 1.2 Add binary overrides to `.gitattributes` for common binary types. Met when the file
      retains `* text=auto eol=lf` and adds explicit `binary` declarations for image, font, and
      archive types, and no existing tracked file changes.
- [x] 1.3 Add Changed entries to `CHANGELOG.md` recording both changes and their reasons.
      Met when two entries appear under `Unreleased > Changed`.
- [ ] 2.1 Run `mise run check` on the committed head. Met when it exits 0 with every gate passing.
