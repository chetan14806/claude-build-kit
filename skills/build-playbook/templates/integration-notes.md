# Integration notes

Requests that cross work-package boundaries. A builder adds a request as a new row at the end of the Open table: append only, with a fresh read first, because other builders edit this file at the same time. The orchestrator routes each request to the file's owner and moves it to Done once verified.

## Open

| # | From WP | To (file owner) | Request | Why | Status |
|---|---|---|---|---|---|
| 1 | | | | | open |

## Done

| # | Request | Resolved by | Verified how |
|---|---|---|---|

## Needs real-world evidence
Items that can't be settled in code (real accounts, live models, devices, deployment, human holdouts). They become the owner's checklist.

- [ ]
