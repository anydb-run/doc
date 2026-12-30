# anydb_store

Radlagring og transaksjonsruting i anydb.

Raddata blir kodet etter TiKV Row Format v2 med CRC32-kontroll. `values` inneheld v2-lastelast utan taggar (heltal lagd med minimal breidd i little-endian, flyttal med 8-byte komparerbarkoding, tekst og vektorar som rått byteinnhald), i samsvar med TiKV si `write_v2_as_datum`. Kontrollbytea blir rekna ut etter `encode_for_checksum`-spesifikasjonen: `i64_le`, `u64_le`, `u32_le(len) || raw`. Kontrollen blir rekna på nytt direkte frå den rå lastelastskjearinga, og delvis kolonneprojeksjon dekodar eller kopierer ikkje uønskte kolonnar. Ved lesing blir dataa projiserte etter kolonemaska, og manglande kolonnar får automatisk `ColumnMeta::default_val`, slik at `ADD COLUMN DEFAULT <konstant>` ikkje treng overskrive eksisterande rader.

Kvar lesing- og skrivenøkkel i delte tabellar i Mode A får ein `_scope_id`. Skanintervallet blir avgrensa til `[0x04 || scope, 0x04 || (scope + 1))`, slik at organisasjonar ikkje les data frå kvarandre.

Transaksjonslaget driv uniformt tre modusar: pessimistisk, optimistisk og pipeline. Låsing av éin nøkkel brukar `WakeUpModeForceLock`, medan batchlåsing av fleire nøklar brukar `WakeUpModeNormal`. `FOR SHARE` / `FOR KEY SHARE` blir mappa til TiKV 9-delte låsar, medan `FOR UPDATE` / `FOR NO KEY UPDATE` blir mappa til eksklusive låsar. Begge støttar `NOWAIT` og `SKIP LOCKED`.

`READ COMMITTED` slår som standard på `RcCheckTs`: konflikter blir prøvde på nytt avgrensa innanfor `TimeoutBudget`. Sideinnlastingskanning startar heile skanninga på nytt ved oppdatering av tidsstempel, slik at same setning ikkje ser ulike snapshot over sideskift.

`SAVEPOINT` lagrar skriveoperasjonar, `NOTIFY` og låsestyrken til kvar nøkkel i det lokale overlagret etter djupn. Ved tilbakeføring av ein deltransaksjon blir berre radlåsar som vart lagde til i dette laget, sleppte. Når dette laget oppgraderer ein delt lås frå eit ytre lag til ein eksklusiv lås, blir låsa ved tilbakeføring nedgradert til delt lås, medan det ytre låset uendra. Låsar som skal sleppast blir dedupliserte med ei hasjmengd, og kostnaden for tilbakeføring er proporsjonal med talet på låsar i laget.

`SERIALIZABLE` verifiserer ved hjelp av `Mutation::Lock` på nøkkelhenta og versjonsraden `SYS_SSI_EPOCH` på tabellnivå, og avviser samtidige skriveavvik ved innsending og returnerer `40001`. Både låsinga av lesesettet og førehandskrivinga av epokeraden har `DoConstraintCheck`, slik at TiKV 9 ikkje hoppar over kontrollar for versjonskonfliktar. Ved direktekall til `SqlTxn::scan*` blir epoken registrert ut frå prefiksen til intervallet: udekorerte eller offentlege handtaks-høveynklar kan ikkje skiljast frå Mode A-scope på byteplan, så både epoken utan scope og den med kandidat-scope blir registrerte, for å hindre at skanningar i Mode B overser tabellnivå-fantomlesing. Epoken blir berre lese éin gong per tabell eller scope.

## Bruk

Følgjande døme slår på `mock`-funksjonaliteten og driv direkte ein simulert klaster i prosessen:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skriveoperasjonar blir verande i det lokale overlagret og går først inn i TiKV ved innsending.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Grensesnitt

### Radlagring

