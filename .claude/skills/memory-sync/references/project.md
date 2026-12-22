---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-22"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|
| `README.md` | check | cli-developer | document for readers; its tables must match the code |

## Facts

| Claim | How to verify |
|---|---|
| Node version the package needs | `node -p "require('./package.json').engines.node"` |
| no dependencies: count of dependency fields is 0 | `node -p "Object.keys(require('./package.json')).filter(k => /ependencies/.test(k)).length"` |
| test command and its file pattern | `node -p "require('./package.json').scripts.test"` |
| files that go into the npm package | `node -p "require('./package.json').files.join(' ')"` |
| CI's exact package file list `WANT` | `rg -n 'WANT=' .github/workflows/ci.yml` |
| CI skips pushes to main that change only the guides | `rg -n 'paths-ignore' .github/workflows/ci.yml` |
| action tags are exact and equal in all workflows | `rg -n 'uses:' .github/workflows` |
| Node versions in CI and release | `rg -n 'node-version:\|node: \[' .github/workflows` |
| import direction cli, receipts, api | `rg -n '^import .* from "\./' src` |
| `send` is the only place that calls `fetch` | `rg -n 'fetch\(' src` |
| number of `clean` calls, one match is its definition | `rg -c 'clean\(' src` |
| number of test cases in the table | `rg -c '^  row\(' test/cli.test.js` |
| exit codes | `rg -n -A3 'export const EXIT' src/api.js` |
| version has one source | `rg -n 'VERSION =' src/api.js` |
| release starts on a tag and compares it with the package version | `rg -n 'tags:\|RELEASE_TAG" !=' .github/workflows/release.yml` |
| npm publish is manual and a dry run by default | `rg -n 'default: true\|workflow_dispatch' .github/workflows/npm-publish.yml` |

## House rules

| What | Rule |
|---|---|
| Public repository | no home folder path, e-mail address, private project or server name in any file |
| Agent guides | stay out of the npm package; `npm pack --dry-run --json` shows its files |
| Shared guide | project rules live in `AGENTS.md`; `CLAUDE.md` only points to it |
| Agents | after an edit `claude plugin validate .claude/agents` passes |
