Delete rows with an exact predicate on the table columns, then compact the
table and remove the files of old versions:

```rust
use std::time::Duration;
use lance_nd::{CompactOptions, cleanup_old_versions, compact, delete};

let deleted = delete(&mut table, "__global_attrs__.id = 'a'").await?;
compact(&mut table, &CompactOptions::default()).await?;
cleanup_old_versions(&table, Duration::from_secs(7 * 24 * 60 * 60)).await?;
```

- `delete` takes Lance SQL, and `delete_expr` takes a DataFusion `Expr`.
  Lance gets the predicate with no change. A delete does not use the stats,
  because a stats filter keeps rows that do not match. A filter on values
  must be exact, for example `array_has(sst.values, 5.0)`.
- A delete marks rows in deletion files. It does not rewrite data files.
- `compact` aims for fragments of 128 MiB on disk. It merges small
  fragments, splits fragments above twice the target, and writes again
  each fragment with at least 10% deleted rows, without them.
  `CompactOptions` changes these limits.
- A fragment is small when its live rows are below
  `CompactOptions::small_fragment_bytes` (64 MiB) on disk. Deleted rows do
  not count. Small fragments merge from anywhere in the table, by these
  rules:
  1. The small fragments with the same variables are one group.
  2. A group joins the narrowest group that holds each of its variables.
  3. Two groups that share a variable merge when they have at most
     `CompactOptions::max_group_variables` (64) variables together.
  A small fragment without a fragment to merge with stays as it is.
- The plan reads only the manifest: the size on disk, the row counts and
  the variables of each fragment. Each row counts as the mean row of its
  fragment, so the new sizes are not exact. A row is never split.
- Each group streams its rows to new fragments with one data file each, in
  read steps of about 64 MiB on disk. Groups rewrite in parallel within
  `CompactOptions::memory_limit` (4 GiB). The row order does not stay.
- Each delete and compaction makes a new table version. The files of old
  versions stay on disk until `cleanup_old_versions` removes them. A reader
  that still uses a removed version fails, so keep a margin.

lance-nd writes the compacted fragments itself. Lance reads the arrays of
an absent variable as null, but it rejects these nulls in a write, so its
own compaction fails on a lance-nd table.

## Versions

Each commit makes a new table version. `versions(&table)` lists the
versions that still have their files. `checkout(&table, version)` gives an
earlier version to read. `restore(&mut table, version)` makes the content
of an earlier version the latest version, in a new commit.
