# anydb_engine_spi

Daugiaprotokolių varikliams skirtas statinio išskirstymo SPI sutarties sluoksnis (visur `!Send` ir RPITIT, be `dyn` virtualių lentelių ir tarpgijų spynų).

## Sutarties padalijimas

- Tapatybės patikrinimas ir jungčių prieigos leidimas (`auth`): `EngineLoginReq` vienodai išgauna TLS SNI, `org` paleidimo parametrą ir `user@org`; `EngineAuthSpi` ir linijinis `ConnLease` valdo organizacijos / duomenų bazės / rolies triejų lygmenų jungčių kvotas.
- Jungčių gyvavimo ciklas ir jungčių dehidracija (`session`): `IdleSessionSpi` ir `EngineSessionSpi` nustato jungčių dehidracijos stovėjimo, atkūrimo, keturių lygmenų laukimo laiko nutraukimo bei vieno branduolio `UsageSlice` imčių taisykles.
- Bendras pakeitimų srautas ir replikacinių ciklų prevencija (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` ir `ReplSourceSpi` / `ReplSinkSpi` vienodai apibrėžia keturių variklių loginės replikacijos įeigos ir išeigos ribas.
- SaaS matavimų agregacija (`metering`): `UsageSinkSpi` priima iš kiekvieno darbo branduolio siustus pagal variklį, organizaciją, duomenų bazę ir rolę suskeltus prieaugio sąskaitų segmentus.
- Variklių surinkimas (`module`): `EngineModuleSpi` kompiliavimo metu susijusiais tipais statiniškai integruoja skirtingus protokolų portus ir Keyspace vaizdus į veiklos topologiją.