- `TableStore::new`: Binder tabellskildringa og høveynkelkolonnane, og kontrollerer det fysiske tabellnummeret og Mode A-scoopen.
- `TableStore::row_key`, `row_range`: Radnøklar og intervall med scope.
- `TableStore::get`, `batch_get`, `scan`: Lesing etter kolonemaska, med manglande kolonnar fylte med standardverdiane frå katalogen. `batch_get` slår først opp i transaksjonsoverlagret, og resten av nøklane blir slått saman til éin batchlesing frå snapshotet, tilgjengeleg for `BatchPointGet` og `IndexLookUp` ved henting frå tabellen.
- `TableStore::scan_index`: Skann sekundærindeksar. Under `SERIALIZABLE` blir tabellnivå-predikatversjonen òg registrert. Nøkkelintervallet konverterer `Included` / `Excluded`-endepunkt til halvopne skanningsgrenser.
- `TableStore::put_row`, `insert`, `update`, `delete`: Skrivoperasjonar og vedlikehald av sekundærindeksar. `put_row` vedlikeheld ikkje indeksar. Når `tier_policy` avvise skriveoperasjonen, blir `Error::ReadOnlyTier` (`25006`) returnert. `insert` legg til `Assertion::NotExist` for høveynkelnøkkelen og unike indeksnøklar som ikkje er nedgraderte `NULL`. Dupliserte innsetjingar blir avviste under førehandskriving. Sletting og oppdatering gjenbrukar lengda på den opphavlege rada som er lese. Sletting dekodar berre nøkkelen og predikatakolonnane som trengst. Ved sletting i dekkjande indeksar blir nøkkelen berre konstruert med `IndexSpec::key_of`, slik at `INCLUDE`-kolonnar ikkje treng gå inn i slettingsprojeksjonen.
- `TableStore::prepare_backfill`: Genererer gjenbruklege indeksspesifikasjonar for online indeksbygging, slik at DDL-backfilling kan gjenbruke dei rad for rad.
- `encode_row`, `decode_row`: Kod og dekod for Row v2. Lastelasta blir frita for taggar, og `decode_row` reknar CRC32 på nytt frå den rå lastelasta i samsvar med TiKV-spesifikasjonen.

### Transaksjonar

- `SqlTxn::begin_mock`, `begin_tikv`: Oppretter ein transaksjon. `SqlTxnCfg` spesifiserer isolasjonsnivå, samtidighetsmodus, `txn_source` og tidsbudsjett. `begin_mock` blir berre kompilert når `mock`-funksjonaliteten er slått på. Produksjonsbygg inkluderer som standard ikkje ein prosessintern simulert klaster.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: Nøkkelhenting slår først opp i overlagret og les deretter TiKV-snapshotet. `batch_get` sender berre nøklar som ikkje finst i overlagret, til éin batchvis snapshotlesing. Skanning les sidevis og slår saman lokale skriv. Lokale slettingar kan ikkje redusere resultatet under `limit`. Skanning over intervall etter at pipeline-skrivinga er flushta, returnerer ikkje støtta.
- `SqlTxn::lock_key_li`, `get_for_update`: Låsing med `LockStrength` og `LockWait`. `NoWait` returnerer `55P03`, medan `SkipLocked` hoppa over konfliktande nøklar.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: Bufre skriveoperasjonar og meldingar for deltransaksjonar. Djupn på grunnlaget lagrar ikkje avvisingslogg frå overordna lag. `RELEASE` og `ROLLBACK TO` tek deltransaksjonsloggen direkte ut og slår han saman med overordna lag, utan å klone data for kvar nøkkel.
- `SqlTxn::flush_chunk`: Aktiverer pipeline-skriving berre når det ikkje finst pessimistisk låsing og ikkje noko lagringspunkt; etter skrivinga blir `ROLLBACK TO SAVEPOINT` avvist.
- `SqlTxn::commit` og `rollback`: Utfører SSI-kontroll før commit, og rollback frigjer alle låsar med ein gong. Ekte TiKV brukar punktlesesettet `RcCheckTs` på `start_ts` til å oppdage samtidige commitar i eitt slag, og ber ikkje om ekstra PD-tidsstempel; simulatoren slår opp i lokale versjonstabellar.
- `SqlTxn::attach_schema_validator`: Festar eit nodelokalt leigebevis; når leiga er gyldig og versjonen samsvarar, hoppar commit over kataloglesing, medan han ved utløp eller versjonsavvik fell tilbake til den autoritative kataloggjerde-kontrollen.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Registrerer `UsageDelta` (radbyte, indeksbyte, tal skrivne rader) etter lagringspunktdjupn; `RELEASE` slår saman, `ROLLBACK TO` kastar, og berre i `TxnOutcome.usage` for `COMMIT` blir det folda saman.

### Status og feil

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; etter feil er berre rollback tillaten, feilkode `25P02`.
- `Error::sqlstate`: `40001` serialiseringsfeil, `55P03` lås utilgjengeleg, `57014` setningstidsavbrot, `25P04` transaksjonstidsavbrot, `25P03` inaktivitetstidsavbrot i transaksjon, `25006` berre-lese-lag, `0A000` ikkje støtta; innpakka katalog- og indeksfeil held fram med sin eigen SQLSTATE, og samsvarar med `to_pg_diag().sqlstate`.
