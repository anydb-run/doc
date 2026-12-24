# anydb_store

De rijopslag en transactierouting van anydb.

Rijdata wordt gecodeerd in TiKV Row Format v2 met een CRC32-controlesom; `values` bevat de ongelabelde v2-payload (integer in minimale breedte little-endian, floating point in 8-byte vergelijkbare codering, tekst en vectoren als rauwe bytes), in lijn met TiKV `write_v2_as_datum`; de controlebytes worden berekend volgens de `i64_le`, `u64_le`, `u32_le(len) || raw`-specificatie van `encode_for_checksum`. De controlesom wordt direct herberekend op het ruwe payload-slice; een gedeeltelijke kolomprojectie decodeert of kopieert niet de niet-gevraagde kolommen. Bij het lezen wordt geprojecteerd volgens een kolommasker; ontbrekende kolommen nemen automatisch `ColumnMeta::default_val`, zodat `ADD COLUMN DEFAULT <constante>` geen herschrijving van bestaande rijen vereist.

Elk lees-/schrijfsleutel in de gedeelde tabellen van Mode A bevat een `_scope_id`; de scantussen is afgesneden binnen `[0x04 || scope, 0x04 || (scope + 1))`, zodat er geen kruislezen tussen organisaties kan optreden.

Het transactieniveau stuurt de pessimistische, optimistische en pipelinevorm uniform aan: voor een puntlock op één sleutel wordt `WakeUpModeForceLock` gebruikt, voor een batchlock op meerdere sleutels `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` worden afgebeeld op TiKV 9 gedeelde locks, `FOR UPDATE` / `FOR NO KEY UPDATE` op exclusieve locks, beide met ondersteuning voor `NOWAIT` en `SKIP LOCKED`.

`READ COMMITTED` schakelt `RcCheckTs` standaard in: conflicten worden binnen `TimeoutBudget` met beperkte herhaling opgelost; een gepagineerde scan opent de volledige scan opnieuw bij het verversen van het tijdstempel, zodat dezelfde instructie over pagina's heen niet verschillende snapshots ziet.

`SAVEPOINT` bewaart in de lokale overlay per diepteniveau schrijfoperaties, `NOTIFY`-items en de locksterkte per sleutel; het rollen van een subtransactie vrijt alleen de op deze laag nieuw toegevoegde rijlocks. Wanneer de huidige laag een buitenstaande gedeelde lock upgradet naar een exclusieve lock, daalt het rollen terug naar een gedeelde lock; de buitenstaande lock blijft ongewijzigd. Te vrijgeven locks worden gedupliceerd via een hashverzameling; de rollenkosten zijn evenredig met het aantal locks op deze laag.

`SERIALIZABLE` gebruikt `Mutation::Lock` op gelezen sleutels en validatie van de tabelniveau-`SYS_SSI_EPOCH`-versierij; bij het commiten worden gelijktijdige schrijf-skewtransacties geweigerd en wordt `40001` teruggegeven. Zowel read-set-locks als de voorafschrijving van epoch-rijen dragen `DoConstraintCheck`, zodat TiKV 9 versieconflictcontroles niet overslaat. Bij rechtstreeks aanroepen van `SqlTxn::scan*` wordt de epoch geregistreerd per interval-prefix: ongetekende of openbare handle-primair keys en Mode A-scopes zijn op bytes-niveau niet van elkaar te onderscheiden, dus wordt zowel de scope-loze als de kandidaat-scope-epoch geregistreerd, zodat een Mode B-scan geen tabelniveau-phantoomlezen mist. De epoch van dezelfde tabel of scope wordt slechts één keer gelezen.

## Gebruik

De volgende voorbeelden schakelen de `mock`-feature in en besturen direct een in-proces gesimuleerde cluster:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Schrijfoperaties blijven in de lokale overlay en worden pas bij het commiten naar TiKV verstuurd.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interface

### Rijopslag

