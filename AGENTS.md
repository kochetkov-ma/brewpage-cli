# BrewPage CLI

- Start in `bin/brewpage.js`; argument handling, API calls and receipt storage live in `src/`. For behavior, see [usage](README.md#usage), [output and exit codes](README.md#output) and [receipts](README.md#receipts-and-privacy).
- Keep publication unlisted unless explicitly requested. Only the share link goes to stdout on publish. Use the local stub and temporary receipts in tests; never commit owner tokens or management links.
- Node 22+, no dependencies. Run `npm test` and compare `npm pack --dry-run --json` with [CI’s file list](.github/workflows/ci.yml). Keep agent guides out of the npm package. See [release notes](RELEASE-NOTES.md) for version history.
- Pin GitHub Actions to exact `@vX.Y.Z` tags in CI and release workflows.
