---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Testing conventions

## Bases and helpers

| Need | Copy from | Trap |
|---|---|---|
| Form of every test | `test/cli.test.js::ROWS` | one `row("GIVEN ... WHEN ... THEN ...", spec)` per case (20 of 20), no doc comments; add a row, not a new `it` |
| Level of a test | `test/cli.test.js::prepare` | every case runs `main` in process against a real local HTTP stub; no mocked `fetch`, no direct tests of `src/api.js` |
| Row defaults | `test/cli.test.js::row` | a spec states only what differs: empty stdin, no files, default stub |
| Expected result | `test/cli.test.js::NOTHING_SAVED` | compare the whole object: code, stdout, stderr, requests, receipt; a refused run still states its requests and `NOTHING_SAVED` |
| Expected requests | `test/cli.test.js::LIMITS_GET` | first in the list whenever the stub was reached, also when no upload follows; empty list for usage errors found before that |
| Successful API answer | `test/stub.js::published` | pass only the changed fields; the default has `manageUrl` and `ownerToken` |
| API error answer | `test/stub.js::failed` | arguments: status, error, message, extra body fields, headers |
| Stub server | `test/stub.js::startStub` | one `reply` for every path except `/api/limits`; a second endpoint needs a stub change |
| Smaller limits | `test/stub.js::LIMITS` | frozen only at the top level: spread the nested object too, never assign into it, the cases run concurrently |
| Failing receipt write | `test/cli.test.js::privateLines` | made with a 0500 folder in `setup`; run as root the write succeeds and the case fails |
| New secret value | `test/cli.test.js::PRIVATE` | add it there: each case checks that stdout holds none of them |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `test/cli.test.js::pick` | narrows the compared result; only the `--help` case uses it, for its long text | leave the default and compare the whole result |
