# anydb_store

Stòrachd sreathan is ruitheadh tranais anydb.

Tha dàta sreathan air a dh'chòdach a rèir TiKV Row Format v2 le deuchainn-suim CRC32; ann an `values` tha barral v2 gun label (slàn-àireamhan aig an leud as lugha le lùb ìosal, luachan flùigeach le còdadh com-pàirteach 8 bhaidseair, teacsa is beactaran mar bhaitsealan amh), co-chòrdte ri TiKV `write_v2_as_datum`, agus thèid na baidsearan-deuchainn a dh'àireamhadh a rèir `i64_le`, `u64_le`, `u32_le(len) || raw` de `encode_for_checksum`. Tha an deuchainn air a h-ath-rèiteachadh gu dìreach air an t-sliotadh amh; chan eil pròiseactachd phàirteach a' gabhail no a' copadh colban nach deach iarrtas a dhèanamh orra. Aig àm leughaidh, tha pròiseactachd a rèir masg colbhan, bidh colban a dhìth a' gabhail `ColumnMeta::default_val` gu fèin-ghnìomhach, agus mar sin chan eil `ADD COLUMN DEFAULT <constant>` a' feumachdachadh ath-sgrìobhadh sreathan a tha ann mu thràth.

Ann an clàran co-roinnte Mode A, tha gach iuchair leughaidh-sgrìobhaidh a' giùlan `_scope_id`; tha an raon sganadair air a chleachdadh sa mhìne `[0x04 || scope, 0x04 || (scope + 1))`, agus chan eil leughadh-eadar a' tachairt eadar eagraikan.

Tha an cuid tranais a' stiùireadh nan trì fhoirm — pheasamach, bhiodach, agus loidhne-lùib — gu aon-ghnìomhach: bidh cùis-phuing iuchair singilte a' cleachdadh `WakeUpModeForceLock`, bidh cùis-bhatach iuchraichean iomraidh a' cleachdadh `WakeUpModeNormal`; tha `FOR SHARE` / `FOR KEY SHARE` air an cur an cèill mar chùis co-roinnte TiKV 9, tha `FOR UPDATE` / `FOR NO KEY UPDATE` air an cur an cèill mar chùis chòmhla, agus tha `NOWAIT` is `SKIP LOCKED` air an taic le gach aon dhiubh.

Tha `RcCheckTs` air a chur air sa chùis àbhaisteach airson `READ COMMITTED`: bidh còmhlanan a' dèanamh ath-riaghailt bhoimhichte taobh a-staigh `TimeoutBudget`; bidh sganadh leathainneach a' fosgladh an sganaidh gu lèir a-rithist nuair a thèid an clàr-amais ùra ath-nuadhachadh, gus sealltainn de dhìleabaidhean eadar-dhealaichte eadar leathainnean san aon anagram a sheachnadh.

Tha `SAVEPOINT` a' savaidh sgrìobhaidhean, `NOTIFY` is neart cùis gach iuchair aig an domhainn sa chuid a-staigh; bidh till-bhualadh fo thrannsa a' fuasgladh cùisean-sreathan ùra aig an ìre seo a-mhàin; nuair a bheir an ìre seo cùis cho-roinnte a-muigh gu bhith na chùis chòmhla, bidh an till-bhualadh a' lughdachadh a-rithist chun na cùise cho-roinnte, agus bidh cùis a-muigh gan cumail na àite. Bidh cùisean ri fhuasgladh a' dol tro shuidheachadh hash airson ath-aithris a sheachnadh, agus tha cosg an till-bhualaidh a' sìor-mhoill ri àireamh cùisean an ìre seo.

