# anydb_store

anydb rindu glabāšana un transakciju maršrutēšana.

Rindu dati tiek kodēti ar TiKV Row Format v2, pievienojot CRC32 pārbaudes summu; `values` satur atzīmētu v2 aploci (veseli skaitļi — ar minimālo platumu mazajā galā, peldošie skaitļi — ar 8 baišu salīdzināmo kodējumu, teksts un vektori — neapstrādātas baits), saskaņot ar TiKV `write_v2_as_datum`; pārbaudes bajiņas aprēķinātas pēc `encode_for_checksum` `i64_le`, `u64_le`, `u32_le(len) || raw` specifikācijas. Pārbaude tiek pārrēķināta tieši pret neapstrādāto aplocekles šķēli; daļēja kolonnu projektešana neizkodē un nekopē nenorādītās kolonnas. Lasīšanā projekta notiek pēc kolonnu maskas, trūkstošajām kolonnām automātiski piešķirta `ColumnMeta::default_val`, tāpēc `ADD COLUMN DEFAULT <konstants>` neprasa pērcerakstīt esošās rindas.

Mode A kopīgo tablo katram lasīšanas-rakstīšanas atslēgai ir `_scope_id`; skenēšanas intervals ierobežots ar `[0x04 || scope, 0x04 || (scope + 1))`, tāpēc starp organizācijām nenotiek šķērslasīšana.

Transakciju slānis vienoti vadina pesimistisko, optimistisko un cauruļvada režīmus: vienas atslēgas punkta bloķēšanai izmantots `WakeUpModeForceLock`, daudzu atslēgu grupas bloķēšanai — `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` kartējas uz TiKV 9 kopīgo bloķējumu, `FOR UPDATE` / `FOR NO KEY UPDATE` — uz izslēgšanos bloķējumu, abi atbalsta `NOWAIT` un `SKIP LOCKED`.

`READ COMMITTED` noklusējumā ieslēg `RcCheckTs`: konfliktus `TimeoutBudget` ietvaros apstrādā ar ierobežotu mēģinājumu skaitu; lapu skenēšana atsvītro laika zīmogu, atverot visu skenēšanu, lai viena un tā pati darbība pārlapās ne redzētu atšķirīgu momentuzņēmumu.

`SAVEPOINT` lokālajā pārklājošajā slānī pēc dziļuma saglabā rakstīšanu, `NOTIFY` un katras atslēgas bloķēšanas stiprumu; apakštransakcijas atpakaļgriešana atbrīvo tikai šajā slānī pievienotos rindu bloķējumus; ja šis slānis ārējo kopīgo bloķējumu atjaucina uz izslēgšanos, atpakaļgriešana to samazina atpakaļ uz kopīgo, ārējais bloķējums paliek neskarts. Atbrīvojamie bloķējumi atdarināti ar hāša kopu; atpakaļgriešanas izmaksas ir proporcionālas šajā slānī esošo bloķējumu skaitam.

`SERIALIZABLE` ar punktlasīšanas atslēgas `Mutation::Lock` un tablo līmeņa `SYS_SSI_EPOCH` versijas rindas pārbaudi uz apstiprināšanas brīdī atmet konkurentu rakstīšanas novirzi un atgriež `40001`. Lasīšanas kopas bloķējumi un ēras rindu pirmsrakstīšana abas nes `DoConstraintCheck`, lai TiKV 9 neatlaistu versijas konfliktu pārbaudi. Taisns `SqlTxn::scan*` izsaukums reģistrē ēru pēc intervāla priekšpus: bezsimbola vai kopīgas rūkas galvenās atslēgas un Mode A darbības jomas baitos nav atšķiramas, tāpēc vienlaicīgi reģistrētas bezdarbības jomas un kandidāt-darbības jomas divas ēras, lai Mode B skenēšana nezaudētu tablo līmeņa fantomu lasīšanu. Viena un tā paša tablo vai darbības jomas ēru lasa tikai reizi.

## Izmantošana

Šeit redzamie piemēri ieslēdz `mock` īpašību un tieši vadina procesa iekšpusē simulēto klastru:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Rakstīšana paliek lokālajā pārklājošajā slānī; uz TiKV nonāk tikai apstiprināšanas brīdī.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfeiss

### Rindu glabāšana

