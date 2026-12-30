## Pagsukat ng Pagganap

Ang kapaligiran ng pagsusuri ay Apple M2 Max, gamit ang `bench` configuration file (optimizado sa full linking), na sinuksusan: sa 100,000 key sample, ang lahat ng resulta ng vector at scalar ay konsistente.

- 8-bit na halaga (`bits=8`): 8.2557 bits/key, karagdagang overhead 0.03196, build 15.92 ms
- 8-bit na single-point query: vector 162.65 M op/s, scalar 21.64 M op/s (7.52x speedup)
- 8-bit na batch query: vector 184.05 M op/s, scalar 21.96 M op/s (8.38x speedup)
- 32-bit na halaga (`bits=32`): 32.6283 bits/key, karagdagang overhead 0.01964, build 10.83 ms
- 32-bit na single-point query: vector 67.66 M op/s, scalar 20.95 M op/s (3.23x speedup)
- 32-bit na batch query: vector 85.45 M op/s, scalar 20.69 M op/s (4.13x speedup)
