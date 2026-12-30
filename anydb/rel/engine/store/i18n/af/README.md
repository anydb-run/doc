# anydb_store

anydb se ryopberging en transaksieroete.

Rydata word volgens TiKV se Row Format v2 gekodeer en met 'n CRC32-kontrolesom versien; `values` bevat 'n ongemerkte v2-lading (heelgetalle in minimale breedte, klein-eindig; dryfpunte met 8-baie vergelykbare kodering; teks en vektore as ruwe grepe), ooreenstemmend met TiKV se `write_v2_as_datum`, terwyl die kontrolegrepe bereken word volgens `encode_for_checksum` se `i64_le`, `u64_le`, `u32_le(len) || raw`-spesifikasie. Die kontrolesom word direk oor die ruwe lading-skyf herbereken; gedeeltelike kolomprojeksies ontkodeer of kopieer nie onversoekte kolomme nie. Tydens lees word projeksie volgens die kolommasker uitgevoer; ontbrekende kolomme kry outomaties `ColumnMeta::default_val`, sodat `ADD COLUMN DEFAULT <konstante>` nie bestaande rye hoef te herskryf nie.

In Modus A dra elke lees- en skryfsleutel van 'n gedeelde tabel `_scope_id`; die skandeerinterval word beklem tot binne `[0x04 || scope, 0x04 || (scope + 1))`, sodat organisasies nie onderling data lees nie.

Die transaksievlak stuur eenvormig die pessimistiese, optimistiese en pyplyn-vorme: puntvergrendeling van 'n enkele sleutel gebruik `WakeUpModeForceLock`, batchvergrendeling van verskeie sleutels gebruik `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` word na TiKV 9 se gedeelde slotte toegewys, en `FOR UPDATE` / `FOR NO KEY UPDATE` na eksklusiewe slotte; almal ondersteun `NOWAIT` en `SKIP LOCKED`.

`READ COMMITTED` skakel `RcCheckTs` standaard aan: konflikte word binne `TimeoutBudget` 'n beperkte aantal kere herprobeer; 'n bladsy-tot-bladsy skandeer begin tydens tydstempelverversing weer van voor af om te voorkom dat dieselfde stelling oor bladsye heen verskillende oomblikbeelde sien.

`SAVEPOINT` bewaar op die plaaslike oplaag, volgens diepte, skrywings, `NOTIFY` en die slotsterkte van elke sleutel; wanneer 'n subtransaksie teruggerol word, word slegs die ryslotte wat op hierdie vlak bygevoeg is, vrygestel. Wanneer hierdie vlak 'n gedeelde slot van die buitenste vlak na 'n eksklusiewe slot opgradeer, word dit tydens terugroling na 'n gedeelde slot afgegradeer, terwyl die buitenste slot onaangetas bly. Slotte wat vrygestel moet word, word met 'n hasjversameling ontdubbel; die terugrolkoste is eweredig aan die aantal slotte op hierdie vlak.

`SERIALIZABLE` gebruik `Mutation::Lock` op puntleessleutels en rykontrole volgens die tabelvlak-`SYS_SSI_EPOCH`-weergawe om tydens indiening gelyktydige skryfverdraaiings te verwerp en `40001` terug te gee. Sowel die leesversameling se slot as die voorafgeskrewe era-ry bevat `DoConstraintCheck` om te voorkom dat TiKV 9 weergawekonflikkontroles oorslaan. Wanneer `SqlTxn::scan*` direk aangeroep word, word die era volgens die intervalvoorvoegsel aangemeld: ongetekende of openbare-handvatsel-hoofsleutels en Modus A se werkingsterreine is op greepvlak ononderskeibaar, daarom word era's sonder en met kandidaat-werkingsterreine albei aangemeld om te voorkom dat Modus B se skandeer tabelvlak-fantoomlees misloop. Die era van dieselfde tabel of werkingsterrein word slegs een keer gelees.

## Gebruik

Die volgende voorbeelde aktiveer die `mock`-eenskap en dryf 'n prosesbinne-simulasiekluier direk:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skryfies bly in die plaaslike oorlaag en betree slegs TiKV by aankondiging.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Koppelvlak

### Ryopsberging

