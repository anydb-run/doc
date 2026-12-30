# anydb_store

Radlagring och transaktionsruttering i anydb.

Raddata kodas enligt TiKV Row Format v2 och förses med CRC32-kontrollsumma; `values` innehåller v2-lasten utan taggar (heltal kodas med minimal bredd i little-endian, flyttal med 8 bytes jämförbar kodning, text och vektorer som råa bytes), i linje med TiKV:s `write_v2_as_datum`. Kontrollsummebyten beräknas enligt `encode_for_checksum`-specifikationerna `i64_le`, `u64_le` och `u32_le(len) || raw`. Kontrollsumman beräknas om direkt från den råa lasten; delvis projektion av kolumner dekodar eller kopierar inte okommanderade kolumner. Vid läsning projiceras data enligt en kolumnmask, och saknade kolumner får automatiskt `ColumnMeta::default_val`, så `ADD COLUMN DEFAULT <konstant>` kräver ingen omskrivning av befintliga rader.

Mode A delade tabeller – varje läs-/skrivnyckel bär `_scope_id`, skanningsintervall kläms in i `[0x04 || scope, 0x04 || (scope + 1))`, så organisationer läser ej korsvis.

Transaktionsskiktet driver enhetligt de tre formerna pessimistisk, optimistisk och pipeline: enskild nyckels punktlock använder `WakeUpModeForceLock`, flernycklars batchlock använder `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` mappas till TiKV 9 delade lås, `FOR UPDATE` / `FOR NO KEY UPDATE` mappas till exklusiva lås, båda stödjer `NOWAIT` och `SKIP LOCKED`.

`READ COMMITTED` har som standard `RcCheckTs` aktiverat: konflikter hanteras med begränsade omtag inom `TimeoutBudget`; paginerad skanning påbörjas om helt när tidsstämpel uppdateras, vilket förhindrar att samma fråga ser olika snapshots över sidgränsen.

`SAVEPOINT` sparar i det lokala lagerskiktet, per djup, skrifter, `NOTIFY` och låsstyrka per nyckel; närman av subtransaktion frigör endast de radlås som tillkommit i det aktuella lagret; när lagret uppgraderar ett yttre delat lås till exklusivt, nedgraderas det till delat lås vid närman medan det yttre låset förblir orört. Lås att frigöra avdubblas i en hashmängd; närman-kostnaden är proportionell mot antalet lås i det aktuella lagret.

`SERIALIZABLE` verifierar genom punktlästa nycklars `Mutation::Lock` och tabelnivåns `SYS_SSI_EPOCH` versionsrad; vid commit avvisas konkurrenta skrivskevhet och `40001` returneras. Lås på lässett samt epochs-rads förskrivning bär båda `DoConstraintCheck`, för att undvika att TiKV 9 hoppar över versionskonfliktkontroll. Vid direkt anrop av `SqlTxn::scan*` registreras epoch per intervalprefix: osignerade eller gemensamma handtagsprimärnycklar och Mode A:s scope är bytevis oåtskilljbara, därför registreras både scope-fri och kandidat-scope-epoch samtidigt, för att undvika att Mode B-skan missar tabelnivåns fantomskrifter. Samma tabells eller scopes epoch läses enbart en gång.

## Användning

Följande exempel aktiverar `mock`-egenskapen och driver direkt ett in-process simulerat kluster:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skrifter stannar i det lokala lagerskiktet och når TiKV först vid commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Gränssnitt

### Radlagring

