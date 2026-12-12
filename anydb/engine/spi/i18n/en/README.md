# anydb_engine_spi

Static dispatch SPI contract layer for multi-protocol engines (fully `!Send` with RPITIT, zero `dyn` vtables and cross-thread locks).

## Contract Division

- Authentication and connection admission (`auth`): `EngineLoginReq` uniformly extracts TLS SNI, the `tenant` startup parameter, and `user@tenant`; `EngineAuthSpi` and linear `ConnLease` govern three-tier connection quotas across tenant / database / role.
- Session lifecycle and connection dehydration (`session`): `IdleSessionSpi` and `EngineSessionSpi` standardize connection dehydration and parking, resumption, four-level timeout abort, and single-core `UsageSlice` sampling.
- Shared change stream and loop prevention (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch`, and `ReplSourceSpi` / `ReplSinkSpi` unify inbound and outbound logical replication boundaries across the four engines.
- SaaS metering aggregation (`metering`): `UsageSinkSpi` receives incremental billing slices emitted by each worker core, partitioned by engine, tenant, database, and role.
- Engine assembly (`module`): `EngineModuleSpi` statically wires different protocol ports and Keyspace views into the runtime topology via compile-time associated types.
