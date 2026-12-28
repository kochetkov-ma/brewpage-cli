---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Reference patterns

## CLI flow

| Work | Copy from | Keep / trap |
|---|---|---|
| New option | `src/cli.js::OPTIONS` | also update `src/cli.js::HELP` and the option table in `README.md`; nothing compares the three |
| New local check | `src/cli.js::run` | put it before `publish`: a failure after the upload leaves a live publication; that is why `receiptsPath` runs first |
| Step after the upload | `src/cli.js::keep` | the link is already on stdout: report on stderr and return an exit code, do not throw |
| New server notice | `src/cli.js::TOKEN_NOTICE` | unknown notices are printed as they come; filter by `code` only when the CLI prints its own line instead |
| Help text | `src/cli.js::HELP` | the links must stay the last block after a blank line, a test reads exactly that block |

## Errors and server data

| Work | Copy from | Keep / trap |
|---|---|---|
| Expected failure | `src/api.js::CliError` | any other error type ends as exit 1 "unexpected error"; extra stderr lines go in `details` |
| Bad argument | `src/cli.js::usage` | adds the `--help` hint; `src/api.js` and `src/receipts.js` throw `CliError` with `EXIT.USAGE` directly, without the hint |
| HTTP status to exit code | `src/api.js::exitFor` | a 400 whose message matches `TOO_LARGE` is exit 4, not 3; 408 and 5xx are exit 5 |
| New exit code | `src/api.js::EXIT` | scripts depend on the numbers: append, never renumber; list it in `src/cli.js::HELP` and `README.md` |
| Print server text | `src/api.js::clean` | single owner of control character removal, 10 calls; wrap every server value that goes to the terminal |

## API calls and files

| Work | Copy from | Keep / trap |
|---|---|---|
| New API request | `src/api.js::send` | only place that calls `fetch`: client headers, timeout, redirects refused; pass the timeout explicitly |
| Size or TTL limit | `src/api.js::getLimits` | caps come from the server on every run, never a constant; unreadable limits stop the upload with exit 5 |
| Extension to size cap | `src/api.js::fileLimit` | an ambiguous container belongs in `VIDEO` (the larger cap), so the local check never refuses what the server takes |
| Page format | `src/api.js::TEXT` | the CLI value `text` is `txt` in the API; without `--format` send no `format`, the server picks |
| Write private data | `src/receipts.js::saveReceipt` | file: owner and mode checked on the opened handle, with `O_NOFOLLOW`; folder: `lstat`, so a symlinked one is refused |
| Receipt fields | `src/receipts.js::receiptRecord` | `managementLink` is stored only when there is no `manageUrl` |
