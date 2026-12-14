# Design Structure Matrix (DSM) of the Go internal packages

**Source.** The matrix comes from the real imports of the packages under `src/server/internal/`.
The command, run from `src/server/`, was:

```sh
go list -f '{{.ImportPath}} {{join .Imports " "}}' ./internal/...
```

`.Imports` lists the imports of the non-test files only. Test-only imports (`_test.go`) are not in the matrix.
Only imports between `server/internal/...` packages are shown. Standard library and third-party imports
(for example PocketBase) are left out.

## Matrix

A cell has **X** when the package in the row imports the package in the column. The diagonal is `·`.
"out" counts the internal packages a row imports. "in" counts the internal packages that import a column.

| row imports col | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | out |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. `audit` | · |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |
| 2. `collections` |  | · |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |
| 3. `config` |  |  | · |  |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |
| 4. `dberr` |  |  |  | · |  |  |  |  |  |  |  |  |  |  |  |  |  | 0 |
| 5. `pbfilter` |  |  |  |  | · |  |  |  |  |  |  |  |  |  |  |  |  | 0 |
| 6. `snapshotpayload` |  |  |  |  |  | · |  |  |  |  |  |  |  |  |  |  |  | 0 |
| 7. `testseed` |  |  |  |  |  |  | · |  |  |  |  |  |  |  |  |  |  | 0 |
| 8. `normalizer` | X |  |  |  |  |  |  | · |  |  |  |  |  |  |  |  |  | 1 |
| 9. `diff` |  |  |  |  |  |  |  | X | · |  |  |  |  |  |  |  |  | 1 |
| 10. `events` |  |  |  |  |  |  |  | X | X | · |  |  |  |  |  |  |  | 2 |
| 11. `ojs` | X |  |  |  |  |  |  | X |  |  | · |  |  |  |  |  |  | 2 |
| 12. `collector` | X |  | X |  |  |  |  | X |  |  | X | · |  |  |  |  |  | 4 |
| 13. `notifications` |  | X |  | X |  |  |  |  |  | X |  |  | · |  |  |  |  | 3 |
| 14. `email` |  | X |  | X |  |  |  |  |  | X |  |  | X | · |  |  |  | 4 |
| 15. `editorial` |  | X |  | X | X | X |  | X |  | X | X | X | X | X | · |  |  | 10 |
| 16. `state` | X | X |  | X |  | X |  | X | X | X |  | X |  |  |  | · |  | 8 |
| 17. `monitoring` | X | X |  |  | X | X |  | X |  | X |  |  |  |  | X |  | · | 7 |
| **in** | 5 | 5 | 1 | 4 | 2 | 3 | 0 | 7 | 2 | 5 | 2 | 2 | 2 | 1 | 1 | 0 | 0 | |

## Reading guide

- **Order.** The rows are in dependency order: a package comes after every package it imports. With
  this order, every X is below the diagonal. No X is above the diagonal, so the packages have no
  import cycle. (The Go compiler also forbids import cycles.)
- **Bottom of the stack (rows 1 to 7).** `audit`, `collections`, `config`, `dberr`, `pbfilter`,
  `snapshotpayload` and `testseed` import no other internal package. `audit` and `collections` have
  the highest "in" counts after `normalizer`: many packages use the audit artifacts and the collection names.
- **Domain core (rows 8 to 10).** `normalizer` holds the normalized cycle model. It is the most imported
  package (in = 7). `diff` compares two normalized cycles, and `events` turns the changes into events.
- **OJS boundary (rows 11 and 12).** `ojs` is the OJS client. `collector` uses it, with `config` and
  `normalizer`, to produce one collected cycle.
- **Delivery (rows 13 and 14).** `notifications` creates pending notifications from rule matches. `email`
  imports `notifications` and sends the notification emails.
- **Orchestration and views (rows 15 to 17).** `editorial` has the most outgoing imports (out = 10): it
  is the cycle coordinator. `state` persists cycles, snapshots and events. `monitoring` builds the
  dashboard and imports `editorial`. No internal package imports `state` or `monitoring`; only the
  `main` package does.
- **`testseed`** imports no internal package, and no non-test file imports it.
- **The `main` package** (`src/server/*.go`, not in the matrix) imports `audit`, `collections`, `collector`,
  `config`, `editorial`, `email`, `monitoring`, `notifications`, `ojs` and `state`. It wires them
  together (`main.go`).