- `TableStore::new`: koppelt de tabelembeschrijving en primair-sleutelskolommen, valideert het fysieke tabellennummer en de Mode A-scope.
- `TableStore::row_key`, `row_range`: scope-gebonden rij-sleutels en intervallen.
- `TableStore::get`, `batch_get`, `scan`: leest volgens een kolommasker, ontbrekende kolommen worden aangevuld met de catalogus-standaardwaarden; `batch_get` raadpleegt eerst de transactie-overlay, overige sleutels worden samengevoegd tot één snapshot-batch-read voor gebruik door `BatchPointGet` en `IndexLookUp` teruggeslagen op de tabel.
- `TableStore::scan_index`: scant de secundaire index; onder `SERIALIZABLE` wordt tegelijk de tabelniveau-predicaatversie geregistreerd. Sleutelenintervallen vertalen `Included` / `Excluded`-eindpunten naar half-open scantgrenzen.
- `TableStore::put_row`, `insert`, `update`, `delete`: schrijfoperaties en onderhoud van de secundaire index; `put_row` onderhoudt de index niet; wanneer `tier_policy` schrijfoperaties weigert wordt `Error::ReadOnlyTier` (`25006`) teruggegeven. `insert` voegt `Assertion::NotExist` toe voor de primair rij-sleutel en niet-gedegradeerde `NULL`-unieke-indexsleutels; duplicaat invoeren wordt door de voorafschrijving geweigerd. Verwijderen en bijwerken hergebruiken de al gelezen rauwe rijlengte; verwijderen decodeert alleen de sleutel en de kolommen vereist door de predicaat; verwijdering in een dekindex gebruikt uitsluitend `IndexSpec::key_of` om de sleutel te construeren, zodat `INCLUDE`-kolommen niet in de verwijderingsprojectie hoeven te komen.
- `TableStore::prepare_backfill`: genereert een herbruikbare indexspecificatie voor online indexeren, ter hergebruik per rij in de DDL-backfill.
- `encode_row`, `decode_row`: codering en decoding van Row v2; de payload is ongelabeld, `decode_row` herkent CRC32 over de rauwe payload volgens de TiKV-specificatie.

### Transacties

- `SqlTxn::begin_mock`, `begin_tikv`: aanmaken van een transactie, waarbij `SqlTxnCfg` het isolatieniveau, concurrentiemodus, `txn_source` en time-out-budget bepaalt. `begin_mock` wordt alleen gecompileerd wanneer de `mock`-feature is ingeschakeld; productiebuilds nemen standaard geen in-proces gesimuleerde cluster op.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: puntlezen raadpleegt eerst de overlay, daarna de TiKV-snapshot; `batch_get` stuurt alleen sleutels die de overlay niet raakten naar één batch snapshot-read; scan leest per pagina en voegt lokale schrijfoperaties samen, lokaal verwijderen zorgt er niet voor dat het resultaat minder dan `limit` is; een bereikscan na pipeline-flush geeft 'niet ondersteund' terug.
- `SqlTxn::lock_key_li`, `get_for_update`: lockt volgens `LockStrength` en `LockWait`; `NoWait` geeft `55P03` terug, `SkipLocked` slaat conflictuele sleutels over.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: subtransactie-schrijfoperaties en notificatiebuffers; het basdiepteniveau registreert geen ongedaan-maaklog voor overlagniveaus daarboven; `RELEASE` en `ROLLBACK TO` verwijderen de subtransactie-log rechtstreeks en voegen hem toe aan het ouderniveau, zonder per sleutel te klonen.
- `SqlTxn::flush_chunk`: pipeline-flush wordt alleen ingeschakeld wanneer er geen pessimistische vergrendelingen en geen savepoints aanwezig zijn; na het flushen wordt `ROLLBACK TO SAVEPOINT` geweigerd.
- `SqlTxn::commit`, `rollback`: vóór het committen wordt een SSI-controle uitgevoerd; bij een rollback worden alle vergrendelingen onmiddellijk vrijgegeven. Een echte TiKV gebruikt een point-read-set van `RcCheckTs` op `start_ts` om gelijktijdige commits in één keer te ontdekken, zonder extra PD-tijdstempels aan te vragen; de simulator bevraagt de lokale versietabel.
- `SqlTxn::attach_schema_validator`: koppelt het lokale leasebewijs van de node; als de lease geldig is en de versies overeenkomen, wordt bij het committen het lezen van de catalogus overgeslagen. Is de lease verlopen of komen de versies niet overeen, dan wordt teruggevallen op een controle van de gezaghebbende catalogusbarrière.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: `UsageDelta` (aantal bytes van rijen, indexbytes en het aantal geschreven rijen) wordt geregistreerd op basis van de savepoint-diepte; `RELEASE` voegt dit samen, `ROLLBACK TO` verwijdert het, en het wordt alleen samengevoegd in `TxnOutcome.usage` van `COMMIT`.

### Status en fouten

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; na een fout is alleen een rollback toegestaan, met foutcode `25P02`.
- `Error::sqlstate`: `40001` serialisatiefout, `55P03` vergrendeling niet beschikbaar, `57014` instructietime-out, `25P04` transactietime-out, `25P03` inactiviteitstijd-out binnen transactie, `25006` read-only-laag, `0A000` niet ondersteund; ingepakte catalogus- en indexfouten behouden hun eigen SQLSTATE en komen overeen met `to_pg_diag().sqlstate`.
