# anydb_fts

Multiple protocols share the same sharded inverted index. Writes append changes, while queries merge compressed shards with uncompressed changes; the background process organizes data by page. Compute nodes only need to maintain the index key space and tokenization configuration.

## Query example

Run `cargo run -p anydb_fts --example posting` in the repository root. The example matches documents containing both the word `rust` and tokens starting with `dat`, then prints the two key ranges read by the prefix query.

```rust
use std::{
  error::Error,
  io::{Write, stdout},
};

use anydb_base::IndexId;
use anydb_fts::{gin::ShardedGin, key::GinConfig};
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

fn main() -> Result<(), Box<dyn Error>> {
  let gin = ShardedGin::new(GinConfig::new(1024, IndexId::new(7)))?;
  let query = TsQuery::lexeme("rust") & TsQuery::prefix("dat");
  let vector = TsVector::from_text("Rust database", TsConfig::Simple);
  assert!(query.matches(&vector));

  let key = gin.key();
  let mut out = stdout().lock();
  writeln!(out, "{:?}", key.chunk_prefix_span("dat"))?;
  writeln!(out, "{:?}", key.delta_prefix_span("dat"))?;
  Ok(())
}
```

Existing transactions can be connected to the index using `store::KvGinStore::new(&mut txn)`. `ShardedGin::search` returns results in ascending document ID order. `search_handle_li` reads primary key handles only for documents that ultimately match. Phrase and weighted queries first filter candidate documents, then read token positions and weights by page for verification.

## Intersection of multiple terms

Each shard covers 65,536 consecutive document IDs. For precise term intersection, the shard for the first term is read first, followed by pages containing shards that might still match the remaining terms. If the intersection becomes empty, the current conjunction skips its remaining prefixes and exclusion conditions, while other outer branches proceed normally.

Sparse shards can use [Elias–Fano coding](https://crates.io/crates/eliasfano). During reading, the full payload and upper bound of offsets are validated, and intersections are computed directly on borrowed bytes. When there are few candidates, the process jumps to the next possible matching offset; when the numbers are similar, they are merged sequentially. With more candidates, inverted entries are traversed and the candidate bitmap is queried. Other shards use [Roaring bitmaps](https://crates.io/crates/roaring).

## Prefixes and increments

Compressed shards and increment records are each scanned once in key order. Both sides are aligned using escaped tokens with delimiters, retaining only the increment for the current term and their respective read pages. A deletion record for one term does not erase a match for the same document from another term.

`insert_text` tokenizes according to the index configuration, while `insert` accepts a pre-generated `TsVector`. `delete_at` writes a deletion record. For the same document offset, changes are applied by generation, with the latest operation taking effect. `compact_page_li` merges only completed generations. When the scan reaches the end of a range, changes from active generations may still exist.

## Storage interface

A custom storage implementation implements `store::GinStore`. Range scans return keys in ascending order. Batch reads return items in the input order, with missing items represented as `None`. A mismatch in the number of items causes an error, preventing subsequent results from being associated with the wrong shard.

`key::GinConfig` specifies the physical table and index number. Non-SQL engines can use `ShardedGin::with_prefix` to specify their own logical key prefix. Zero bytes and delimiters in tokens are encoded with escaping. Corrupted tokens, shards, or increment records abort the current read.
