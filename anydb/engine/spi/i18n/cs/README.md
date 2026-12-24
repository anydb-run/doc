# anydb_engine_spi

Vrstva smluv SPI se statickou dispatchací pro víceprotokolové enginy (v celém rozsahu `!Send` a RPITIT, nula `dyn` vtabulek a zámků napříč vlákny).

## Rozdělení smluv

- Ověření identity a přístup k spojení (`auth`): `EngineLoginReq` jednotně extrahuje TLS SNI, parametr spuštění `org` a `user@org`; `EngineAuthSpi` a lineární `ConnLease` spravují kvóty spojení na třech úrovních – organizace/databáze/role.
- Životní cyklus relace a dehydratace spojení (`session`): `IdleSessionSpi` a `EngineSessionSpi` definují parkování dehydratovaného spojení, jeho obnovení, ukončení na čtyřech úrovních timeoutu a vzorkování `UsageSlice` na jednom jádru.
- Sdílený proud změn a ochrana proti zpětné smyčce (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` a `ReplSourceSpi` / `ReplSinkSpi` unifikují vstupní a výstupní hranice logické replikace pro čtyři enginy.
- Konsolidace SaaS metrik (`metering`): `UsageSinkSpi` přebírá z pracujících jader inkrementální účtovací snímky rozdělené podle enginu, organizace, databáze a role.
- Sestavení enginu (`module`): `EngineModuleSpi` pomocí kompilačních asociačních typů staticky montuje různé protokolové porty a zobrazení Keyspace do topologie běhu.
