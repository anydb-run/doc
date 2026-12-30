# fsst_str

A short-string compression library based on the FSST static symbol table algorithm, supporting independent single-entry decompression and no_std environments.

Suitable for highly repetitive short texts such as URLs, file paths, tenant keys, and log fields.

Leverages [fearless_simd](https://crates.io/crates/fearless_simd) to scan escape bytes, taking a branchless symbol-copy path on blocks without escapes.

${ ./bench.md }

## Features

- Random-access decompression of a single short string without decompressing the entire block
- Multi-round iterative training of the static symbol table, selecting high-frequency short strings by benefit
- Deterministic compact symbol table serialization with strict format validation; corrupted input returns errors without panicking
- Escape scanning uses portable safe SIMD with runtime instruction-set detection enabled by default; with default features disabled, it can be used in no_std environments
- Zero unsafe code, zero additional runtime dependencies

## Usage Demo

```rust
use fsst_str::{Compressor, Decompressor};

fn main() {
  let sample_li = [
    "https://api.example.com/v1/tenants/acme/users/1001/profile",
    "https://api.example.com/v1/tenants/acme/users/1002/settings",
    "https://api.example.com/v1/tenants/globex/orders/2048/items",
    "https://api.example.com/v1/tenants/globex/invoices/8096/pdf",
    "tenant:acme:region:us-east-1:table:user_events:shard:0001",
    "tenant:globex:region:eu-west-1:table:user_events:shard:0002",
  ];

  // Train a static symbol table from samples
  let compressor = Compressor::train(&sample_li);
  // Serialize the symbol table and strictly validate deserialization
  let table_bytes = compressor.decompressor().to_bytes();
  let decompressor = Decompressor::from_bytes(&table_bytes).expect("valid table");

  let mut encoded = Vec::new();
  let mut decoded = Vec::new();

  let mut raw_total = 0usize;
  let mut enc_total = 0usize;

  for &item in &sample_li {
    // Reuse the output buffer for compression and decompression
    compressor.compress(item.as_bytes(), &mut encoded);
    decompressor
      .decompress(&encoded, &mut decoded)
      .expect("valid stream");
    assert_eq!(decoded, item.as_bytes());
    raw_total += item.len();
    enc_total += encoded.len();
  }

  let ratio = enc_total as f64 / raw_total as f64;
  println!(
    "symbols={} raw={} encoded={} ratio={ratio:.3} table={}",
    compressor.symbol_count(),
    raw_total,
    enc_total,
    table_bytes.len()
  );
}
```

## API Reference

### Compressor

- `train`: takes a slice of samples, performs multi-round iterative training, and builds a compressor
- `compress`: clears the output buffer and writes the compressed byte stream, convenient for reuse in loops
- `compress_vec`: compresses and returns a newly allocated byte array
- `decompressor`: creates an independent decompressor sharing the same symbol table
- `symbol_count`: returns the number of symbols in the current symbol table

### Decompressor

- `to_bytes`: exports the symbol table as a deterministic byte sequence
- `from_bytes`: validates the magic number, version, length, and payload bounds before loading the symbol table
- `decompress`: clears the output buffer and performs independent single-entry decompression
- `decompress_vec`: decompresses and returns a newly allocated byte array
- `symbol_count`: returns the number of symbols in the current symbol table

### Error

- `InvalidFormat`: invalid magic number, version, or trailing byte layout
- `Truncated`: table metadata, table payload, or escape byte stream is truncated
- `InvalidSymbolCode`: the compressed stream references a code outside the range of the current symbol table
- `InvalidTable`: the serialized symbol table declares an invalid symbol length

## Status

This crate is retained and scheduled for mainline integration for cold column short text block compression.

The main repository wiring task is tracked as `R2L1_10` in the outer board. Once landed, the tiered compression codec selects this crate by column type.
