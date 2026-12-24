# anydb_engine_spi

Capa de contractes SPI d'enviament estàtic orientada a engines de múltiples protocols (amb `!Send` i RPITIT durant tot el procés, sense cap taula de mètodes virtuels `dyn` ni bloqueig entre fils d'execució).

## Divisió de contractes

- Autenticació i admissió de connexions (`auth`): `EngineLoginReq` extreu de manera unificada el SNI de TLS, el paràmetre d'inici `org` i `user@org`; `EngineAuthSpi` i la `ConnLease` lineal controlen les quotes de connexió en tres nivells: organització/base de dades/rol.
- Cicle de vida de la sessió i deshidratació de connexions (`session`): `IdleSessionSpi` i `EngineSessionSpi` especifiquen la deshidratació i aparcatge de connexions, la recuperació, la cancel·lació per superació de temps amb quatre nivells i el mostreig en un sol nucli de `UsageSlice`.
- Flux compartit de canvis i prevenció de bucles (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` i `ReplSourceSpi` / `ReplSinkSpi` unifiquen les fronteres d'entrada i de sortida de la replogia lògica dels quatre engines.
- Convergència de mesurament SaaS (`metering`): `UsageSinkSpi` recull les fitxes de facturació incremental emeses per cada nucli de treball, segmentades per engine, organització, base de dades i rol.
- Muntatge d'engines (`module`): `EngineModuleSpi` munta estàticament a la topologia d'execució els ports de protocols i les vistes de Keyspace mitjançant tipus associats en temps de compilació.
