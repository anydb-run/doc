## Performance Evaluation

Evaluation environment: Apple M2 Max, measured using the `bench` configuration profile (with full link-time optimization enabled); all paths passed deterministic result verification with matching fingerprints.

- Original sample size: 338583 B
- Encoded size: 78088 B (compression ratio 0.231, reduced by approximately 4.33×)
- Serialized symbol table size: 1885 B
- Symbol table training time: 1.574 ms
- Compression throughput: 573.0 MB/s
- Decompression vector path: 1532.9 MB/s
- Decompression scalar path: 1210.6 MB/s (1.27× vector acceleration)
