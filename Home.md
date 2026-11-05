lance-nd stores N-dimensional Arrow arrays in a [Lance](https://lancedb.github.io/lance/)
table, one nd record batch per row. The [README](https://github.com/robinskil/lance-nd) gives a short
start. These pages explain each part in depth.

| Page | Contents |
|---|---|
| [Table layout](Table-Layout) | The nd-arrow data model, the columns of a table, schema evolution, rows and chunks. |
| [Writing](Writing) | The write functions, `NdWriter`, errors, fragments, casting, widen and column encoding. |
| [Reading and filters](Reading-and-Filters) | Stats, pruning and the three filter APIs. |
| [Object stores](Object-Stores) | S3, Google Cloud Storage and Azure, and the S3 tests. |
| [Delete, compact and versions](Maintenance) | Delete rows, compact fragments, free disk space and restore versions. |
| [Python](Python) | The `lance_nd` Python package: writer rules, chunks, options, scans and encoding rules. |

The specifications:

- [FORMAT.md](https://github.com/robinskil/lance-nd/blob/main/FORMAT.md) for the lance-nd table.
- The [nd-arrow FORMAT.md](https://github.com/robinskil/nd-arrow-array/blob/main/FORMAT.md)
  for the nd-arrow encoding.
