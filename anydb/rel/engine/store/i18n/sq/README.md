# anydb_store

Depozitimi i rreshtave dhe rrugëzimi i tranzaksioneve për anydb.

Të dhënat e rreshtave kodohen sipas TiKV Row Format v2 dhe shoqërohen me verifikim CRC32; brenda `values` është mbashtja v2 pa etiketa (numrat e plotë me gjerësi minimale little-endian, numrat me presje vizore me kodim të krahasueshëm 8-bajtësh, teksti dhe vektorët si bajte të papërpunuara), të përputhura me TiKV `write_v2_as_datum`, ndërsa bajtet e verifikimit llogariten sipas specifikimit të `encode_for_checksum` me `i64_le`, `u64_le`, `u32_le(len) || raw`. Verifikimi rrillogaritet drejtpërdrejt mbi copën e mbashtjes së papërpunuar; projeksioni i pjesshëm i shtyllave nuk e dekodon e as nuk kopjon shtyllat e pa-kërkuara. Gjatë leximit bëhet projeksion sipas maskës së shtyllave; shtyllat e munguara marrin automatikisht `ColumnMeta::default_val`, prandaj `ADD COLUMN DEFAULT <konstante>` nuk kërkon rishkrim të rreshtave ekzistues.

Çdo kyç lexo-shkrimi në tabelat e përbashkëta të Mode A-s mban `_scope_id`; intervali i skanimit kufizohet brenda `[0x04 || scope, 0x04 || (scope + 1))`, ndaj organizatat nuk lexojnë të dhëna të njëra-tjetrës.