Tha `SERIALIZABLE` a' cur an gnìomh `Mutation::Lock` air iuchraichean puing-leughaidh le deuchainn-sreath `SYS_SSI_EPOCH` aig ìre a' chlàir, a' diongthadh geilleadh sgrìobhaidh co-chothromach agus a' cur `40001` air ais. Tha cùis a' chruinneachaidh-leughaidh is ro-sgrìobhadh sreath an eagaidh a' giùlan `DoConstraintCheck` gus leigeil le TiKV 9 diongthadh deuchainn còmhlan-sreatha a sheachnadh. Nuair a gheibhear `SqlTxn::scan*` gu dìreach, thèid an eagaidh a chlàradh a rèir aghaidh-roimh na raoin: chan eil prìomh-iuchair gun chomharra no làimh choitcheann is raon-gnìomhaidh Mode A eadar-dhealaichte air an ìre baidseir, agus mar sin thèid dhà eugaid — eagaidh gun raon-gnìomhaidh is eagaidh raon-gnìomhaidh roghnais — a chlàradh ann an dòigh cho-thaobhach gus seachnadh gur eagal aig sganadh Mode B phantam-sreath aig ìre a' chlàir. Chan eil eagaidh an aon chlàir no raon-gnìomhaidh air a leughadh ach aon uair.

## Cleachdadh

Tha an eisimplear gu h-ìosal a' curnadh feart `mock` agus a' stiùireadh buidheann-mòmaid a-staigh a' phròiseis gu dìreach:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Tha sgrìobhaidhean a' fàgail sa chuid a-staigh, chan eil iad a' dol a-steach do ThiKV ach aig àm geillidh.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Eadar-aghaidh

### Stòrachd sreathan

- `TableStore::new`: a' ceangal mion-sgrìobhadh a' chlàir is colban prìomh-iuchair, a' dearbhadh àireamh chlàir fhisigeach is raon-gnìomhaidh Mode A.
- `TableStore::row_key` is `row_range`: iuchair-sreath is raon le raon-gnìomhaidh.
- `TableStore::get`, `batch_get`, `scan`: leughadh a rèir masg colbhan, le luachan àbhaisteach catalaig a' lìonadh colban a dhìth; bidh `batch_get` a' sireadh san t-suidheachadh tranais an toiseach, is na h-iuchraichean eile air an cur còmhla gu leughadh batach-snap aon, airson `BatchPointGet` is `IndexLookUp` a' tilleadh chun a' chlàir.
- `TableStore::scan_index`: sganadh inntrighear dhàsan; fo `SERIALIZABLE`, thèid tionndadh ro-ràth aig ìre a' chlàir a chlàradh aig an aon àm. Bidh raon iuchair a' cur teirmean `Included` / `Excluded` an cèill mar chrìoch sganadair leth-fosgailte.
- `TableStore::put_row`, `insert`, `update`, `delete`: sgrìobhadh is cumail ann an òrdugh inntrighear dhàsan; chan eil `put_row` a' cur an òrdugh ann; nuair a dh'ionnsaicheas `tier_policy` sgrìobhadh, thèid `Error::ReadOnlyTier` (`25006`) a thilleadh. Bidh `insert` a' cur `Assertion::NotExist` ris a' phrìomh-iuchair sreath is ris na h-iuchraichean-ainm aon-tìde gun dhìon `NULL`, agus bidh ro-sgrìobhadh a' diongthadh aon-ghluasad. Bidh sguirteadh is ùrachadh a' dèanamh a-rèir fhad sreath amh air a leughadh; bidh sguirteadh a' gabhail iuchair is colban ro-ràth a-mhàin; bidh sguirteadh inntrighear còmhaig a' cleachdadh `IndexSpec::key_of` a-mhàin gus iuchair a thogail, agus mar sin chan eil feum air colban `INCLUDE` a dhol a-steach don phròiseactachd sguirte.
- `TableStore::prepare_backfill`: a' gineadh seòrsa-inntrighear a ghabhas ath-chleachdadh airson inntrighear a thogail beò, airson DDL a' cur a-rithist gu sreath air sreath.
- `encode_row` is `decode_row`: còdadh is fuasgladh Row v2; tha barral gun label, bidh `decode_row` a' dèanamh ath-rèiteachadh CRC32 air an bharral amh a rèir shonra TiKV.

