# anydb_store

Uhifadhi wa mstari na njia za mfululizo za anydb.

Data ya mstari imepachwa kwa TiKV Row Format v2 pamoja na uthibitisho wa CRC32; ndani ya `values` kuna bebi v2 isiyo na lebo (namba kamili kwa ukomo dogo wa little-endian, namba za desimali kwa eneo la kulinganishika la baibiti 8, maandishi na vekta kama baibiti asilia), ikisambaa na TiKV `write_v2_as_datum`; baibiti za uthibitisho zinahesabiwa kulingana na maelezo ya `encode_for_checksum` ya `i64_le`, `u64_le`, `u32_le(len) || raw`. Uthibitisho huundwa upya moja kwa moja dhidi ya sehemu ya bebi asilia; mchoro wa sehemu ya safu haitafsiri nakala wala haunakili safu zisizohitajika. Wakati wa kusoma, mchoro unafanyika kulingana na ukufuzi wa safu; safu zisizopo huchukua kiotomatiki `ColumnMeta::default_val`, kwa hiyo `ADD COLUMN DEFAULT <konstanti>` haihitaji kuandika upya mistari iliyoupo.

Katika jedwali la kiwango cha pamoja la Mode A, kila kitufe cha kusoma au kuandika kina `_scope_id`; eneo la tafsiri linakamwa ndani ya `[0x04 || scope, 0x04 || (scope + 1))`, hakuwa na kusomaji la kurusha kati ya mashirika.

