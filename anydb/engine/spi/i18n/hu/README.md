# anydb_engine_spi

Több protokollú motorok statikus dispatch-ú SPI szerződési rétege (a teljes réteg `!Send` és RPITIT; nulla `dyn` vtabla és szálközi lock).

## Szerződésfelosztás

- Hitelesítés és kapcsolatengedélyezés (`auth`): az `EngineLoginReq` egységesen kiolvassa a TLS SNI-t, az `org` indítási paramétert és a `user@org`-t; az `EngineAuthSpi` és a lineáris `ConnLease` az org/adatbázis/szerep három szintű kapcsolatkvótákat szabályozza.
- Munkamenet-életciklus és kapcsolat-dehidratáció (`session`): az `IdleSessionSpi` és az `EngineSessionSpi` a kapcsolat-dehidratációs parkolást, helyreállítást, négy szintű timeout-abortot és az egy magos `UsageSlice`-mintavételezést definiálja.
- Megosztott változási adatfolyam és hurok-megelőzés (`cdc`): a `CdcOrigin`, a `LogicalMutation`, a `LogicalBatch` és a `ReplSourceSpi` / `ReplSinkSpi` a négy motor logikai replikációjának bejövő és kimenő határait egységesíti.
- SaaS mérési aggregáció (`metering`): a `UsageSinkSpi` fogadja a munkamagok által kibocsátott motoronkénti, org-onkénti, adatbázisonkénti és szerepenkénti inkrementális számlázási szeleteket.
- Motor-komponálás (`module`): az `EngineModuleSpi` fordítási idejű asszociált típusokkal statikusan komponálja a különböző protokollportokat és Keyspace-nézeteket a futási topo-be.
