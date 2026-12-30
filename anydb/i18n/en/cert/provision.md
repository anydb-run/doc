# Provisioning & Deployment

The certificate automation module of AnyDB is built on database state tables, SQL triggers, scheduled scans, and a function runtime to achieve end-to-end automatic issuance and renewal. It writes certificates into `anydb.tls_cert_store` for zero-restart hot reload by mail services and databases.

The module source code is located in `proto/cert/`. All workflow state is persisted in database tables with no reliance on in-memory task state, enabling automatic recovery after a process restart.

## Components & Dependencies

- `pg_cron`: after enabling `cron.nt`, a scheduled task periodically wakes a full scan (`worker:///cert/scan`).
- Function runtime: enable `worker.nt`, deploy the certificate automation function, and bind it to the database.
- Domain DNS API: supports automatic read/write and cleanup of ACME `DNS-01` validation `TXT` records via Alibaba Cloud, Huawei Cloud, or Tencent Cloud DNS APIs.

## Deployment Steps

1. Import the initialization scripts (table creation, state functions, triggers, and scheduled scan jobs) from `proto/cert/sql/` into the target database.
   - Triggers wake functions via `anydb.invoke('/cert/scan')`, `anydb.invoke('/cert/push')`, and `anydb.invoke('/cert/alert')`; see [Triggers Invoking Functions](../fn/trigger.md) for details.
   - The scheduled task script `50_cron.sql` registers a per-minute scan job:

```sql
SELECT cron.schedule('cert-scan', '* * * * *', 'worker:///cert/scan');
```

2. Deploy the certificate automation function (`proto/cert/package/worker/`), ensure the path used by `anydb.invoke` maps to the same function entry point, and configure function secrets per [Provisioning & Deployment](../fn/provision.md) (cloud DNS credentials and ACME account keys are stored via envelope encryption and are not included in the code package).
3. Register the domains requiring automatic certificate management and their corresponding DNS accounts in the `cert.*` state tables.

`proto/cert/deploy.js` encapsulates the SQL import and function deployment steps described above and can serve directly as an automated deployment entry point.

## Issuance & Cleanup State Machine

- Certificate issuance: proceeds through creating a new order, waiting for the DNS challenge to propagate, polling the ACME order, submitting the CSR, and saving the certificate. On failure, it enters exponential backoff; once retries are exhausted, the error is written to `ops.err_log` and the alert function is triggered.
- DNS challenge cleanup: expired validation records are automatically queued for cleanup; before modifying DNS, ownership records are verified to avoid accidentally deleting `TXT` records not managed by this system.

## Next Steps

- [Hot-Reload & Multi-Endpoint Push](./sync.md): learn how certificates are hot-loaded into mail services and pushed to cloud CDNs or TCP targets.
- [Mail Provisioning & Domain Verification](../mail/provision.md): reuse auto-issued TLS certificates in mail services.
