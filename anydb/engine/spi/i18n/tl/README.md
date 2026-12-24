# anydb_engine_spi

Static-dispatch SPI contract layer para sa multi-protocol engine (buong `!Send` at RPITIT, walang `dyn` vtable at walang cross-thread lock).

## Paghihiwalay ng Kontrata

- Pagpapatunay ng pagkakakilanlan at pagpapaadala ng koneksyon (`auth`): `EngineLoginReq` pinagsasamaang kumukuha ng TLS SNI, `org` startup parameter, at `user@org`; `EngineAuthSpi` at linyar na `ConnLease` nagpepangasiwa sa tatlong antas ng connection quota sa organisasyon/database/role.
- Lifecycle ng sesyon at dehydration ng koneksyon (`session`): `IdleSessionSpi` at `EngineSessionSpi` nagdepinde ng dehydration parking, recovery, apat na antas ng timeout abort, at single-core `UsageSlice` sampling.
- Pinagsamang change stream at anti-loopback (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch`, at `ReplSourceSpi` / `ReplSinkSpi` pinagsasama sa apat-engine na logical replication inbound at outbound na hangganan.
- SaaS metering aggregation (`metering`): `UsageSinkSpi` tumatanggap sa bawat work core na inilalabas na per-engine, per-organisasyon, per-database, at per-role na incremental billing slice.
- Engine assembly (`module`): `EngineModuleSpi` gamit ang compile-time associated types, naka-estatikong nakakakonekta sa runtime topology ang iba't ibang protocol port at Keyspace view.
