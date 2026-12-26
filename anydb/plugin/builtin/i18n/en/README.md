# anydb_plugin

Single entry point for built-in pure-Rust PostgreSQL extensions, with compilation tailored by Cargo features.

Includes `pg_trgm`, `pgcrypto`, `uuid-ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector`, `hstore`, and `pgext`. After enabling the corresponding features, SQL `CREATE EXTENSION` directly binds to the pure-Rust provider, eliminating the need to install `.so` files. The `pg_abi` feature only declares native discovery capabilities to `builtin_plugin_set`; the C-ABI host resides in `anydb_pg_abi`.

## Usage

```rust
use anydb_plugin::builtin_plugin_set;

let set = builtin_plugin_set();
assert!(set.native_abi_enabled());
```

## Features

- `pg_trgm`: Trigram similarity and indexing support.
- `pgcrypto`: Digests, HMAC, symmetric encryption/decryption, and password hashing.
- `uuid_ossp`: UUID generation functions.
- `citext`: Case-insensitive text type.
- `unaccent`: Accent removal.
- `fuzzystrmatch`: String-matching functions such as Soundex, Levenshtein, and Metaphone.
- `pgvector`: Vector type, distance functions, and index access methods.
- `hstore`: Key-value pair type and its operations.
- `pgext`: Fixed-width integer types and their operators.
- `builtin_all`: Enables all of the above extensions at once.
- `pg_abi`: Declares discovery of native C-ABI extensions.
