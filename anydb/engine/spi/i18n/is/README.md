# anydb_engine_spi

Stöðugt SPI-samningslag fyrir fjölpótókulavélir með stöðugri úthlutun (alls langs ferlisins `!Send` og RPITIT, engin `dyn`-fletta og engin læsing milli þráða).

## Skipting samninga

- Auðkenning og aðgangsstýring (`auth`): `EngineLoginReq` tekur samræmt úr TLS SNI, `org`-ræsingarstillingu og `user@org`; `EngineAuthSpi` og línuleg `ConnLease` stjórna tengingarkvötu á þremur stigum: stofnun/gagnagrunnur/hlutverk.
- Lífsferill sessa og tengingartæming (`session`): `IdleSessionSpi` og `EngineSessionSpi` skilgreina biðstöðu og endurupptöku tæmdra tenginga, fjögurra stiga tímaframfall og sýnatöku með `UsageSlice` á einum kjarna.
- Sameiginlegar breytingastreymur og hringaforðun (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` og `ReplSourceSpi` / `ReplSinkSpi` sameina innkomandi og útgangandi mörk rökfræðilegrar afritunar fyrir fjórar vélar.
- SaaS-mælingasöfnun (`metering`): `UsageSinkSpi` tekur við aukningarsneiðum reikninga, flokkaðum eftir vél, stofnun, gagnagrunni og hlutverki, frá hverjum vinnukjarna.
- Samsetning véla (`module`): `EngineModuleSpi` samsetur mismunandi prótókolport og Keyspace-sýnir stöðugt við keyrslutopólagið með tengdum flokkum á þýðitíma.
