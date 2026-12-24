# anydb_engine_spi

Statische dispatch-SPI-kontraklaag vir multi-protokol-enjins (deurlopend `!Send` en RPITIT, nul `dyn`-virtuele tabelle en oor-draadsele).

## Kontrakindeling

- Identiteitsverifikasie en verbindingstoelating (`auth`): `EngineLoginReq` trek uniform TLS SNI, `org`-opstartparameters en `user@org` uit; `EngineAuthSpi` en lineêre `ConnLease` beheer die drie-laag-verbindingstekens per organisasie, databasis en rol.
- Levensiklus van sessies en verbindingdehidrasie (`session`): `IdleSessionSpi` en `EngineSessionSpi` spesifiseer verbindingdehidrasieparkering, herstel, vierstap-uittydingstop en enkelpors-`UsageSlice`-steekproef.
- Gedeelde veranderingsstrome en lusvoorkoms (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` en `ReplSourceSpi` / `ReplSinkSpi` uniformiseer die inkomende en uitgaande grense van logiese replikasie vir alle vier enjins.
- SaaS-metingskonfluensie (`metering`): `UsageSinkSpi` aanvaar die per-enjin, per-organisasie, per-databasis en per-rol inkrementele faktuursnydings wat deur elke werkporus vrygestel word.
- Enjinsmontasie (`module`): `EngineModuleSpi` gebruik kompiltie-geassocieerde tipes om verskillende protokol-porte en Keyspace-aansigte staties aan die uitvoertopologie te monteer.
