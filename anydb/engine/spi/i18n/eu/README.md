# anydb_engine_spi

Protokolo anitzeko motorrentzako banaketa-estatiko SPI kontratu-geruza (prozesu osoan `!Send` eta RPITIT, `dyn` taula birtualik eta haren-arte blokeorik gabe).

## Kontratu banaketa

- Identifikazioa eta konexio-sarrera (`auth`): `EngineLoginReq`-k bateratzen ditu TLS SNI, `org` abiarazte-parametroa eta `user@org`; `EngineAuthSpi`-k eta `ConnLease` linealak kudeatzen dituzte erakunde/biltegi/rol hiru mailako konexio-kutak.
- Saioaren bizitza-zikloa eta konexioen lehortzea (`session`): `IdleSessionSpi`-k eta `EngineSessionSpi`-k arautzen dituzte konexio lehorren geldialdia, suspengia, lau mailako denbora-mugaz etenak eta nukleo bakarreko `UsageSlice` laginketa.
- Aldaketa-fluxu partekatua eta loopback-arekiko babesa (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` eta `ReplSourceSpi` / `ReplSinkSpi`-k bateratzen dituzte lau motorren logika-kopiatzearen sarrera- eta irteera-mugak.
- SaaS neurtze-urratsua (`metering`): `UsageSinkSpi`-k jasotzen ditu lan-nukleo bakoitzak ateratutako motor bakoitzeko, erakunde bakoitzeko, biltegi bakoitzeko eta rola bakoitzeko fakturazio-eslizagai inkrementalak.
- Motorren osaketa (`module`): `EngineModuleSpi`-k, konpilazioan lotutako moten bidez, protokolo-portu desberdinak eta Keyspace ikuspegiak topologia exekuziora estatikoki osatzen ditu.
