# AnyDB Performance Evaluation Suite

AnyDB standalone performance evaluation workspace, covering OLTP, HTAP, Vector, 100-million-scale Valkey containers, multi-organization isolation, million idle connections, CDC, and billing/metering microbenchmarks.

## Run Smoke Tests

```bash
cargo bench -p anydb_bench -- --smoke
```

For the evaluation environment, reproduction steps, and image verification, see [Baseline Documentation](baseline.md).
