# anydb_engine_spi

Haen contract SPI dosbarthu statig ar gyfer peiriant aml-protocol (trwy'r holl waith, `!Send` a RPITIT, sero tabl rithwir `dyn` a chlwy traws-gren).

## Rhaniad y contract

- Adnabod ac ymddangosiad cysylltiadau (`auth`): mae `EngineLoginReq` yn tynnu'n unedig TLS SNI, paramedr cychwyn `org` a `user@org`; mae `EngineAuthSpi` a `ConnLease` llinol yn rheoli cyd-destun cysylltiad tair haen sefydliad/gorsaith/rol.
- Cylch bywyd y sesiwn a drainio cysylltiadau (`session`): mae `IdleSessionSpi` a `EngineSessionSpi` yn nodi rheolau drainio a pharcio cysylltiadau, adfer, amgodli pedair lefel amser terfyn, a samplu `UsageSlice` un craidd.
- Strôn newidiadau cydweithredol a gwrthgylched (`cdc`): mae `CdcOrigin`, `LogicalMutation`, `LogicalBatch` a `ReplSourceSpi` / `ReplSinkSpi` yn unio ffiniau mewnforio a allforio atgopïo rhesymegol pedair peiriant.
- Uno mesuriadau SaaS (`metering`): mae `UsageSinkSpi` yn derbyn darnau bil cynyddol yn ôl peiriant, sefydliad, gorsaith, a rol a anfonir gan bob craidd gweithio.
- Asiembla peiriant (`module`): mae `EngineModuleSpi` yn defnyddio mathau cysylltiedig ar adeg ymgodymu i asiembla porthladdau protocol gwahanol a golwgau Keyspace yn statig i'r topoleg weithredol.