- `TableStore::new`: piesaistīt tablo aprakstu un galvenās atslēgas kolonnas, pārbaudīt fizisko tablo numuru un Mode A darbības jomu.
- `TableStore::row_key`, `row_range`: darbības jomas rindu atslēgas un intervāli.
- `TableStore::get`, `batch_get`, `scan`: lasīšana pēc kolonnu maskas, trūkstošajām kolonnām pievienots kataloga noklusējuma vērtība; `batch_get` vispirms pārbauda transakciju pārklājošo slāni, pārējās atslēgas apvieno vienā momentuzņēmuma gruplasīšanā, lai izmantotu `BatchPointGet` un `IndexLookUp` atgriešanai tablā.
- `TableStore::scan_index`: sekundārā indeksa skenēšana; `SERIALIZABLE` režīmā vienlaicīgi reģistrē tablo līmeņa teikuma versiju. Atslēgas intervāls `Included` / `Excluded` galus pārvērš pusatvārtās skenēšanas robežās.
- `TableStore::put_row`, `insert`, `update`, `delete`: rakstīšana un sekundāro indeksu apkope; `put_row` indeksus neuztur; `tier_policy` atsakoties no rakstīšanas atgriež `Error::ReadOnlyTier` (`25006`). `insert` galvenajām rindu atslēgām un neapjukušām `NULL` unikālā indeksa atslēgām pievieno `Assertion::NotExist`; dubulto ievietošanu atmet pirmsrakstīšana. Dzēšana un atjaunošana atjauc jau izlasītās neapstrādātās rindas garumu; dzēšana izkodē tikai atslēgu un teikumam nepieciešamās kolonnas. Pārklājoša indeksa dzēšana atslēgu konstruē tikai ar `IndexSpec::key_of`, tāpēc `INCLUDE` kolonnām nav jāiekļaujas dzēšanas projektē.
- `TableStore::prepare_backfill`: tiešsaistes indeksa izveidei ģenerē atjaucamu indeksa specifikāciju, kuru DDL atpakaļpilda rinda rindā.
- `encode_row`, `decode_row`: Row v2 kodēšana/atkodēšana; aploce atzīmēta, `decode_row` pēc TiKV specifikācijas pārrēķina CRC32 pret neapstrādāto aploci.

### Transakcijas

- `SqlTxn::begin_mock`, `begin_tikv`: transakciju izveide, `SqlTxnCfg` nosaka izolācijas līmeni, konkurences režīmu, `txn_source` un noilguma budžetu. `begin_mock` kompilēts tikai, ja ieslēgta `mock` īpašība; produkcijas būvējumā noklusējumā netiek iekļauts procesa iekšpusē simulēts klasters.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punktlasīšana vispirms pārbauda pārklājošo slāni, tad lasa TiKV momentuzņēmumu; `batch_get` tikai tos atslēgas, kas nenotrāvušas pārklājošajā slānī, sūst vienā grupas momentuzņēmuma lasīšanā; skenēšanas lapa lasa un apvieno lokālo rakstīšanu, lokāla dzēšana neļauj rezultātam būt mazākam par `limit`; cauruļvada atsvaidzināšanas pēc intervāla skenēšana atgriež nenoformu.
- `SqlTxn::lock_key_li`, `get_for_update`: bloķēšana pēc `LockStrength` un `LockWait`; `NoWait` atgriež `55P03`, `SkipLocked` izlaiž konflikta atslēgas.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: apakštransakciju rakstīšana un paziņojumu buferis; pamata dziļums nesaglabā pārklājošā slāņa atpakaļgriešanas žurnālu, `RELEASE` un `ROLLBACK TO` tieši izņem apakštransakciju žurnālu un apvieno ar vecāku slāni, neklono katru atslēgu atsevišķi.
- `SqlTxn::flush_chunk`: straumes datu ierakstīšana tiek iespējota tikai tad, ja nav pesimistisko bloķējumu un nav saglabāšanas punktu; pēc ierakstīšanas `ROLLBACK TO SAVEPOINT` tiek noraidīts.
- `SqlTxn::commit`, `rollback`: pirms apstiprināšanas tiek veikta SSI validācija, bet atcelšanas gadījumā visi bloķējumi tiek nekavējoties atbrīvoti. Reālajā TiKV ar `RcCheckTs` punkta nolasījumu kopu pie `start_ts` vienā reizē tiek konstatēti paralēli apstiprinājumi, vairs nepieprasot papildu PD laika zīmogus; emulators veic vaicājumus vietējā versiju tabulā.
- `SqlTxn::attach_schema_validator`: pievieno mezgla vietējā nomas apliecinājumu; ja noma ir derīga un versijas sakrīt, apstiprināšanas laikā tiek izlaista kataloga nolasīšana, bet, ja noma ir beigusies vai versijas nesakrīt, tiek atgriezts pie autoritatīvās kataloga žoga pārbaudes.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: dziļuma pēc saglabāšanas punkta tiek reģistrēts `UsageDelta` (rindu baiti, indeksu baiti, ierakstīto rindu skaits); `RELEASE` gadījumā dati tiek apvienoti, bet `ROLLBACK TO` gadījumā — atmesti, un tie tiek apkopoti tikai `COMMIT` operācijas `TxnOutcome.usage` laukā.

### Stāvoklis un kļūdas

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; pēc neveiksmes ir atļauta tikai atcelšana, kļūdas kods ir `25P02`.
- `Error::sqlstate`: `40001` — serializācijas neveiksme, `55P03` — bloķējums nav pieejams, `57014` — instrukcijas laiks ir beidzies, `25P04` — darījuma laiks ir beidzies, `25P03` — darījumā neaktivitātes laiks ir beidzies, `25006` — tikai lasāmā slāņošanas režīms, `0A000` — nav atbalstīts; ietvertās kataloga un indeksa kļūdas saglabā pašu SQLSTATE vērtības, kas atbilst `to_pg_diag().sqlstate`.