- `TableStore::new`: bind tabelbeskrywing en primêre sleutelskolke, verifieer fisiese tabelnommer en Mode A-reikwys.
- `TableStore::row_key`, `row_range`: ry-sleutels en intervals in reikwys.
- `TableStore::get`, `batch_get`, `scan`: lees volgens kolkmascotte, ontbrekende kolke word met katalogusstandarde aangevul; `batch_get` soek eers in die transaksieoorlaag, die oorblywende sleutels word saamgevoeg tot een momentopname-batchlees vir `BatchPointGet` en `IndexLookUp`-terugna-tabelgebruik.
- `TableStore::scan_index`: deurloop sekondêre indeks; onder `SERIALIZABLE` word tabelvlak-predikaatversies gelyktyds geregistreer. Sleutelsintervals transformeer `Included`/`Excluded`-eindpunte na halfoop deursoopsgrense.
- `TableStore::put_row`, `insert`, `update`, `delete`: skryf en sekondêre indeks-onthouding; `put_row` onderhou nie indeks nie; wanneer `tier_policy` skryf weier, word `Error::ReadOnlyTier`（`25006`） teruggegee. `insert` hegt `Assertion::NotExist` aan primêre ry-sleutels en nie-afgraderende `NULL`-unieke indeksleutels, herhaalde insetting word deur voor-skrif geweier. Uitwissing en opdatering hergebruik die reeds gelees oorspronklike rylengte, uitwissing dekodeer slegs sleutels en predikaatbenodigde kolke; dek-indeks-uitwissing gebruik slegs `IndexSpec::key_of` om sleutels te konstrueer, dus hoef `INCLUDE`-kolke nie in die uitwisprojeksie op te tree nie.
- `TableStore::prepare_backfill`: genereer 'n hergebruikbare indeksespesifikasie vir onlyn indeksbou, vir DDL-backfill per-ry hergebruik.
- `encode_row`, `decode_row`: Row v2-encoder/ontkoder; laai word ontmerke, `decode_row` herbereken CRC32 op die oorspronklike laai volgens die TiKV-norm.

### Transaksies

- `SqlTxn::begin_mock`, `begin_tikv`: skep transaksies, `SqlTxnCfg` spesifiseer isolasieniwel, konkurrensiemodus, `txn_source` en tydouitbudget. `begin_mock` word slegs gekompileer wanneer die `mock`-eenskap geaktiveer is; produksie-bou bring standaard nie 'n prosesbinne-simulasiekluier in nie.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punt-lees soek eers die oorlaag, lees dan TiKV-momentopname; `batch_get` stuur slegs sleutels wat die oorlaag gemis het na 'n enkele batch-momentopname-lees; deursoop lees per bladsy en verenig plaaslike skryfies, plaaslike uitwissing maak resultate nie minder as `limit` nie; reikdeursoop na pyplyn-verfris word nie ondersteun nie.
- `SqlTxn::lock_key_li`, `get_for_update`: sluit volgens `LockStrength` en `LockWait`; `NoWait` gee `55P03` terug, `SkipLocked` slaan konflikte sleutels oor.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: subtransaksie-skryf en kennisgewing-buffer; basiese diepte registreer nie die oorlaag-ongedaan-maklog nie, `RELEASE` en `ROLLBACK TO` verwyder die subtransaksie-log direk en voeg in by die ouerlaag, kloon nie per sleutel nie.
- `SqlTxn::flush_chunk`: Aktiveer netstroom-spoel slegs wanneer geen pessimistiese slote en geen spypunte nie; ná spoel word `ROLLBACK TO SAVEPOINT` geweier.
- `SqlTxn::commit`, `rollback`: Voer SSI-verifikasie voor kommitering uit; terugdraai onmiddellik alle slote vry. Werklike TiKV gebruik die `RcCheckTs`-punte-leesversameling op `start_ts` om gelyktydige kommiterings in een deurloop te ontdek en vra nie meer bykomende PD-tydmerke nie; die simulator bevra die plaaslike weergawetabel.
- `SqlTxn::attach_schema_validator`: Knoop die node se plaaslike huurbewys aan; wanneer die huur geldig is en die weergawe ooreenstem, slaan kommitering die kataloguslees oor; wanneer dit verval is of die weergawe nie ooreenstem nie, word daar teruggeval op die outoritêre katalogusheiningstoetse.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Teken `UsageDelta` (ry-bytes, indeks-bytes, aantal geskrewe rye) volgens spypuntdiepte op; `RELEASE`-waardes word saamgevoeg, `ROLLBACK TO`-waardes word verwerp, en slegs in `COMMIT` se `TxnOutcome.usage` word dit ingevou.

### Status en foute

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; ná 'n mislukking word slegs terugdraai toegelaat, foutkode `25P02`.
- `Error::sqlstate`: `40001` serialiseringsmislukking, `55P03` slot nie beskikbaar nie, `57014` aansoek-oortyd, `25P04` transaksie-oortyd, `25P03` onaktiewe-oortyd binne transaksie, `25006` slegs-leeslaag, `0A000` nie ondersteub nie; ingepakte katalogus- en indeksfoute behou hul eie SQLSTATE en stem ooreen met `to_pg_diag().sqlstate`.
