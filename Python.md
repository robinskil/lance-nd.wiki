`lance_nd` stores `xarray` datasets in a [Lance](https://lancedb.github.io/lance/)
table, one dataset per row. Open your NetCDF files with xarray and write
each dataset to the table. You can then read, delete and replace datasets,
and the table keeps each earlier version.

```bash
pip install lance_nd
```

<!-- no-run -->
```python
from pathlib import Path

import xarray as xr
import lance_nd

# Write each NetCDF file as one row.
with lance_nd.create("profiles.lance", stats=True) as writer:
    for path in sorted(Path("profiles").glob("*.nc")):
        with xr.open_dataset(path) as ds:
            writer.write(ds)

# Read the datasets with a temperature above 20.
table = lance_nd.open("profiles.lance")
for batch in table.scan(prune="TEMP.values > 20"):
    ds = batch.to_xarray()
```

## Getting started

[Getting started](Python-Getting-Started) explains what you can write,
makes your first table from NetCDF files and reads the datasets back, in a
few minutes.

## User guide

Each chapter explains one task, with examples that you can run.

| Chapter | Contents |
|---|---|
| [Create a table](Python-Create-a-Table) | A new table, stats, compression, overwrite and fragment size. |
| [Add datasets](Python-Add-Datasets) | Append files, many files, errors, new variables, type casts and dask chunks. |
| [Read datasets](Python-Read-Datasets) | Scan, select variables, filter on attributes and values, prune with stats. |
| [Delete datasets](Python-Delete-Datasets) | Delete one dataset or many datasets with one filter. |
| [Replace datasets](Python-Replace-Datasets) | Change datasets: delete the old datasets and add the new datasets. |
| [Compact a table](Python-Compact) | Merge small fragments and remove deleted rows. |
| [Versions and disk space](Python-Versions) | Read earlier versions, undo a change and free disk space. |
| [Maintain a collection](Python-Maintain-a-Collection) | A routine for a collection that gets new files each day. |

## Reference

- [API reference](Python-API-Reference): each function, option, error and
  encoding rule.
- [Object stores](Object-Stores): S3, Google Cloud Storage and Azure.
- [Table layout](Table-Layout): how a table stores the datasets.
