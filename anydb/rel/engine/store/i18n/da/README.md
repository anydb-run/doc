# anydb_store

anydbs rækkeopbevaring og transaktionsruting.

Raderedekoderes efter TiKV Row Format v2 med CRC32-tjeksum; `values` indeholder en uetiketteret v2-payload (heltal i mindst mulig bredde little-endian, flydende tal i 8 bytes med sammenlignbar kodning, tekst og vektorer som rå bytes) i overensstemmelse med TiKVs `write_v2_as_datum`, hvor tjeksumbytes beregnes efter `encode_for_checksum`-specifikationen for `i64_le`, `u64_le`, `u32_le(len) || raw`. Tjeksummen recalculeres direkte på den rå payload-slicing; partial kolonneprojektering dekodere eller kopiere ikke anmodede kolonner. Ved læsning projiceres efter kolonne-maskering, og manglende kolonner henter automatisk `ColumnMeta::default_val`, hvorfor `ADD COLUMN DEFAULT <konstant>` ikke kræver genoptælling af eksisterende rækker.

Hver læs-/skrive-nøgle i Mode A-delingstabeller bærer `_scope_id`, og scan-intervallerne er clamped til `[0x04 || scope, 0x04 || (scope + 1))`, så organiseringer ikke krydslæser.

Transaktionslaget driver entydigt tre former: pessimistisk, optimistisk og pipeline: enkelt-nøglepunktlåse bruger `WakeUpModeForceLock`, flernøglebatchlåse bruger `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` kortlægges til TiKV 9 delte låse, `FOR UPDATE` / `FOR NO KEY UPDATE` kortlægges til eksklusive låse, begge med støtte for `NOWAIT` og `SKIP LOCKED`.

`READ COMMITTED` aktiverer som standard `RcCheckTs`: konflikter reteres begrænset inden for `TimeoutBudget`; paginerede scans genåbner hele scannen ved tidspunktsskift, så samme udsagn ikke ser forskellige snapshots på tværs af sider.

`SAVEPOINT` gemmer skrivelige, `NOTIFY` og låsestyrke per nøgle i det lokale overlay-lag efter dybde; rulle tilbage af en undertransaktion frigiver kun nylig tilføjede rullåse i dette lag; når laget opgraderer en ydre delt lås til en eksklusiv lås, nedgraderer rollback til delt lås, og den ydre lås forbliver uændret. Låse til frigivelse dedupliceres via en hashtabel, og rollback-omkostningen er proportional med antallet af låse i laget.

`SERIALIZABLE` validerer via `Mutation::Lock` på punktlæsnøgler og tabel-niveau `SYS_SSI_EPOCH` versionsrækker; ved commit afvises konkurrente skrive-skævhed og returneres `40001`. Låse på læsésæt og præskrivering af epoch-rækker bærer begge `DoConstraintCheck`, for at undgå at TiKV 9 springer versionskonflikt-check over. Ved direkte kald af `SqlTxn::scan*` registreres epoch efter intervalpræfiks: usignede eller fælles-håndtag-nøgleprimærnøgler og Mode A-områder er bytevis uadskillelige, derfor registreres både uden-område og kandidat-område epochs samtidigt, så Mode B-scans ikke overser tabel-niveau fiktive læsninger. Epoch for samme tabel eller område læses kun én gang.

## Brug

Følgende eksempler aktiverer `mock`-trækket og driver en in-process simuleret cluster direkte:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skrivninger forbliver i det lokale overlay-lag; de når TiKV først ved commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interface

### Rålagring

