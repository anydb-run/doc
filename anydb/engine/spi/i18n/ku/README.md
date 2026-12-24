# anydb_engine_spi

Qata peymanê SPI ya belavkirina statîk ji bo motorên pir-protokolan (bi tevahî `!Send` û RPITIT, sifir tabloyên xeyalî `dyn` û qûllîfên nav-dhvamîn).

## Dabeşandina Peymanan

- Nasname û destûrdana girêdanê (`auth`): `EngineLoginReq` bi yekeyî TLS SNI, parametreyên destpêkê `org` û `user@org` derdihewîne; `EngineAuthSpi` û `ConnLease` ya xetî hîsa sê-qatî ya girêdanê ya rêxistin/dasgûy/darçayî kontrol dike.
- Dorhêla jiyana seansê û hîdorîbûna girêdanê (`session`): `IdleSessionSpi` û `EngineSessionSpi` qonûnî qetina hîdorîbûna girêdanê, veguhastina wê, rawestandina çar-qatî ya dem-derbasbûyî û nimûneya `UsageSlice` ya yek-dilêr.
- Riya guherîna parvekirî û pêşîlêgirtina loopê (`cdc`): `CdcOrigin`, `LogicalMutation`, `LogicalBatch` û `ReplSourceSpi` / `ReplSinkSpi` sînorên derve û hundirî yên kopîkirina mantîqî ya çar-motoran bi yekeyî dikin.
- Pîvan û komkirina SaaS (`metering`): `UsageSinkSpi` parçeyên hesabê zêde-bûyî yên bi motor, bi rêxistin, bi dasgûy û bi darçayî ji her dilêr-xebatkar werdigire.
- Lêristina motoran (`module`): `EngineModuleSpi` bi cureyên têkiliyî yên dema-kompîlerê, portên protokolan û dîtinên Keyspace bi awayekî statîk li ser topolojiya karê dixwîne.
