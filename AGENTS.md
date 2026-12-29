---
last_updated: "2026-12-24"
update_every: 10d
---

# BrewPage CLI

- Start in `bin/brewpage.js`. `src/` handles arguments, API calls and receipt storage. See [usage](README.md#usage), [output](README.md#output), [exit codes](README.md#exit-codes) and [receipts](README.md#receipts-and-privacy).
- Keep publication unlisted unless explicitly requested. Only the share link goes to stdout on publish. Use the local stub and temporary receipts in tests; never commit owner tokens or management links.
- Node 22+, no dependencies. Run `npm test` and compare `npm pack --dry-run --json` with [CI’s file list](.github/workflows/ci.yml). Keep agent guides out of the npm package.
- On version bumps, update `version` in `package.json`, prepend a `## X.Y.Z` section to the [release history](RELEASE-NOTES.md) and update every version in the [README install commands](README.md#install), including release URLs, tarball filenames and the npm pin.
- Pin GitHub Actions to exact `@vX.Y.Z` tags in CI and release workflows.
