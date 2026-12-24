# anydb_engine_spi

SPI-contractlaag met statische dispatch voor een multi-protocolengine (het hele traject `!Send` en RPITIT, geen `dyn`-virtual tabel noch cross-thread-locken).

## Indeling van de contracten

- Authenticatie en connectietoevoer (`auth`): `EngineLoginReq` extraheert uniform TLS SNI, `org`-startparameters en `user@org`; `EngineAuthSpi` en lineaire `ConnLease` reguleren de connectiequota's op drie niveaus: organisatie/databank/rol.
- Sessielevenscyclus en connectiedehydratie (`session`): `IdleSessionSpi` en `EngineSessionSpi` specificeren het parkeren in de dehydratiestand, herstel, vierstaps time-outbeëindiging en single-core `UsageSlice`-monitering.
- Gedeelde wijzigingsstromen en lusvoorkoming (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` en `ReplSourceSpi` / `ReplSinkSpi` unificeren de in- en uitgaande grenzen van logische replicatie tussen de vier engines.
- SaaS-meting en convergentie (`metering`): `UsageSinkSpi` ontvangt de incrementale facturatiefragmenten per engine, per organisatie, per databank en per rol, afkomstig van de verschillende werkkernen.
- Engine-assemblage (`module`): `EngineModuleSpi` monteert via compile-time gerelateerde types de verschillende protocolpoorten en Keyspace-weergaven statisch in de draaitopologie.
