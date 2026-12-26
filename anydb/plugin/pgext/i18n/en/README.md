# PostgreSQL Fixed-Width Integer and Vector Extensions

PostgreSQL lacks single-byte integers and unsigned integers. This extension adds seven fixed-width types:

- `i8`: signed 8-bit, from `-128` to `127`
- `u8`: unsigned 8-bit, from `0` to `255`
- `u16`: unsigned 16-bit, from `0` to `65535`
- `u32`: unsigned 32-bit, from `0` to `4294967295`
- `u64`: unsigned 64-bit, from `0` to `18446744073709551615`
- `i128`: signed 128-bit
- `u128`: unsigned 128-bit

The first five types are passed by value; `i128` and `u128` are 16-byte fixed-width types passed by reference. All operations are delegated to `anydb_int`, sharing the same arithmetic checking, decimal parsing, and big-endian byte implementation as the anydb engine.

The `vector` type provides dense vectors compatible with pgvector and `anydb_tuple::VectorFloat32`, with full support for text and binary I/O, distance operators, comparison operators, and indexing.

## Installation

After installing the extension into PostgreSQL 19, run the following statements in each database that requires it.

```sql
CREATE EXTENSION anydb_pgext;
```

## Usage

```sql
CREATE TABLE counter (
  id u32 PRIMARY KEY,
  delta i8 NOT NULL DEFAULT 1,
  total u64 NOT NULL DEFAULT 0::u64
);

INSERT INTO counter VALUES (1::u32, 3, 7::u64), (2::u32, -2, 9::u64);

SELECT id, total + delta FROM counter ORDER BY id;
SELECT sum(total), avg(total), min(total), max(total) FROM counter;
SELECT bit_and(total), bit_or(total), bit_xor(total) FROM counter;
```

Among the seven types, and between them and `int2`, `int4`, and `int8`, there are arithmetic, bitwise, and comparison operators. Between them and `real`, `double precision`, and `numeric`, there are arithmetic and comparison operators. Additional operators include unary `-` and `~`, as well as `<<` and `>>` for integers.

Arithmetic operations are fully checked: overflow raises `22003`, division by zero raises `22012`, negative or excessively wide shifts raise `22023`, and invalid text raises `22P02`. Narrow-integer operations mixing signed types are evaluated in the `i128` domain; if `u128` is involved, they are evaluated in the `u128` domain, and negative signed operands raise `22003`.

## Conversions

- Lossless widening is an implicit conversion, for example, from `u8` to `int4` or from `u64` to `i128`.
- Narrowing within the same sign domain is an assignment conversion, for example, from `u32` to `u16` or from `i128` to `i8`.
- Cross-sign conversions or conversions that may overflow are explicit conversions, for example, from `u8` to `i8` or from `u128` to `i128`.
- Converting to `numeric` is an implicit conversion (exact), while the reverse is an assignment conversion. Both directions to and from floating-point types are assignment conversions (lossy).

All narrowing conversions check the target range at runtime and do not truncate.

## Indexing and Aggregation

Each type provides default `btree` and `hash` operator classes and is added to the `integer_ops` family to support cross-type comparisons. Aggregate functions include `sum`, `avg`, `min`, `max`, `bit_and`, `bit_or`, and `bit_xor`. `avg` accumulates using `numeric`, preserving precision regardless of bit width.

## Vectors

`vector` stores between 1 and 16000 finite `float4` values. Text representation uses `[1,2.5,-3]`, with optional spaces inside and outside the brackets. Empty vectors, `NaN`, and infinity raise `22000`; invalid text syntax raises `22P02`.

```sql
CREATE TABLE embedding (
  id u64 PRIMARY KEY,
  value vector NOT NULL
);

INSERT INTO embedding VALUES ('1'::u64, '[1.0, 2.5, -3]');

SELECT id, l2_distance(value, '[1,2,3]'::vector) AS d
FROM embedding ORDER BY d LIMIT 10;
```

- `<->` and `l2_distance`: Euclidean distance.
- `<=>` and `cosine_distance`: Cosine distance; yields `NaN` for zero vectors.
- `<#>`: The negation of the inner product, consistent with pgvector; the inner product itself is computed with `inner_product`.
- `l1_distance`: Manhattan distance.
- `vector_dims`: Vector dimension.

Distances are accumulated in `float4` and square roots are computed in `float8`, matching pgvector and `vec_dist` SIMD kernels. Vectors with different dimensions raise `22000`.

Comparison operators `=`, `<>`, `<`, `<=`, `>`, and `>=` compare elements first and then dimensions lexicographically, consistent with PostgreSQL arrays. Default `btree` and `hash` operator classes are provided. Primary keys, unique constraints, `ORDER BY`, hash joins, and merge joins can all be used directly.

The binary format consists of a 2-byte big-endian dimension, a 2-byte reserved field (always 0), and one or more 4-byte big-endian floating-point values, consistent with pgvector. Binary `COPY` and logical replication can round-trip data without loss.

`vector(n)` column-level dimension modifiers are not yet supported; dimensions are checked at input.

## Vector Conversions

- `real[]` to `vector` is an assignment conversion; the reverse is an implicit conversion. Arrays that are empty or not one-dimensional raise `22000`, and arrays containing `NULL` elements raise `22004`.
- `text` to `vector` is an assignment conversion that uses the type's input function.

## Building

This directory is a standalone Cargo workspace and is not part of the root workspace. The `build-std = ["std", "panic_abort"]` setting in the root `.cargo/config.toml` conflicts with the `panic = "unwind"` requirement of pgrx. Therefore, all builds are uniformly executed outside the repository in a working directory via `./build.sh`:

```bash
./build.sh test
./build.sh clippy
```

When modifying the operator matrix, edit `tool/genMatrix.js` and run `./build.sh gen` to regenerate the Rust shards and SQL.

When building the image, preserve the relative paths of `plugin/pgext/` and `core/int/`, and copy the Cargo manifest and lock file from the repository root. Run `./build.sh package` to generate the extension package.
