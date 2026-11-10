lance-nd stores N-dimensional Arrow arrays in a [Lance](https://lancedb.github.io/lance/)
table, one nd record batch per row. Use it from Rust, or from Python with
xarray datasets. The [README](https://github.com/robinskil/lance-nd) gives
a short start.

## Concepts

These pages apply to Rust and to Python.

| Page | Contents |
|---|---|
| [Table layout](Table-Layout) | The nd-arrow data model, the columns of a table, schema evolution, rows and chunks. |
| [Object stores](Object-Stores) | S3, Google Cloud Storage and Azure, and the S3 tests. |

## Rust

The `lance-nd` crate. The [API documentation](https://docs.rs/lance-nd) is
on docs.rs.

| Page | Contents |
|---|---|
| [Writing](Writing) | The write functions, `NdWriter`, errors, fragments, casting, widen and column encoding. |
| [Reading and filters](Reading-and-Filters) | Stats, pruning and the three filter APIs. |
| [Delete, compact and versions](Maintenance) | Delete rows, compact fragments, free disk space and restore versions. |

## Python

The `lance_nd` package on [PyPI](https://pypi.org/project/lance_nd/).

| Page | Contents |
|---|---|
| [Python](Python) | Install, a short example and the chapters. |
| [Getting started](Python-Getting-Started) | Your first table in a few minutes. |
| [Create a table](Python-Create-a-Table) | A new table, stats, compression, overwrite and fragment size. |
| [Add datasets](Python-Add-Datasets) | Append datasets, many files, errors, new variables, type casts and dask chunks. |
| [Read datasets](Python-Read-Datasets) | Scan, select variables, filter on attributes and values, prune with stats. |
| [Delete datasets](Python-Delete-Datasets) | Delete one dataset or many datasets with one filter. |
| [Replace datasets](Python-Replace-Datasets) | Delete the old datasets and add the new datasets. |
| [Compact a table](Python-Compact) | Merge small fragments and remove deleted rows. |
| [Versions and disk space](Python-Versions) | Read earlier versions, undo a change and free disk space. |
| [Maintain a collection](Python-Maintain-a-Collection) | A routine for a collection that gets new files each day. |
| [API reference](Python-API-Reference) | Each function, option, error and encoding rule. |

## Specifications

- [FORMAT.md](https://github.com/robinskil/lance-nd/blob/main/FORMAT.md) for the lance-nd table.
- The [nd-arrow FORMAT.md](https://github.com/robinskil/nd-arrow-array/blob/main/FORMAT.md)
  for the nd-arrow encoding.