Taratibu ya mfululizo inaendesha muonekano tatu kwa mbinu moja: lock ya nukta ya kitufe kimoja inatumia `WakeUpModeForceLock`, lock ya kikundi ya vitufe vingi inatumia `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` hulinganishwa na lock ya kiwango cha pamoja la TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` hulinganishwa na lock ya kutengwa, zote zikitumia `NOWAIT` na `SKIP LOCKED`.

`READ COMMITTED` inaanzisha `RcCheckTs` kwa chaguo-msingi: mgongano husasishwa kwa kikomo cha `TimeoutBudget`; tafsiri ya kurasa huanzisha upya tafsiri nzima wakati wa kurufuisha saa ya asili, ikikwepa kuona picha tofauti ndani ya sentensi moja.

`SAVEPOINT` hifadhi kwa kina katika tabaka la ndani: kuandikwa, `NOTIFY` na nguvu ya lock ya kila kitufe; kurudisha mfululizo chini hutoa lock mpya za mistari ya tabaka hili pekee; tabaka hili linapoongeza lock ya kiwango cha pamoja ya nje kuwa ya kutengwa, kurudisha linairudisha kuwa ya kiwango cha pamoja, lock ya nje inabaki ilivyo. Lock zilotakiwa kutolewa zinatambuliwa kwa seti ya hesabu; gharama ya kurudisha ni sawia na idadi ya lock za tabaka hili.

`SERIALIZABLE` inathibitisha kwa kukagua `Mutation::Lock` ya vitufe vya kukagua na mstari wa toleo wa `SYS_SSI_EPOCH` wa kiwango cha jedwali, ikikataa kuandika kwa miguu-mwanga ya pamoja wakati wa kuthibitisha na kurejesha `40001`. Lock za seti ya kusoma na kuandika mbele ya mstari wa enzi zote zina `DoConstraintCheck`, kutorudisha TiKV 9 kutoroshwa kwa ukaguzi wa mgongano wa toleo. Kuita moja kwa moja `SqlTxn::scan*` hufafanua enzi kulingana na awali ya eneo: kitufe chasiyo na alama au kitufe cha msingi cha kiwango cha pamoja na eneo la Mode A havitambuliki kwa baibiti, hivyo enzi mbili zinafanywa za kisha kwa eneo lisilo na mstari na eneo la kadirio, kutorudisha tafsiri ya Mode B kutoroshwa kwa kusoma kwa miguu-mwanga ya kiwango cha jedwali. Enzi ya jedwali au eneo moja huchukuliwa mara moja pekee.

## Matumizi

Mifano ifuatayo huanzisha sifa ya `mock`, ikikamua moja kwa moja jumuiya ya mimba ya ndani ya mchakato:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Kuandika huhifadhiwa katika tabaka la ndani; huingia ndani ya TiKV tu wakati wa kuthibitisha.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Kiungo

### Uhifadhi wa Mstari

- `TableStore::new`: kuunganisha maelezo ya jedwali na safu za kitufe cha msingi, kukagua namba ya kimwili ya jedwali na eneo la Mode A.
- `TableStore::row_key`, `row_range`: vitufe vya mstari na eneo linalo na eneo la hatima.
- `TableStore::get`, `batch_get`, `scan`: kusoma kwa ukufuzi wa safu, safu zisizopo hujazwa na thamani za chaguo-msingi za kumbukumbu; `batch_get` huchunguza kwanza tabaka la mfululizo, vitufe visivyo katika tabaka vilichanganishwa katika kusoma moja la picha ya kikundi, kwa `BatchPointGet` na `IndexLookUp` kurudisha jedwali.
- `TableStore::scan_index`: kusoma nyegere ya viwili; chini ya `SERIALIZABLE`, toleo la kiziborishi cha kiwango cha jedwali linakamilika kwa pamoja. Mipaka ya kitufe inabadilisha `Included` / `Excluded` kuwa mipaka ya kusoma isiyo ya kawili.
- `TableStore::put_row`, `insert`, `update`, `delete`: kuandika na uhakiki wa nyegere ya viwili; `put_row` hahakikishi nyegere; `tier_policy` inakataa kuandika ikarudisha `Error::ReadOnlyTier` (`25006`). `insert` hutoa `Assertion::NotExist` kwa kitufe cha mstari mkuu na vitufe vya nyegere yenye kipekee ambavyo `NULL` siyo ya kushindwa, upinduzi wa `insert` unakataliwa na kuandika mbele. Kufuta na kubadilisha zinarejea urefu asilia wa mstari umesomwa; kufuta hutafsiri nakala kitufe na safu za kiziborishi pekee; kufuta la nyegere ya kufunika hutumia `IndexSpec::key_of` tu kujenga kitufe, hivyo safu za `INCLUDE` hazihitaji kuendelea katika mchoro wa kufuta.
- `TableStore::prepare_backfill`: kuzalisha maelezo ya nyegere yanayoweza kurejeshwa kwa uundaji wa nyegere ya online, kwa DDL backfill kutumia upya kila mstari.
- `encode_row`, `decode_row`: upachaji na kutafiri nakala ya Row v2; bebi haina lebo, `decode_row` hupiga tena CRC32 dhidi ya bebi asilia kulingana na maelezo ya TiKV.

### Mfululizo

- `SqlTxn::begin_mock`, `begin_tikv`: kutengeneza mfululizo, `SqlTxnCfg` huamua kiwango cha utenganisho, hali ya miguu-mwanga, `txn_source` na bajeti ya muda. `begin_mock` hupakuliwa tu wakati sifa ya `mock` imewashwa; muundo wa bidhaa kwa chaguo-msingi haujumuishi jumuiya ya mimba ya ndani ya mchakato.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: kukagua kwa nukta kwanza kuchunguza tabaka, kisha kusoma picha ya TiKV; `batch_get` hutumia tu vitufe visivyo katika tabaka kwa kusoma picha moja ya kikundi; tafsiri ya kurasa huchanganisha kuandika la ndani, kufuta la ndani halifanyi matokeo yakuwepo chini ya `limit`; tafsiri ya eneo baada ya kuwasha upya ya pipeline haitumii.
- `SqlTxn::lock_key_li`, `get_for_update`: kufunga kulingana na `LockStrength` na `LockWait`; `NoWait` hurejesha `55P03`, `SkipLocked` hataruka vitufe vinavyogongana.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: kuandika la mfululizo chini na kumbusho; kina cha msingi hakuhifadhi rekodi ya kurudisha za tabaka za juu, `RELEASE` na `ROLLBACK TO` hutoa moja kwa moja rekodi za mfululizo chini na kuzichanganisha katika tabaka la mzazi, hakuna kupinda kila kitufe.
- `SqlTxn::flush_chunk`: Inawasha kupasha kwa mng'ao tu ikiwa hakuna funguo la hofu na hakuna savepoint; baada ya kupasha, inakataa `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Inagawa ukaguzi wa SSI kabla ya commit; rollback inatenga funguo zote mara moja. TiKV halisi hutumia seti ya kusoma kwa nukta ya `RcCheckTs` kwenye `start_ts` kugundua vitumishi vya pamoja mara moja, ikikwisha kuita timestamp za PD; simulator inachunguza jedwali la visho la ndani.
- `SqlTxn::attach_schema_validator`: Inaweka uthibitisho wa kiraia la nodi mahali; ikiwa kiraia bado iko halali na visho vinalingana, commit inaruka kusoma catalog, ikiwa imekwisha muda au visho hayalingani, inarudi kwenye ukaguzi wa kizuizi cha catalog rasmi.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Inarekodi `UsageDelta` kwa kina cha savepoint (baiti za mstari, baiti za index, idadi ya mistari iliyokandwa); `RELEASE` inachanganya, `ROLLBACK TO` inataxa, na hufunikwa tu kwenye `TxnOutcome.usage` ya `COMMIT`.

### Hali na Makosa

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; baada ya kushindwa, kurodhubiti pekee kinaruhishwa, msimbo wa kosa `25P02`.
- `Error::sqlstate`: `40001` kushindwa kwa serialization, `55P03` funguo halipatikani, `57014` muda wa sentensi umekwisha, `25004` muda wa transaction umekwisha, `25P03` muda wa kutuliza ndani ya transaction umekwisha, `25006` tabaka la kusoma pekee, `0A000` haiendani; makosa ya catalog na index yaliyofunwa yanaendelea kutumia SQLSTATE yao, na yanalingana na `to_pg_diag().sqlstate`.
