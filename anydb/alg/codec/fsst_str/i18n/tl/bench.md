## Pagsusuri sa Pagganap

Ang environment sa pagsusuri ay Apple M2 Max, na sinusukat gamit ang `bench` configuration file (naka-enable ang optimization sa full-link). Nakapasa ang lahat ng path sa deterministic result verification na may magkaparehong fingerprint.

- Orihinal na bytes ng sample: 338583 B
- Bytes pagkatapos i-encode: 78088 B (compression ratio 0.231, nabawasan nang humigit-kumulang 4.33 beses)
- Laki ng serialized symbol table: 1885 B
- Oras ng training ng symbol table: 1.574 ms
- Compression throughput: 573.0 MB/s
- Vector path sa decompression: 1532.9 MB/s
- Scalar path sa decompression: 1210.6 MB/s (vector acceleration 1.27 beses)
