## Pagsusuri ng Performance

Ang kapaligiran ng pagsusuri ay Apple M2 Max, gamit ang `bench` config file (naka-optimize kapag naka-open ang full linking), aktwal na load rate na 0.9042, walang nawala sa lahat ng insert at delete, at pareho ang mga resulta ng vector at scalar.

- `Vf8` space usage: 1.106 B/key (humigit-kumulang 8.85 bits/key)
- `Vf8` insert throughput: 57.27 M op/s, delete throughput: 99.28 M op/s
- `Vf8` single-point query: vector 533.10 M op/s, scalar 186.83 M op/s (2.85x na pagbilis)
- `Vf8` batch query: vector 593.25 M op/s, scalar 209.03 M op/s (2.84x na pagbilis)
- `Vf16` space usage: 2.212 B/key
- `Vf16` insert throughput: 55.94 M op/s, delete throughput: 99.08 M op/s
- `Vf16` single-point query: vector 488.95 M op/s, scalar 144.43 M op/s (3.39x na pagbilis)
- `Vf16` batch query: vector 530.92 M op/s, scalar 171.24 M op/s (3.10x na pagbilis)
