## Performance Benchmarks

The following summarizes the cross-platform geometric mean performance of 6 tested hosts (Apple M2 Max, Intel Xeon Platinum 8269CY, AMD EPYC, Qualcomm Technologies, Inc SDM845, ARM Neoverse-N1, and Intel Core i7-10510U). For the complete 16-algorithm leaderboard and failure list, see [smhasher3](https://crates.io/crates/smhasher3).

For per-platform tier details and charts, see [Performance Evaluation Details](#performance-evaluation-details) at the end of this document.

![Cross-platform geometric mean throughput comparison](https://x-0.kdns.fr/yj6O2-Te1Nd4W0Xb4pztGUZM38WOkmOiw2sAC8O64rc)

The reference libraries include [gxhash](https://docs.rs/gxhash) (v4, `gxhash4`), [lanehash](https://crates.io/crates/lanehash) (AES variant `lh_aes` and pure-arithmetic variant `lanehash64`), [foldhash](https://docs.rs/foldhash) (`foldhash_fast` and `foldhash_quality`), [rapidhash](https://docs.rs/rapidhash), [xxhash-rust](https://docs.rs/xxhash-rust) (`xxh3`), [ahash](https://docs.rs/ahash), [rustc-hash](https://docs.rs/rustc-hash) (`fxhash`), and the standard library `std`.

Slice-based cross-host geometric mean throughput (unit: GiB/s; higher is faster):

| Algorithm     | Short slice 4..=128 B | Long slice 256 B..=256 KiB | Random short slice | Geometric mean |
| ------------- | ---------------: | ---------------------: | ---------: | -------: |
| ihash         |                  6.92 |                      39.40 |               4.15 |          17.66 |
| gxhash4       |                  6.26 |                      37.50 |               4.02 |          16.42 |
| foldhash_fast |                  5.31 |                      13.77 |               3.51 |           8.87 |
| lh_aes        |                  2.30 |                      27.62 |               1.85 |           8.76 |
| lanehash64    |                  2.94 |                      19.97 |               2.11 |           8.25 |
| xxh3          |                  4.04 |                      13.93 |               2.59 |           7.86 |
| ahash         |                  4.20 |                      13.00 |               3.30 |           7.71 |

`HashMap` multi-key cross-host geometric mean throughput (10,000 keys, including 32..=59 B URLs, unit: Mop/s; higher is faster):

| Hasher           | u64 R/W | Short string R/W | URL R/W | Overall geometric mean |
| ---------------- | -------: | -------: | -------: | ---------: |
| fxhash           |   139.0 |             33.6 |    24.6 |                   48.6 |
| ihash            |   128.6 |             33.3 |    24.9 |                   47.4 |
| foldhash_fast    |   122.4 |             33.0 |    23.7 |                   45.7 |
| ahash            |   110.7 |             30.8 |    23.6 |                   43.2 |
| foldhash_quality |   111.3 |             31.3 |    22.4 |                   42.7 |
| gxhash4          |   105.9 |             29.8 |    23.1 |                   41.8 |
| rapidhash        |   106.9 |             29.6 |    21.3 |                   40.7 |
| std              |    61.6 |             26.3 |    16.4 |                   29.9 |

Quality and scenario notes:

- `gxhash4` failed 4 test suites in `SMHasher3` (`Zeroes`, `SeedZeroes`, `SeedBlockLen`, `SeedBlockOffset`).
- `fxhash` and `foldhash_fast` omit or simplify the avalanche finalization to accelerate short-key read/write operations and therefore failed the `SMHasher3` checks. See [smhasher3](https://crates.io/crates/smhasher3) for the full failure details.
- All 32 / 64 / 128 / 256-bit variants of `ihash` passed all 20 test suites with zero failures; see [Hash Quality](#hash-quality) for details.
