# Hot Reloading and Multi-Endpoint Push

After certificate issuance or renewal is complete, AnyDB automatically distributes the certificate to internal services and external edge nodes, eliminating the need to manually copy private keys or restart production processes.

## Zero-Restart Integration with the Mail Service

The AnyDB mail service (`465` implicit TLS and `587` explicit STARTTLS) reads encrypted certificates and private keys directly from the system table `anydb.tls_cert_store`:

- Once the certificate automation pipeline completes issuance or renewal, it writes the latest certificate to `anydb.tls_cert_store`.
- The mail service hot-reloads automatically upon detecting a certificate version update; production connections remain uninterrupted and no process restart is needed.
- If you need to write certificates manually or via an external pipeline, you can also call the admin endpoint `POST /api/v1/tls-cert/upsert` (an encrypted SQL function will be provided in a future release; see [Control Plane Division of Responsibilities and Tokens](../deploy/control.md)).

## Cloud CDN Binding and TCP Push

- CDN binding: When a certificate is added or updated, a trigger generates a new-generation task for every enabled CDN binding, supporting automatic certificate synchronization across Alibaba Cloud CDN / ESA, Cloudflare SaaS, and Tencent Cloud EdgeOne, with daily cleanup of expired cloud-side certificates.
- TCP push: Supports pushing certificates to configured external target endpoints; when a target is enabled or a certificate is updated, the trigger `anydb.invoke('/cert/push')` automatically wakes the push pipeline.

## Alerts and Troubleshooting

- After retries are exhausted for issuance, push, or the daily cleanup task, an entry is written to `ops.err_log` and the trigger `anydb.invoke('/cert/alert')` wakes the alert function to send a notification.
- If the function is temporarily unavailable, the registered scheduled scan task `cert-scan` automatically picks up pending tasks as a fallback once the function is restored.
- Failures related to trigger delivery itself, or circuit-breaker records from anti-loop protection, can be looked up in `anydb.trigger_error` per [Trigger Calling a Function](../fn/trigger.md).

## Next Steps

- [Provisioning and Deployment](./provision.md): Review the deployment steps for the certificate status table, triggers, and scheduled tasks.
- [Mail Provisioning and Domain Verification](../mail/provision.md): Use the auto-provisioned domain certificate to enable encrypted sending and receiving.
