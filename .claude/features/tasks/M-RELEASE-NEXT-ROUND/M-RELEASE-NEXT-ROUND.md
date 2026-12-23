---
id: M-RELEASE-NEXT-ROUND
title: "Release in the next round: README with the npm install command"
status: todo
priority: P2
owner:
epic:
spec: none
created: 2026-12-23
closed:
note:
---

## Context
No release now, by the owner's decision. It has to be made in the next release round.

Waiting since v0.1.1, package contents only (code in `bin/` and `src/` is unchanged):
- 9cd9548 (PR #5): README names `npm install -g brewpage@0.1.1`; the 0.1.0 section of `RELEASE-NOTES.md` no longer says npm is coming soon.
- 1819e0c: author link at the end of the README.

For whom: people who find the package on npm. Its page shows the README of the last published version, "npm: coming soon", until a new version is published. The text of the GitHub release v0.1.0 has the same old statement, and a new release does not change it.

The release also runs action versions for the first time that changed in 5f5a875 (PR #3): `release.yml` and `npm-publish.yml` have not run since. The other commits since v0.1.1 change only CI and assistant files; nothing of them is in the package.

Steps, rules in `.claude/agents/release-engineer.md`:
1. `git log v0.1.1..origin/main -- bin src README.md RELEASE-NOTES.md LICENSE package.json`: add what came later. Only texts waiting: a patch version.
2. Bump `package.json`, a new section in `RELEASE-NOTES.md`, all version numbers in the README install commands. `npm test`, package file list as in `ci.yml`, CI on `main` green.
3. Push the tag; `release.yml` makes the GitHub Release.
4. Start `npm-publish.yml` with `dry_run` on, then off. It has not published a version yet: if npm refuses, the owner sets the trusted publisher.
5. Give the new version and its checksum to the Homebrew formula (other repository).
6. Correct the npm sentence in the text of the GitHub release v0.1.0 (`gh release edit v0.1.0 --notes-file <file>`), from the 0.1.0 section of `RELEASE-NOTES.md`.

## Acceptance
- [ ] S1 The new GitHub Release has the tarball, `SHA256SUMS` and the notes
- [ ] S2 `npm view brewpage version` prints the new version, and `npm view brewpage readme` has the npm install command and no "coming soon"
- [ ] S3 `npm install -g brewpage@<new version>` and the Homebrew install both give `brewpage --version` with the new version
- [ ] S4 The text of the GitHub release v0.1.0 no longer says "npm is coming soon"