- `TableStore::new`: binder tabellbeskrivning och primärnyckelkolumner, validerar fysiskt tabellnummer och Mode A-scope.
- `TableStore::row_key`, `row_range`: radnyckel och intervall med scope.
- `TableStore::get`, `batch_get`, `scan`: läsning via kolumnmask, saknade kolumner fylls med katalogens standardvärden; `batch_get` söker först i transaktionens lagerskikt, återstående nycklar slåss samman till en snapshotbatchläsning för `BatchPointGet` och `IndexLookUp`-tillbaka-till-tabell.
- `TableStore::scan_index`: skanning av sekundära index; under `SERIALIZABLE` registreras samtidigt tabelnivåns predikatversion. Nyckelintervallet omvandlar `Included`/`Excluded`-ändar till halvöppna skanningsgränser.
- `TableStore::put_row`, `insert`, `update`, `delete`: skrivning och underhåll av sekundära index; `put_row` underhåller ej index; när `tier_policy` avvisar en skrivning returneras `Error::ReadOnlyTier` (`25006`). `insert` lägger till `Assertion::NotExist` för huvudradnyckel och icke-nedsänkta `NULL`-unikindexnycklar; dubbletter avvisas av förskrivning. Radering och uppdatering återanvänder den redan utlästa råa radlängden; radering dekodar endast nyckel och predikatkrävda kolumner; täckande indexradering bygger nyckel enbart med `IndexSpec::key_of`, så `INCLUDE`-kolumner behöva ej ingå i raderingsprojektion.
- `TableStore::prepare_backfill`: genererar återanvändbara indexspecificieringar för online indexskapande, för att DDL-backfill ska kunna återanvända rad för rad.
- `encode_row`, `decode_row`: Row v2 kodning/avkodning; last utan etiketter, `decode_row` beräknar CRC32 på nytt för rå last enligt TiKV-spec.

### Transaktioner

- `SqlTxn::begin_mock`, `begin_tikv`: skapar transaktion, `SqlTxnCfg` anger isolationsnivå, konkurrensläge, `txn_source` och timeoutbudget. `begin_mock` kompileras endast när `mock`-egenskapen är aktiverad; produktionsbyggen inkluderar som standard inget in-process simulerat kluster.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punktläsning söker först i lagerskiktet, sedan i TiKV-snapshot; `batch_get` skickar endast nycklar som ej träffat lagerskiktet till en bulk-snapshotläsning; skanning läser paginerat och slår samman lokala skrifter, lokal radering minskar ej resultatet under `limit`; intervallskanning efter pipeline-flush returneras som ej stödd.
- `SqlTxn::lock_key_li`, `get_for_update`: låser enligt `LockStrength` och `LockWait`; `NoWait` returnerar `55P03`, `SkipLocked` hoppar över konflikt nycklar.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: subtransaktionsskrifter och notisbuffertar; basdjupet loggar ej undo-journal för överlager; `RELEASE` och `ROLLBACK TO` flyttar direkt ut subtransaktionsloggen och sammanblandar med föräldralagret, utan att klona varje nyckel.
- `SqlTxn::flush_chunk`: Aktiverar pipeline-flushning endast när inget pessimistiskt lås och inga sparpunkter finns; efter flushning nekas `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: Utför SSI-validering före commit; vid rollback frigörs alla lås omedelbart. I verklig TiKV upptäcks samtidiga commits i ett svep med `RcCheckTs`-punksläs vid `start_ts`, utan ytterligare anrop av PD-tidsstämplar; simulatorn frågar den lokala versionstabellen.
- `SqlTxn::attach_schema_validator`: Kopplar in nodens lokala hyresbevis; om hyran är giltig och versionen stämmer överens, hoppas katalogläsning över vid commit. Om hyran har löpt ut eller versionen inte stämmer, faller man tillbaka på en auktoritativ katalogspärrekontroll.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Registrerar `UsageDelta` (radbyte, indexbyte, antal skrivna rader) baserat på sparpunkternas djup; `RELEASE` slås samman, `ROLLBACK TO` kasseras, och resultatet sammanfälls endast i `TxnOutcome.usage` vid `COMMIT`.

### Tillstånd och fel

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; efter misslyckande tillåts endast rollback, med felkoden `25P02`.
- `Error::sqlstate`: `40001` serialiseringsmisslyckande, `55P03` lås otillgängligt, `57014` satt timeout, `25P04` transaktionstidsöverskridning, `25P03` inaktivitetstidsöverskridning inom transaktion, `25006` skrivskyddat lager, `0A000` ej stött; inkapslade katalog- och indexfel använder sina egna SQLSTATE-värden, vilka överensstämmer med `to_pg_diag().sqlstate`.
