# anydb_engine_spi

Statická dispatchová SPI kontraktová vrstva pre multi-protokolové enginy (po celý priebeh `!Send` a RPITIT, nula `dyn` virtuálnych tabuliek a zámkov medzi vláknami).

## Rozdelenie kontraktov

- Autentifikácia a prístup k spojeniam (`auth`): `EngineLoginReq` jednotne extrahuje TLS SNI, štartovací parameter `org` a `user@org`; `EngineAuthSpi` a lineárny `ConnLease` riadia trojvrstvé kvóty spojení na úrovni organizácie/databázy/roly.
- Cyklus života relácie a dehydratácia spojení (`session`): `IdleSessionSpi` a `EngineSessionSpi` špecifikujú dehydratáciu a parkovanie spojení, obnovenie, štvorúrovňové ukončenie pri prekročení časového limitu a vzorkovanie `UsageSlice` na jednom jadre.
- Zdieľaný prúd zmien a ochrana pred slučkami (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` a `ReplSourceSpi` / `ReplSinkSpi` jednotne určujú vstupné a výstupné hranice logického replikovania štyroch enginov.
- SaaS meranie a agregácia (`metering`): `UsageSinkSpi` prijíma inkrementálne účtovné úseky rozdelené podľa engina, organizácie, databázy a roly, vysielané jednotlivými pracovnými jadrami.
- Assembly enginov (`module`): `EngineModuleSpi` pomocou kompilačných asociovacích typov staticky montuje rôzne protokolové porty a Keyspace zobrazenia do behovej topológie.
