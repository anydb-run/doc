# anydb_engine_spi

Static dispatch SPI contract layer for multi-protocol engines (fully `!Send` with RPITIT, zero `dyn` vtables and cross-thread locks).

## Contract Division

- Identity Authentication and Connection Admission (`auth`): `EngineLoginReq` uniformly extracts TLS SNI, the `org` startup parameter, and `user@org`; `EngineAuthSpi` and linear `ConnLease` manage connection quotas across three levels: organization, database, and role.
- Session lifecycle and connection dehydration (`session`): `IdleSessionSpi` and `EngineSessionSpi` standardize connection dehydration and parking, resumption, four-level timeout abort, and single-core `UsageSlice` sampling.
- Shared change stream and loop prevention (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch`, and `ReplSourceSpi` / `ReplSinkSpi` unify inbound and outbound logical replication boundaries across the four engines.
- SaaS Metering Aggregation (`metering`): `UsageSinkSpi` receives incremental billing slices emitted by each worker core, segmented by engine, organization, database, and role.
- Engine assembly (`module`): `EngineModuleSpi` statically wires different protocol ports and Keyspace views into the runtime topology via compile-time associated types.
