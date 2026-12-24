# anydb_engine_spi

Statiske SPI-kontraktlag for fleirprotokollmotorar (heile tida `!Send` og RPITIT, null `dyn`-vtabellar og trådkryssande lås).

## Kontraktsinndeling

- Identitetsautentisering og tilkoplingstilgang (`auth`): `EngineLoginReq` hentar einsarta TLS SNI, `org`-startparameteren og `user@org`; `EngineAuthSpi` og lineær `ConnLease` styrer tilkoplingskvotane på tre nivå: organisasjon, database og rolle.
- Øktlivssyklus og tilkoplingsavfukting (`session`): `IdleSessionSpi` og `EngineSessionSpi` standardiserer parkering og gjenoppretting av avfukta tilkoplingar, avbrot ved fire nivå med tidsavbrot og `UsageSlice`-sampling på éin kjerne.
- Delte endringsstraumar og ringforhindring (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` og `ReplSourceSpi` / `ReplSinkSpi` standardiserer inn- og utgåande grenser for logisk replikering mellom fire motorar.
- SaaS-regnskapssamling (`metering`): `UsageSinkSpi` tek imot inkrementelle regnskapssnitt frå kvar arbeidskjerne, oppdelte etter motor, organisasjon, database og rolle.
- Motormontering (`module`): `EngineModuleSpi` monterer statisk ulike protokollportar og Keyspace-visingar inn i køyretopologien med hjelp av typar som er knytte saman på kompileringstidspunktet.
