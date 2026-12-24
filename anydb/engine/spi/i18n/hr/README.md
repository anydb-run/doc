# anydb_engine_spi

Statički raspodjelni sloj SPI ugovora za višeprotokolne mehanizme (cijelim putem `!Send` i RPITIT, bez `dyn` virtualnih tablica i zaključavanja između niti).

## Podjela ugovora

- Autentikacija i pristup vezi (`auth`): `EngineLoginReq` jedinstveno izdvaja TLS SNI, parametar pokretanja `org` te `user@org`; `EngineAuthSpi` i linearni `ConnLease` upravljaju trostrukom razinom kvota za povezivanje — organizacija/baza podataka/uloga.
- Životni ciklus sesije i deaktivacija veza (`session`): `IdleSessionSpi` i `EngineSessionSpi` standardiziraju deaktivaciju i mirovanje veza, ponovno aktiviranje, prekid zbog isteka četiriju razina vremenskih ograničenja te uzorkovanje `UsageSlice` na jednoj jezgri.
- Zajednički tok promjena i zaštita od petlji (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` te `ReplSourceSpi` / `ReplSinkSpi` objedinjuju ulazne i izlazne granice logičke replikacije za četiri mehanizma.
- Objedinjavanje mjerenja za SaaS (`metering`): `UsageSinkSpi` prima rezove inkrementalnih računa po mehanizmu, organizaciji, bazi podataka i ulozi koje emitiraju radne jezgre.
- Montaža mehanizma (`module`): `EngineModuleSpi` statički montira različite protokolarne priključke i prikaze Keyspacea u radnu topologiju pomoću tipova povezanih tijekom kompilacije.
