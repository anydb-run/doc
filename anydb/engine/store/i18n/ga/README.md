# anydb_store

Stóráil shraitheanna agus rútháil trácht aondb.

Códaitear sonraí sraithe de réir TiKV Row Format v2 le seicseam CRC32; laistigh de `values` tá iarmhíochtaí v2 gan chomhartha (slánuimhreacha i leithead is lú beag-líontach, sluaimeanna le code 8 bhiyte in-aireamh, téacs agus veictear mar bháite amh), comhghreaghtaithe le `write_v2_as_datum` TiKV; ríomhtar báite an seicseime de réir `i64_le`, `u64_le`, `u32_le(len) || raw` spec `encode_for_checksum`. Athríomhtar an seicseam go díreach ar an sleac iarmhíochta amh; ní dhíchódófaidh ná ní chóipeálfaidh cur in áireamh colúin pháirtí colúin gan iarrt. Ag léamh, déanfar cur in áireamh de réir masca colúin; glacann colúin easlamh go huathoibríoch `ColumnMeta::default_val`, mar sin ní gá do `ADD COLUMN DEFAULT <constant>` sreabhadh sreabha a dhéanamh ar shraith atá ann cheana.

I dtáblaí a roinnt in Mode A, bíonn `_scope_id` ag gach eochair léite/scríobhthe; clampáiltear raonta an scanáigh go `[0x04 || scope, 0x04 || (scope + 1))`, agus ní bheidh léamh tras-thacaí idir eagraíochtaí.

Tiomnaíonn an chise trasghearrta foirmithe páirceálach, optamach agus píblíneach: úsáideann eascaigh phointe einsil `WakeUpModeForceLock`, eascaigh bhaisc il-eochrach `WakeUpModeNormal`; máipítear `FOR SHARE` / `FOR KEY SHARE` go heascaigh chomhroinnte TiKV 9, agus `FOR UPDATE` / `FOR NO KEY UPDATE` go heascaigh eascamhacha, tacaíonn siad le `NOWAIT` agus `SKIP LOCKED` araon.

Cheadaíonn `READ COMMITTED` `RcChatTs` de ghnáth: déanann comhlachtú athiarrach teoranta laistigh de `TimeoutBudget`; athosclaíonn scanadh leathanaigh an scanadh go hiomlán nuair a athnuaítear stampacha ama, ag seachaint snáipíneacha éagsúla tras-ghléas i gcean amháin.

Sábhalaíonn `SAVEPOINT` scríbhinní, `NOTIFY` agus neart eascaigh gach eochair ag doimhneacht sa chise áitiúil; ní scaoiltear ach eascaigh shraith nua a cuireadh leis ag an leibhéal seo i ndroidh na fo-thrasghearrta; nuair a uasghraíonn an leibhéal seo eascaigh chomhroinnte sheachtrach go heascamhach, íslíonn an troidh ar ais go comhroinnte, fanann an eascaigh sheachtrach gan athrú. Déantar eascaigh le scaoileadh a dhéanmhaileacht trí shlabhra hasca, tá costais an troidh comhréireach le líon eascaigh ag an leibhéal seo.

Diúltaíonn `SERIALIZABLE` comhscagadh scríbe tras-ghabháil trí `Mutation::Lock` eochair léite phointe agus seiceáil sreabh `SYS_SSI_EPOCH` leibhéal tábla, ag cur `40001` ar ais ag cur i gceann. Tá `DoConstraintCheck` ag eascaigh léite agus ag tús-scríobh sreabh, ag seachaint TiKV 9 seiceáil comhdhéanta sreabh a shaoradh. Nuair a ghlaotar `SqlTxn::scan*` go díreach, cláraítear sreabha de réir réamhín réimse: ní féidir eochracha príomha lámha ginearálta gan comhartha nó raon Mode A a idirdheisceáil ar leibhéal báití, mar sin cláraítear sreabh gan raon agus sreabh raon in-éagsúl ag an am céanna, ag seachaint scanadh Mode B sreabh chomhtha phainitéimh leibhéal tábla a chailliúint. Ní leititear sreabh an tábla nó an raoin chéanna ach uair amháin.

## Úsáid

Cheadaíonn na samplaí thíos gné `mock`, ag tiomáint chluicín samhla in-inne allann go díreach:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Fanann scríbhinní sa chise áitiúil, ní thagann siad isteach i TiKV ach ag cur i gceann.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Idirlíon

### Stóráil shraitheanna

