## Performance Evaluation

Evaluated on an Apple M2 Max with the `bench` profile (optimized for full linking). On a 100,000-key sample, all vector and scalar results matched exactly.

- 8-bit values (`bits=8`): 8.2557 bits/key, extra overhead 0.03196, build 15.92 ms
- 8-bit point query: vector 162.65 M op/s, scalar 21.64 M op/s (7.52× speedup)
- 8-bit batch query: vector 184.05 M op/s, scalar 21.96 M op/s (8.38× speedup)
- 32-bit values (`bits=32`): 32.6283 bits/key, extra overhead 0.01964, build 10.83 ms
- 32-bit point query: vector 67.66 M op/s, scalar 20.95 M op/s (3.23× speedup)
- 32-bit batch query: vector 85.45 M op/s, scalar 20.69 M op/s (4.13× speedup)
