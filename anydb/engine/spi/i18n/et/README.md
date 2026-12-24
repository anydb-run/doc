# anydb_engine_spi

Staatilise edastamise SPI lepingukiht mitme protokoli mootorile (kogu aeg `!Send` ja RPITIT, null `dyn` virtuaalseti ja null lõimidevahelisi lukke).

## Lepingute jaotus

- Identsuse autentimine ja ühenduse lubamine (`auth`): `EngineLoginReq` ühtselt väljavõtab TLS SNI, `org` käivitamisparameetrid ja `user@org`; `EngineAuthSpi` ja lineaarne `ConnLease` haldavad organisatsiooni/andmebaasi/rolli kolme kihi ühenduskvooti.
- Istungi elutsükkel ja ühenduse dehydrateerimine (`session`): `IdleSessionSpi` ja `EngineSessionSpi` määravad dehydrateeritud ühenduse parkimise, taastamise, neljastapalise ajalimiidi katkestamise ja ühesüdame `UsageSlice` proovivõtu.
- Jasutatud muutustevoog ja tsükli vältimine (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` ning `ReplSourceSpi` / `ReplSinkSpi` ühtsustavad nelja mootori loogilise replikatsiooni sisse- ja väljapiire.
- SaaS-arvestuse koondamine (`metering`): `UsageSinkSpi` võtab vastu igalt töösüdamalt saadetud indeksi arveldustükid, mis on jagatud mootori, organisatsiooni, andmebaasi ja rolli kaupa.
- Mootori koostamine (`module`): `EngineModuleSpi` kasutab kompileerimisperioodi assotsiatiivseid tüüpe, et paigutada erinevad protokoli portid ja Keyspace vaated staatiliselt töötopoloogiasse.
