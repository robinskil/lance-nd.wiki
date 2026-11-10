`Table.delete()` deletes the datasets that match a filter. One call can
delete one dataset, many datasets or all datasets, in one commit.

<details>
<summary>Example data for this page</summary>

The examples use six CTD profiles from two cruises, see
[Getting started](Python-Getting-Started#the-example-data). Run this
block first to make the table `profiles.lance`.

```python
import numpy as np
import pandas as pd
import xarray as xr

import lance_nd


def profile(station, cruise, lat, lon, levels, time):
    depth = np.arange(levels, dtype="float64") * 10.0
    return xr.Dataset(
        {
            "TEMP": ("depth", 15.0 - depth / 100.0, {"units": "degree_Celsius"}),
            "PSAL": ("depth", 35.0 + depth / 1000.0, {"units": "psu"}),
            "LATITUDE": ((), lat),
            "LONGITUDE": ((), lon),
            "TIME": ((), pd.Timestamp(time)),
        },
        coords={"depth": ("depth", depth, {"units": "m"})},
        attrs={"station": station, "cruise": cruise},
    )


def profiles():
    return [
        profile("A1", "cruise-1", 52.5, 4.0, 50, "2026-06-01"),
        profile("A2", "cruise-1", 53.0, 4.5, 80, "2026-06-02"),
        profile("A3", "cruise-1", 60.0, 2.0, 120, "2026-06-03"),
        profile("B1", "cruise-2", 54.0, 3.0, 60, "2026-07-01"),
        profile("B2", "cruise-2", 55.5, 3.5, 70, "2026-07-02"),
        profile("B3", "cruise-2", 57.0, 5.0, 90, "2026-07-03"),
    ]


def stations(table):
    """The station of each dataset in the table, in table order."""
    return [batch.to_xarray().attrs["station"] for batch in table.scan(project=[])]


with lance_nd.create("profiles.lance", mode="overwrite", stats=True) as writer:
    writer.write(profiles())
table = lance_nd.open("profiles.lance")
```

</details>

## Delete one dataset

```python
deleted = table.delete("__global_attrs__.station = 'A2'")
print(deleted, table.version, table.count_rows())
print(stations(table))
```

```text
1 2 5
['A1', 'A3', 'B1', 'B2', 'B3']
```

- `delete()` returns the number of deleted datasets.
- `delete()` commits a new version at once. `table` changes to the new
  version.
- The filter is the same Lance SQL as the `filter` of a scan, see
  [Read datasets](Python-Read-Datasets#filter-on-attributes).

## Delete many datasets

One filter can match many datasets. They are all deleted in one commit.

**A list of values** with `IN`:

```python
deleted = table.delete("__global_attrs__.station IN ('A1', 'B2')")
print(deleted, stations(table))
```

```text
2 ['A3', 'B1', 'B3']
```

**All datasets of a group**, here a cruise:

```python
table.restore(1)
deleted = table.delete("__global_attrs__.cruise = 'cruise-2'")
print(deleted, stations(table))
```

```text
3 ['A1', 'A2', 'A3']
```

`table.restore(1)` brings back the six datasets of version 1, see
[Versions](Python-Versions#undo-a-change). The next examples start with
it too.

**A pattern** with `LIKE`. `%` matches any text:

```python
table.restore(1)
print(table.delete("__global_attrs__.station LIKE 'B%'"), stations(table))
```

```text
3 ['A1', 'A2', 'A3']
```

**Two conditions** with `AND`, `OR` and `NOT`:

```python
table.restore(1)
f = "__global_attrs__.cruise = 'cruise-1' AND NOT __global_attrs__.station = 'A2'"
print(table.delete(f), stations(table))
```

```text
2 ['A2', 'B1', 'B2', 'B3']
```

**By value**, here all profiles north of 55°N:

```python
table.restore(1)
print(table.delete("LATITUDE.values[1] > 55"), stations(table))
```

```text
3 ['A1', 'A2', 'B1']
```

**By time**:

```python
table.restore(1)
print(table.delete("TIME.values[1] < TIMESTAMP '2026-07-01'"), stations(table))
```

```text
3 ['B1', 'B2', 'B3']
```

**By size**, here all profiles with more than 80 depth levels:

```python
table.restore(1)
print(table.delete("TEMP.dim_sizes[1] > 80"), stations(table))
```

```text
2 ['A1', 'A2', 'B1', 'B2']
```

**All datasets**:

```python
table.restore(1)
print(table.delete("true"), table.count_rows())
```

```text
6 0
```

The table stays, with its variables and its earlier versions.

## Delete a list from Python

Build an `IN` filter from a Python list. Double each single quote in the
values.

```python
def quoted(values):
    return ", ".join("'" + str(v).replace("'", "''") + "'" for v in values)


table.restore(1)
remove = ["A1", "A3", "B2"]
print(table.delete(f"__global_attrs__.station IN ({quoted(remove)})"), stations(table))
```

```text
3 ['A2', 'B1', 'B3']
```

A filter with `IN` and many values is one commit, so it is much faster
than one `delete()` for each value.

## Check before you delete

A scan with the same filter shows what a delete will remove:

```python
table.restore(1)
f = "__global_attrs__.cruise = 'cruise-1'"
print([b.to_xarray().attrs["station"] for b in table.scan(project=[], filter=f)])
print(table.delete(f))
```

```text
['A1', 'A2', 'A3']
3
```

## What a delete does

- The filter must match exactly. A delete does not use the stats, because
  `prune` keeps datasets that do not match.
- A filter that matches nothing deletes nothing, but it still makes a new
  version.
- A delete only marks the rows as deleted. The files on disk keep their
  size. [Compact](Python-Compact) rewrites the files without the deleted
  rows, and [cleanup](Python-Versions#free-disk-space) frees the disk space.
- The deleted datasets stay in the earlier versions. You can read them
  with `checkout()` and get them back with `restore()`, see
  [Versions](Python-Versions).
- To change a dataset, delete it and add the new dataset, see
  [Replace datasets](Python-Replace-Datasets).
