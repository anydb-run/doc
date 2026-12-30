## Performance Benchmarks

Benchmarked on an Apple M2 Max with the `bench` profile (full-linking optimization enabled), load factor 0.9042; all insertions and deletions were lossless, and vector and scalar results agreed.

- `Vf8` space footprint: 1.106 B/key (~8.85 bits/key)
- `Vf8` insert throughput: 57.27 M op/s, delete throughput: 99.28 M op/s
- `Vf8` point query: vector 533.10 M op/s, scalar 186.83 M op/s (2.85× speedup)
- `Vf8` batch query: vector 593.25 M op/s, scalar 209.03 M op/s (2.84× speedup)
- `Vf16` space footprint: 2.212 B/key
- `Vf16` insert throughput: 55.94 M op/s, delete throughput: 99.08 M op/s
- `Vf16` point query: vector 488.95 M op/s, scalar 144.43 M op/s (3.39× speedup)
- `Vf16` batch query: vector 530.92 M op/s, scalar 171.24 M op/s (3.10× speedup)
