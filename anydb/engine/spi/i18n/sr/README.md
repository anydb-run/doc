# anydb_engine_spi

Statički dispač sloj SPI ugovora za motore sa više protokola (kroz ceo tok `!Send` i RPITIT, nula `dyn` virtuelnih tabela i međunitenskih blokada).

## Podela ugovora

- Autentifikacija i pristup konekcijama (`auth`): `EngineLoginReq` uniformno ekstraktuje TLS SNI, `org` parametre pokretanja i `user@org`; `EngineAuthSpi` i linearni `ConnLease` upravljaju kvotama konekcija na tri nivoa: organizacija/baza/rola.
- Životni ciklus sesije i dehidratacija konekcija (`session`): `IdleSessionSpi` i `EngineSessionSpi` definišu dehidrataciono parkiranje konekcija, oporavak, prekidanje tajm-autom na četiri nivoa i uzorkovanje `UsageSlice` na jednoj jezgri.
- Deljeni tok promena i sprečavanje petlje (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` i `ReplSourceSpi` / `ReplSinkSpi` uniformno definišu ulazne i izlazne granice logičke replikacije za četiri motora.
- SaaS merenje i agregacija (`metering`): `UsageSinkSpi` prima inkrementalne sečeve naplate po motoru, organizaciji, bazi i roli emitovane sa svakog radnog jezgra.
- Montiranje motora (`module`): `EngineModuleSpi` statički montira različite porta protokola i Keyspace prikaze u runtime topologiju kroz tipove povezane na nivou kompajliranja.