- `TableStore::new`: binder tabelbeskrivelse og primærnøglekolonner, validerer fysisk tabelnummer og Mode A-område.
- `TableStore::row_key`, `row_range`: områdebaserede rækkenøgler og intervaller.
- `TableStore::get`, `batch_get`, `scan`: læser efter kolonnemaskering, manglende kolonner udfyldes med katalogstandardværdier; `batch_get` tjær først transaktions-overlaylaget, øvrige nøgler samles i ét snapshots-batchlæs, brugt af `BatchPointGet` og `IndexLookUp` til back-to-table.
- `TableStore::scan_index`: scanner sekundære indekser; under `SERIALIZABLE` registreres samtidig tabel-niveau predikatversioner. Nøgleintervaller konverterer `Included`/`Excluded` endepunkter til halvåbne scan-grænser.
- `TableStore::put_row`, `insert`, `update`, `delete`: skrivning og vedligeholdelse af sekundære indekser; `put_row` vedligeholder ikke indekser; når `tier_policy` afviser skrivning returneres `Error::ReadOnlyTier` (`25006`). `insert` vedhænger `Assertion::NotExist` for primærnøglen og ikke-nedgrædede `NULL` unike indekknøgler; duplikeret indsættelse afvises ved præskrivering. Sletning og opdatering genbruger den allerede læste rå række-længde, sletning dekodere kun nøglen og kolonner nødvendige for predikatet; sletning i dækkende indeks bruger kun `IndexSpec::key_of` til at konstruere nøglen, så `INCLUDE`-kolonner ikke skal ind i sletningsprojekteringen.
- `TableStore::prepare_backfill`: genererer genanvendelige indekspecificer til online indeksoprettelse, tilgængelige for DDL-backfill rækker for rækker.
- `encode_row`, `decode_row`: Row v2 kodning/dekodning; payload er uetiketteret, `decode_row` recalculerer CRC32 på rå payload efter TiKV-specifikationen.

### Transaktioner

- `SqlTxn::begin_mock`, `begin_tikv`: opretter transaktion, `SqlTxnCfg` angiver isolationsniveau, koncurrensemode, `txn_source` og timeout-budget. `begin_mock` kompileres kun når `mock`-trækket er aktiveret; produktionsbuilds inkluderer som standard ikke in-process simuleret cluster.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punktlæsning tjærer først overlaylaget, derefter TiKV-snapshot; `batch_get` sender kun nøgler der ikke ramte overlaylaget i ét batch-snapshotlæsning; scan paginerer og slår lokale skrivelige sammen, lokal sletning reducerer ikke resultatet under `limit`; intervalscan efter pipeline-flush returneres som understøttet ikke.
- `SqlTxn::lock_key_li`, `get_for_update`: låser efter `LockStrength` og `LockWait`; `NoWait` returnerer `55P03`, `SkipLocked` springer over konfliktnøgler.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: undertransaktionskrivelige og notifikationsbuffert; basisdybden loggere ikke undo-log for overliggende overlaylag, `RELEASE` og `ROLLBACK TO` fjerner undertransaktionslog direkte og slår den sammen med forældrelaget uden at klone per nøgle.
- `SqlTxn::flush_chunk`: Aktiverer pipeline-flushing kun, når der ikke anvendes pessimistiske låse og der ikke findes savepoints; efter flushing afvises `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Udfører SSI-validering før commit; rollback frigiver straks alle låse. I et reelt TiKV opdages samtidige commits på én gang ved hjælp af `RcCheckTs`-punktets læsningssæt på `start_ts`, uden yderligere anmodning om et PD-tidsstempel; simulatoren forespørger den lokale versionstabel.
- `SqlTxn::attach_schema_validator`: Knytter et lokalt lejebevis til noden; når lejet er gyldigt og versionen stemmer, springes kataloglæsningen over ved commit. Hvis lejet er udløbet eller versionen ikke stemmer, tilbagefalder til en autoritativ kataloggrænsekontrol.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Registrerer `UsageDelta` (rækker i bytes, indeks i bytes, skrevne rækker) baseret på savepoint-dybde; `RELEASE` slås sammen, `ROLLBACK TO` kasseres, og værdierne foldes kun sammen i `TxnOutcome.usage` ved `COMMIT`.

### Tilstande og fejl

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; efter en fejl tillades kun rollback, fejlkode `25P02`.
- `Error::sqlstate`: `40001` serialiseringsfejl, `55P03` låse utilgængelige, `57014` sætningsgrænsetid overskredet, `25P04` transaktionsgrænsetid overskredet, `25P03` inaktivitetsgrænsetid i transaktion overskredet, `25006` read-only-lag, `0A000` ikke understøttet; indpakkede katalog- og indeksfejl beholder deres egen SQLSTATE og er i overensstemmelse med `to_pg_diag().sqlstate`.
