# anydb_engine_spi

Plat pogodb SPI za statično dispečiranje v večprotokolnih gonilih (skozaj `!Send` in RPITIT, brez `dyn` vrtljivih tabel in mednavtnih zaklenov).

## Razdelitev pogodb

- Preverjanje identitete in dostop do povezav (`auth`): `EngineLoginReq` enotno izvaja TLS SNI, začetni parameter `org` in `user@org`; `EngineAuthSpi` in linearni `ConnLease` nadzorujeta trojnivojske kvote povezav po organizaciji/bazi/roli.
- Životni cikel sej in osuševanje povezav (`session`): `IdleSessionSpi` in `EngineSessionSpi` določata parkiranje osušenih povezav, obnovitev, prekinitve s štirivojnimi omejitvami čakanja in vzorčenje `UsageSlice` na eni jedri.
- Deljena poteka sprememb in preprečevanje zank (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` in `ReplSourceSpi` / `ReplSinkSpi` uskladijo vhodne in izhodne meje logične replikacije med štirimi gonili.
- Zbiranje SaaS meritev (`metering`): `UsageSinkSpi` prevzame inkrementalne računske rezine, poslane z delovnih jedri, razdeljene po gonilih, organizacijah, bazah in rolaeh.
- Sklad gonil (`module`): `EngineModuleSpi` s pomočjo povezanih tipov v času kompilacije statično pripelje različne porte protokolov in poglede na Keyspace v topologijo izvajanja.
