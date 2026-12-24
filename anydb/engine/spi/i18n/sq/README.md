# anydb_engine_spi

Shtresa e kontratës SPI me shpërndarje statike për motore shumëprotokolli (përgjatë gjithë kohës `!Send` dhe RPITIT, zero `dyn` vtables dhe blloqe ndër-fila).

## Ndarja e kontratave

- Autentikimi i identitetit dhe mirësimi i lidhjeve (`auth`): `EngineLoginReq` ekstrapon në mënyrë të përbashkët TLS SNI, parametrat e nisjes `org` dhe `user@org`; `EngineAuthSpi` dhe `ConnLease` linjare menaxhon kufizimet e lidhjeve në tri shtresa: organizatë/bazë/rolë.
- Cikli i jetës së seancës dhe dehohidrimi i lidhjeve (`session`): `IdleSessionSpi` dhe `EngineSessionSpi` përcaktojnë parkimin e dehohidrimin e lidhjeve, rikthimin, ndërprerjen e kufimit të kohës në katër nivele dhe çezmën e `UsageSlice` në një bërthamë.
- Rrjedha e ndryshimeve të përbashkëta dhe parandalimi i rrezeve (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` dhe `ReplSourceSpi` / `ReplSinkSpi` unifikojnë kufijtë hyrës dhe dalës të riprodhimit logjik të katër motoreve.
- Konvergjencat e matjes së SaaS (`metering`): `UsageSinkSpi` pranon copëtat inkrementale të faturës, sipas motorit, organizatës, bazës dhe rolit, të emetuara nga secila bërthamë pune.
- Montimi i motorëve (`module`): `EngineModuleSpi` monton statikisht porta të ndryshme protokoli dhe pamjet Keyspace në topologjinë e ekzekutimit, përmes llojeve të lidhura të kohës së kompilimit.