Shtresa e transaksioneve drejton në mënyrë të unifikuar tri forma: pesimiste, optimiste dhe me linjë prodhimi; kyçja pikësore me një kyç përdor `WakeUpModeForceLock`, kyçja me grup kyçesh përdor `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` pasqyrohen si kyçje të përbashkëta TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` si kyçje ekskluzive; të dyja mbështesin `NOWAIT` dhe `SKIP LOCKED`.

`READ COMMITED` aktivon si parazgjedhje `RcCheckTs`: konfliktet ripërpjaten me ripërpjetje të kufizuara brenda `TimeoutBudget`; skanimi me faqeza, kur stempra kohore përditësohet, rihap tërë skanimin, duke parë që e njëjta deklaracioni të mos shohë snapshot-e të ndryshme ndër faqeza.

`SAVEPOINT` ruajnë shkrimet, `NOTIFY`-n dhe forcën e kyçjes për çdo kyç sipas thellësisë në shtresën vendore të mbivendosur; anulimi i një nëntransaksioni çliron vetëm kyçjet e rreshtave të shtuara në këtë shtresë; kur kjo shtresë përlartëson një kyçje të përbashkët nga shtresa e jashtme në ekskluzive, anulimi e kthen sërish në kyçje të përbashkët, ndërsa kyçja e jashtme mbetet e pandryshuar. Kyçjet që duhen çliruar dezhgjojnë nëpërmjet një bashkësie hash; kostoja e anulimit është proporcionale me numrin e kyçjeve në këtë shtresë.

`SERIALIZABLE` përdor `Mutation::Lock` të kyçeve me lexim pikësor dhe verifikimin e rreshtit të versionit `SYS_SSI_EPOCH` në nivel tabele, për të refuzuar devijimet e shkrimeve konkurrente gjatë dorëzimit dhe të kthente `40001`. Si kyçja e bashkësisë së leximeve, ashtu edhe parashkrimi i rreshtave të epokës mbartin `DoConstraintCheck`, për të shmangur që TiKV 9 të anashkalojë kontrollin e konflikteve të versioneve. Kur thirret drejtpërdrejt `SqlTxn::scan*`, epokat regjistrohen sipas parashtesës së intervalit: kyçet kryesore pa shenjues ose me dorëzues publik nuk dallohen në nivel byte nga domenet e Mode A-s, ndaj regjistrohen njëkohësisht dy epoka — pa domen dhe me domen kandidat — për të shmangur që skanimi i Mode B-s të lërë jashtë leximet iluzore në nivel tabele. Epoka e së njëjtës tabele ose domeni lexohet vetëm një herë.

## Përdorimi

Shembujt e mëposhtëm aktivizojnë veçorinë `mock` dhe drejtojnë drejtpërdrejt një klaster të simuluar brenda procesit:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Shkrimet mbeten në shtresën vendore të mbivendosur; hyjnë në TiKV vetëm gjatë dorëzimit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfaçi

### Ruajtja e rreshtave

- `TableStore::new`: lidh përshkrimin e tabelës me kolonat e kyçit kryesor; verifikon numrin fizik të tabelës dhe domenin e Mode A-s.
- `TableStore::row_key`, `row_range`: kyçi dhe intervali i rreshtave me domen.
- `TableStore::get`, `batch_get`, `scan`: lexim sipas maskës së kolonave, kolonat e munguara mbushen me vlerat parazgjedhje të katalogut; `batch_get` fillaz kontrollon shtresën e mbivendosur të transaksionit, kyçet e tjera bashkohen në një lexim të vetëm batch të snapshot-it, për t'u përdorur nga `BatchPointGet` dhe `IndexLookUp` për kthimin te tabela.
- `TableStore::scan_index`: skanimi i indekseve të dytë; nën `SERIALIZABLE` regjistron njëkohësisht versionin e predikatit në nivel të tabelës. Intervali i kyçeve konverton pufat `Included` / `Excluded` në kufijtë gjysmëhapur të skanimit.
- `TableStore::put_row`, `insert`, `update`, `delete`: shkrimi dhe mirëmbajtja e indekseve të dytë; `put_row` nuk mirëmban indeksin; kur `tier_policy` e refuzon shkrimin kthen `Error::ReadOnlyTier` (`25006`). `insert` shton `Assertion::NotExist` për kyçin kryesor të rreshtit dhe për kyçet e indekseve të vetëjme me `NULL` jo-degradim, inserimet e dubluara refuzohen nga shkrimi paraprak. Fshesja dhe përditësimi ripërdorin gjatësinë e rreshtit origjinal të lexuar më parë; fshesja dekodohet vetëm kyçi dhe kolonat e predikatit; fshesja e indeksit të përfshirë përdor vetëm `IndexSpec::key_of` për të ndërtuar kyçin, prandaj kolonat `INCLUDE` nuk duhet të hyjnë në projekimin e fshesjes.
- `TableStore::prepare_backfill`: gjen specifikime të ripërdorshme të indekseve për ndërtimin online, për t'u përdorur nga backfill-i i DDL rresht pas rreshti.
- `encode_row`, `decode_row`: enkodim/dekodim Row v2; ngarkesa pa etiketa, `decode_row` rikalkon CRC32 mbi ngarkesën e papërpunuar sipas specifikimit të TiKV.

### Tranzaksionet

- `SqlTxn::begin_mock`, `begin_tikv`: krijojnë tranzaksionin, `SqlTxnCfg` specifikon nivelin e izolimit, modelin e konkurrencës, `txn_source` dhe buxhetin e kohës. `begin_mock` kompilohet vetëm kur veçoria `mock` është e aktivizuar; ndërtimet e prodhimit si parazgjedhje nuk përfshijnë cluster-in simulues në proces.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: leximi pikor fillaz kontrollon shtresën e mbivendosur, pastaj lexon snapshot-in e TiKV-së; `batch_get` dërgon vetëm kyçet e pa-goditura në shtresën e mbivendosur në një lexim të vetëm batch të snapshot-it; skanimi lexon me faqeza dhe bashkon shkruarjet lokale, fshesjet lokale nuk e ulin rezultatin nën `limit`; skanimi me interval pas dërgimit me pipeline kthehet si i pakuvender.
- `SqlTxn::lock_key_li`, `get_for_update`: vendos blloka sipas `LockStrength` dhe `LockWait`; `NoWait` kthen `55P03`, `SkipLocked` kalon mbi kyçet me konflikt.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: shkruarjet dhe buferi i njoftimeve për nën-transaksione; thellësia bazë nuk regjistron jurnalin e anullimit për shtresat e larta të mbivendosura, `RELEASE` dhe `ROLLBACK TO` hiqin direkt nga jurnali i nën-transaksionit dhe bashkohen me shtresën prind, pa klonuar çdo kyç individualisht.
- `SqlTxn::flush_chunk`: Aktivon shkrimin në rrjedhë vetëm kur nuk ka kyçje pesimiste dhe as pikë ruajtjeje; pas shkrimit, refuzon `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Përpara komitit kryen verifikimin SSI; rrugëtimi çlirojnë menjëherë të gjitha kyçjet. TiKV-ja reale përdor `RcCheckTs` në `start_ts` për të zbuluar njëherësh komitet konkurrentë nga bashkësia e leximeve, pa kërkuar vulë kohore shtesë nga PD-ja; simulatori kërkon në tabelën lokale të versioneve.
- `SqlTxn::attach_schema_validator`: Lidh dëshminë lokale të qirasë së nyjës; kur qiraja është e vlefshme dhe versioni përputhet, komiti anashkalon leximin e katalogut; kur skadon ose versioni nuk përputhet, kthehet te kontrolli autoritar i gardit të katalogut.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Regjistrojnë `UsageDelta` sipas thellësisë së pikës së ruajtur (bajtë të rreshtave, bajtë të indekseve, numri i rreshtave të shkruar); `RELEASE` i bashkon, `ROLLBACK TO` i hedh poshtë, dhe ato përmblidhen vetëm në `TxnOutcome.usage` të `COMMIT`.

### Gjendja dhe gabimet

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; pas dështimit lejohet vetëm rrugëtimi, me kodin e gabimit `25P02`.
- `Error::sqlstate`: `40001` dështim serializimi, `55P03` kyçja nuk është e disponueshme, `57014` skadimi i kohës së porosisë, `25P04` skadimi i kohës së transaksionit, `25P03` skadimi i kohës së pushimit brenda transaksionit, `25006` shtresa vetëm-lexim, `0A000` nuk mbështetet; gabimet e paketuara të katalogut dhe indekseve ruajnë SQLSTATE-n e tyre dhe përputhen me `to_pg_diag().sqlstate`.
