---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Project architecture

## Where things live

| Surface | Path | Note |
|---|---|---|
| Process globals | `bin/brewpage.js` | sets `process.exitCode`; `src/cli.js::main` returns the code and takes env and streams as arguments, no `process.exit` anywhere |
| Shared base | `src/api.js` | also owns `EXIT`, `CliError`, `VERSION` and `clean`; imports run `src/cli.js` to `src/receipts.js` to `src/api.js`, never back |

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| New file in `src/` | `.github/workflows/ci.yml::WANT` | add it to the list in `LC_ALL=C` order, else CI fails |
| New test file | `package.json` | the script runs `test/*.test.js` only: a subfolder or another suffix is skipped silently |
| Version bump | `package.json` | single source for `src/api.js::VERSION`; the install commands in `README.md` repeat the number by hand, nothing checks them |
| Release | `.github/workflows/release.yml` | a `v*` tag starts it; it stops unless the tag equals the `package.json` version and `RELEASE-NOTES.md` has a `## X.Y.Z` section with text |
| npm publish | `.github/workflows/npm-publish.yml` | manual start, dry run by default; publishes the tarball of the GitHub Release, never a fresh build |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `bin/brewpage.js` | the empty stdout `error` handler: a closed pipe must not end the run before the receipt is saved |
| `src/receipts.js::localUser` | throws where there is no `getuid` (Windows): no owner check, no secrets on disk; the CLI then exits 7 |
| `src/cli.js::keep` | prints the owner token and management link to stderr when saving fails: it is their only copy |