- `TableStore::new`: ceanglaíonn cur síos an tábla agus colúin an eochair phríomha, seiceálann uimhir fhísiciúil an tábla agus raon Mode A.
- `TableStore::row_key`, `row_range`: eochracha sraithe agus raonta le raon.
- `TableStore::get`, `batch_get`, `scan`: léamh de réir masca colúin, líonann colúin easlamh luach bunaithe an chatalaigh; seiceálann `batch_get` an chise trasghearrta ar dtús, cuirtear eochracha eile mar léamh baisc snáipíne amháin, ar son `BatchPointGet` agus `IndexLookUp` filleadh ar an tábla.
- `TableStore::scan_index`: scanadh innéacs dhara céime; faoi `SERIALIZABLE`, cláraítear leagan focal ceiste leibhéal tábla ag an am céanna. Tiontaíonn raonta eochracha pointí `Included` / `Excluded` go mearca scanadh leathoscailte.
- `TableStore::put_row`, `insert`, `update`, `delete`: scríobh agus coinníollacht innéacs dhara; ní choinníonn `put_row` innéacs; nuair a dhiúltaíonn `tier_policy` scríobh, tugann sé `Error::ReadOnlyTier` (`25006`) ar ais. Cuirtear `Assertion::NotExist` leis ar eochair phríomha na sraithe agus ar eochracha innéacs uathúla neamh-íslithe `NULL`; diúltaíonn tús-scríobh scriosadh deireach. Úsáideann scriosadh agus nuashonrú fad na sreabha amha a bhí ar an suíomh cheana, níl scriosadh ach eochair agus colúin a dhítear don focal ceiste ag déanna dhíchódú; ní úsáideann scriosadh inneacs uathúil ach `IndexSpec::key_of` le heochair a thógail, mar sin ní gá do choluinn `INCLUDE` teacht isteach i gcur in áireamh an scriosaigh.
- `TableStore::prepare_backfill`: gineann sé gnéas innéacs in-úsáid arís le haghaidh tógáil innéacs beo, le haghaidh DDL aonair scriosadh sreabh ar sreabh.
- `encode_row`, `decode_row`: code/díchodáil Row v2; tá na hiarmhíochtaí gan chomhartha, athríomhann `decode_row` CRC32 ar an iarmhíocht amh de réir spec TiKV.

### Trasghearrtí

- `SqlTxn::begin_mock`, `begin_tikv`: cruthaíonn trasgharra, sainíonn `SqlTxnCfg` leibhéal dialaithe, mód comhpháirteachta, `txn_source` agus buiséad amach. Ní chompailtear `begin_mock` ach nuair a bhíonn an gné `mock` cheadaithe; ní thagann tógáil táirgthe cluicín samhla in-inne allann isteach go huathoibríoch.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: seiceálann léamh phointe an chise áitiúil ar dtús, ansin léann sé snáipín TiKV; ní chuireann `batch_get` ach eochracha a d'éilíodh gan bhua ag an chise áitiúil isteach i léamh baisc snáipíne amháin; léann scanadh leathanaigh agus cuimseann sé scríbhinní áitiúla, ní dhéanann scriosadh áitiúil toradh níos lú ná `limit`; níl scanadh raon leathanaigh tar éh flosa píblíne ceadaithe.
- `SqlTxn::lock_key_li`, `get_for_update`: cuireann sé eascaigh de réir `LockStrength` agus `LockWait`; tugann `NoWait` `55P03` ar ais, léimann `SkipLocked` thar eochracha a bhfuil comhlacht acu.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: scríbhinní fo-thrasghearrta agus buafair fógraí; ní chruthaíonn doimhneacht bhunaidh loga cealaigh don chise áitiúil, bailíonn `RELEASE` agus `ROLLBACK TO` loga an fo-thrasghearrta as agus cuimsítear sa phaire, gan gclón a dhéanamh do gach eochair.
- `SqlTxn::flush_chunk`: níor chuirtear an sraithshuíomh ar siúl ach amháin nuair nach bhfuil glas pesimisteach ann ná pointe sábhála; tar éis an tsuímh, diúltaítear do `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: déantar deimhniú SSI sula ndéantar an comhaontú; nuair a dhéantar an cúiteamh, scaoiltear na glasa go léir láithreach. I TiKV fíor, úsáidtear tacar léite phointe `RcCheckTs` ag `start_ts` chun comhaontuithe comhuaineacha a aimsiú in aon turas amháin, gan stampáil ama PD a iarraidh a thuilleadh; déanann an t-ionsamhlóir fiosrú ar an tábla leagain áitiúil.
- `SqlTxn::attach_schema_validator`: nascann sé cruthúnas cíos áitiúil an nóid; nuair atá an cíos bailí agus an leagan comhsheasmhach, fágtar léitheoireacht an chatalóige ar lár le linn an chomhaontaithe; nuair atá sé thar dáta nó mura bhfuil an leagan ag teacht le chéile, filítear ar sheiceáil bharrach údarásach an chatalóige.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: taifeadtar `UsageDelta` (baiteanna n-earnálacha, baiteanna n-innéacs, líon n-earnálacha scríofa) de réir doimhneacht an phointe sábhála; comhcheanglaítear le `RELEASE`, díbrítear le `ROLLBACK TO`, agus ní chuirtear le chéile ach in `TxnOutcome.usage` an `COMMIT`.

### Staid

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; ní ceadaithear ach gáire tar éis teip, cód earráide `25P02`.
- `Error::sqlstate`: `40001` teip sraitheaithe, `55P03` rún neamh-innascach, `57014` am-bhriseadh ráita, `25P04` am-bhriseadh imeachta, `25P03` am-bhriseadh neonaigh sa himeacht, `25006` sraith amhail a léamh amháin, `0A000` neamhthaca; leanann earráidí catáige is innéacs a bhíonn pacáilte a SQLSTATE féin, agus tá siad comhsheasmhach le `to_pg_diag().sqlstate`.