### Trannsa

- `SqlTxn::begin_mock` is `begin_tikv`: cruthachadh trannsa; bidh `SqlTxnCfg` a' sealltainn ìre-eagarachd, modh co-chothromachd, `txn_source` is buidseat ùine-machair. Chan eil `begin_mock` air a chompìlach ach nuair a tha an fheart `mock` air a chur an gnìomh; chan eil builg gu h-obrach a' toirt a-steach buidheann-mòmaid a-staigh a' phròiseis sa chùis àbhaisteach.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: bidh puing-leughadh a' sireadh sa chuid a-staigh an toiseach, an uair sin a' leughadh snap TiKV; bidh `batch_get` a' cur iuchraichean nach do bhuannaich sa chuid a-staigh a-steach do leughadh batach-snap aon; bidh sganadh leathainneach a' leughadh agus a' cur sgrìobhaidhean àiteach còmhla, chan eil sguirteadh àiteach a' dèanamh a' bhuaidh nas lugha na `limit`; chan eil taic ri sganadh raon an dèidh bruiseadh loidhne-lùib.
- `SqlTxn::lock_key_li` is `get_for_update`: cùis a rèir `LockStrength` is `LockWait`; bidh `NoWait` a' tilleadh `55P03`, bidh `SkipLocked` a' leum thar iuchraichean còmhla.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: sgrìobhadh fo thrannsa is bufsan fiosan; chan eil an domhainn-bhunaiteach a' clàradh loga till-bhualaidh aig an ìre os cionn; bidh `RELEASE` is `ROLLBACK TO` a' toirt a-mach loga an fho thrannsa gu dìreach agus ga chur còmhla ris an ìre-phàrant, gun chrìonadh airson gach iuchair.
- `SqlTxn::flush_chunk`: dìreach nuair nach eil glasadh pessimisteach ann agus nach eil puing-glèidh ann, cuir an sàs sgrìobhadh-sruthaidh; às dèidh an sgrìobhaidh, diùltaich `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: ron chur gu buil, dèan dearbhadh SSI; aig ais-tharraing, leig às a h-uile glas sa bhad. Ann an TiKV fìor, cleachd `RcCheckTs` aig `start_ts` gus seata leughaidh-puing a chleachdadh gus cur gu buil co-shìnte a lorg aig aon àm, gun tiotal-ama PD a bharrachd a dh'fheumail; ceasnach an t-simileadair clàr dreach ionadail.
- `SqlTxn::attach_schema_validator`: ceangail dearbhadh leas ionadail a' nòd; ma tha an leas dligheach agus an dreach co-ionann, leum leughadh catalog aig cur gu buil; ma tha an leas seachd no ma tha an dreach mì-cho-ionann, tille air ais gu sgrùdadh barral catalog ùghdarrasach
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: a' clàradh `UsageDelta` a rèir doimhneachd an t-sàbhail-phuing (baid-searg nan lìn, baid-searg nan innleasan, àireamh nan lìn air an sgrìobhadh); `RELEASE` a' cothladh, `ROLLBACK TO` a' cur air falbh, chan ann ach ann an `TxnOutcome.usage` aig `COMMIT` a thèid a chruinneachadh.

### Stàid is Mearainn

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; an dèidh fàilligeadh chan eil ach tillteachd ceadaichte, còd mhearainn `25P02`.
- `Error::sqlstate`: `40001` fàilligeadh seòraicheachaidh, `55P03` glèidhtiche nach eil ri fhaighinn, `57014` cnap an abhail air an abairt, `25P04` cnap an abhail air a' phròiseis, `25P03` cnap an abhail air neo-ghnìomhachd sa phròiseas, `25006` leughadh-a-mhàin sreathaichte, `0A000` do-dhèanta; glèidh mearainn an clàir is an innleas an SQLSTATE aca fhèin, agus tha iad co-chòrdail ri `to_pg_diag().sqlstate`.
