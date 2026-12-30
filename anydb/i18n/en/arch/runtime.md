# Function Runtime and Extension Services

Built on top of an object storage and relational database foundation, AnyDB integrates a serverless function runtime, distributed scheduled tasks, and the communication and domain infrastructure commonly needed for website backends—all within the same process.

## Serverless Function Runtime Layer

Integrates the Cloudflare open-source engine [workerd](https://github.com/cloudflare/workerd) as the serverless function runtime, supporting direct execution of JavaScript and WebAssembly code so that agents and developers can deploy business logic right next to their data.

- Direct in-process access to the database, object storage, and email:

  Functions run within AnyDB's unified service fabric and can directly access an organization's databases (read-only or read-write), object storage buckets, and email sending capabilities through built-in bindings.

  Business code no longer needs to assemble external connection strings and a pile of third-party API keys, and the extra latency of traversing external network gateways is eliminated.

  Also provides encryption key management, standard `fetch` requests, and outbound network policy control.

- Atomic publishing and transactional event triggers:

  Code packages are atomically published and switched via version manifests, with associated scheduled task configurations automatically synced during deployment.

  A built-in event trigger mechanism based on the database transaction outbox: business writes to the database and registers trigger events within the same transaction, ensuring strict consistency between data commits and function triggers; delivery failures are automatically retried with exponential backoff.

- Multi-tenant isolation and resource guardrails:

  Runs in V8 isolated sandboxes, controls concurrent instance count per core, and enforces limits on per-instance memory (default 64 MB) and per-execution timeout (default 30 seconds) to prevent misbehaving scripts from overwhelming the node.

## Scheduled Task Layer

A unified scheduling layer built on the distributed key-value foundation. A single engine covers both database recurring tasks and serverless function scheduled wakes, eliminating the need to deploy a separate external scheduling system.

- `pg_cron` compatibility and cross-service scheduling:

  Natively compatible with `pg_cron` 1.6 inside the database—standard SQL can manage recurring and one-time scheduled tasks, with execution history queries available.

  The same scheduling engine can also trigger serverless functions or event streams on a schedule, suitable for periodic data cleanup, scheduled report aggregation, and periodic agent wakes.

- Distributed duplicate-run prevention and fault self-recovery:

  Scheduling state is persisted in distributed key-value shards, with shard-epoch fencing and task leases (default 30 seconds) used to claim execution.

  Each due task is claimed exactly once at the same point in time by only the legitimate primary node; if the executing node crashes mid-run, the lease expires and another node automatically takes over—ensuring no missed runs and no duplicate executions.

- Event-driven wake-up and concurrency control:

  The scheduling loop sleeps and wakes precisely at the earliest due time, responds immediately to new task writes or shard switches to avoid high-frequency idle polling that wastes CPU; simultaneously limits per-node maximum concurrency to prevent concentrated triggers from overwhelming downstream services.

## Email, Certificates, and Domain Resolution

For the "ship a complete website in one sentence" scenario, enable on demand to fill in the network and communication infrastructure commonly needed for website backends, sharing the same storage and multi-tenant permission system:

- Email service: Enable inbound mail receiving and outbound mail sending on demand, with support for serverless function integration to process email.
- Automated certificate provisioning: Centrally validate, store, and distribute TLS certificates for domains, simplifying multi-domain HTTPS operations.
- Authoritative domain resolution: Built-in UDP/TCP authoritative DNS resolution service, working with the database and object storage to complete one-stop site hosting.

## Next Steps

- [Architecture Overview](./overview.md): Review the layered structure, multi-tenant governance, and inter-layer integration mechanisms.
- [Development Environment](../deploy/dev.md): Quick-start a single-node experience with Docker.
- [Configuration Reference](../deploy/config.md): See configuration details for `worker.nt`, `cron.nt`, `mail.nt`, and `dns.nt`.
- [Function Runtime Provisioning and Deployment](../fn/provision.md): Publish functions, configure schedule expressions, and manage secrets.
- [Domain Resolution](../dns/provision.md): Authoritative zones, records, and dynamic synthesized records.
- [Automated Certificates](../cert/provision.md): Automatic issuance, renewal, and zero-downtime hot loading.
- [Email Service](../mail/provision.md): Provision the email service, domain verification, and routing account configuration.
