# anydb_store

Ravelagring og transaksjonsruting for anydb.

Radedata kodes i samsvar med TiKV Row Format v2 og er påført CRC32-kontrollsum. `values` inneholder etikettfri v2-last (heltall i minimal bredde med småendian, flyttall i 8-biters sammenlignbar kodning, tekst og vektorer som rå byteer), i tråd med TiKV `write_v2_as_datum`. Kontrollsummbyteer beregnes i henhold til `i64_le`, `u64_le`, `u32_le(len) || raw`-konvensjonen i `encode_for_checksum`. Kontrollsummen recalculeres direkte mot rå last-snitt, og delvis kolonneprosjektering dekanterer ikke eller kopierer ikke kolonner som ikke er requestert. Ved lesing projiseres ifølge kolonnmasket, og manglende kolonner henter automatisk `ColumnMeta::default_val`, slik at `ADD COLUMN DEFAULT <konstant>` ikke krever å skrive om eksisterende rader.

For delte tabeller i Mode A har hver les- og skrive-nøkkel en `_scope_id`, og søkeintervallene er begrenset til `[0x04 || scope, 0x04 || (scope + 1))`, slik at det ikke oppstår krysslest mellom organisasjoner.

Transaksjonslaget driver samlet de tre formene pessimistisk, optimistisk og pipeline: enkeltnøkkel-punktlocking bruker `WakeUpModeForceLock`, flernøkkel-batchlocking bruker `WakeUpModeNormal`. `FOR SHARE` / `FOR KEY SHARE` kartlegges til delte lås i TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` kartlegges til eksklusive lås, begge med støtte for `NOWAIT` og `SKIP LOCKED`.

`READ COMMITTED` aktiverer `RcCheckTs` som standard: konflikter gjentas med begrensninger innenfor `TimeoutBudget`. Paginert scanning gjenopptar hele scanningen ved oppdatering av tidsstempel for å unngå at samme setning ser ulike snapshots over flere sider.

`SAVEPOINT` lagrer skrivinger, `NOTIFY` og låsstyrke for hver nøkkel i det lokale overleggsjiktet etter dybde. Tilbakerolling av en deltransaksjon frigjør kun radlåsene som er nytilføyd i dette laget. Når dette laget oppgraderer en delt lås i det ytre laget til en eksklusiv lås, nedgraderer tilbakerollingen den til delt lås, mens låsen i det ytre laget forblir uforandret. Lås som skal frigjøres avduppliseres i en hashtabell, og kostnaden for tilbakerolling er proporsjonal med antall lås i dette laget.

`SERIALIZABLE` benytter `Mutation::Lock` for punktlesnøkkler og tabellnivåets `SYS_SSI_EPOCH` versjonsrad-verifisering, og avviser koncurrente skrivebias ved commit og returnerer `40001`. Lås på lesesett og epokrad-forhånds skriving har begge `DoConstraintCheck` for å unngå at TiKV 9 hopper over versjonskonfliktsjekk. Når `SqlTxn::scan*` kalles direkte, registreres epoker med intervallprefiks: usignede eller felles handler primærnøkler og Mode A-områder er byte-identiske, slik at både uområde og kandirområde registreres som epoker, for å unngå at Mode B-scanning går glipp av tabellnivåets fantomlesning. Epoken for samme tabell eller område leses kun én gang.

## Bruk

Følgende eksempel aktiverer `mock`-egenskapen og driver direkte en prosessinterne simulert klynge:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skrivinger forblir i det lokale overleggsjiktet og går inn i TiKV først ved commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Grensesnitt

### Ravelagring

- `TableStore::new`: Knytter tabellbeskrivelse og primærnøkkelkolonner, verifiserer fysisk tabellnummer og Mode A-område.
- `TableStore::row_key`, `row_range`: Radnøkler og intervaller med område.
- `TableStore::get`, `batch_get`, `scan`: Lesing ifølge kolonnmasket, manglende kolonner fylles med katalogens standardverdi. `batch_get` sjekker først transaksjonsoverlegget, gjenværende nøkkler samles til én snapshot-batchlesing, brukt av `BatchPointGet` og `IndexLookUp` for tabellreferanse.
- `TableStore::scan_index`: Scanning av sekundærindeks. Under `SERIALIZABLE` registreres også tabellnivåets predikatversjon. Nøkkelintervall konverterer `Included` / `Excluded` endepunkter til halvåpne søkegrenser.
- `TableStore::put_row`, `insert`, `update`, `delete`: Skriving og vedlikehold av sekundærindeks. `put_row` vedlikeholder ikke indekser. Ved avvising av skriving i `tier_policy` returneres `Error::ReadOnlyTier` (`25006`). `insert` legger til `Assertion::NotExist` for primærnøkkel og ikke-avviklede `NULL`-unikke indeksnøkler, dupliserende innskriving avvises ved forhåndsskriving. Sletting og oppdatering gjenbruker allerede leste råradlengder, sletting dekanterer kun nøkkel og kolonner predikatet krever. Sletting av dekkende indeks bruker kun `IndexSpec::key_of` for å konstruere nøkkel, slik at `INCLUDE`-kolonner ikke trenger å inngå i sletteprojiseringen.
- `TableStore::prepare_backfill`: Genererer gjenbruksbare indeksspesifikasjoner for online indeksskaping, tilgjengelig for DDL-backfill for radvis gjenbruk.
- `encode_row`, `decode_row`: Row v2 koding/dekoding. Last er etikettfri, `decode_row` recalculerer CRC32 for rå last i samsvar med TiKV-konvensjonen.

### Transaksjoner

- `SqlTxn::begin_mock`, `begin_tikv`: Oppretter transaksjon, `SqlTxnCfg` angir isolasjonsnivå, konkurrensesmodus, `txn_source` og tidoutsbudget. `begin_mock` kompileres kun når `mock`-egenskapen er aktivert. Produksjonsbygg inkluderer som standard ingen prosessinterne simulerte klynge.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: Punktlesing sjekker først overlegget, deretter TiKV-snapshot. `batch_get` sender kun nøkkler som ikke traff overlegget til én batch-snapshot-lesing. Scanning leser paginert og slår sammen lokale skrivinger, lokale slettinger gir ikke færre resultater enn `limit`. Intervallscanning etter pipeline-flush returneres som ikke støttet.
- `SqlTxn::lock_key_li`, `get_for_update`: Låser ifølge `LockStrength` og `LockWait`. `NoWait` returnerer `55P03`, `SkipLocked` hopper over konfliktende nøkkler.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: Deltransaksjonsskrivinger og varslingsbuffer. Basal dybde logger ikke overleggsjiktets avviklingslogger. `RELEASE` og `ROLLBACK TO` flytter direkte ut deltransaksjonsloggen og slår sammen med foreldrelaget, uten å kloner hver nøkkel.
- `SqlTxn::flush_chunk`: Pipeline-flushing aktiveres kun når det finnes ver pessimistiske lås eller savepoints; etter flushing avvises `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: SSI-validering utføres før commit; rollback frigir umiddelbart alle låser. Reell TiKV bruker `RcCheckTs`-punktopplesett på `start_ts` for å avdekke samtidige commits på ett slag, uten ytterligere PD-tidsstempel; simulatoren forespør den lokale versjonstabellen.
- `SqlTxn::attach_schema_validator`: Knytter opp nodelokal leasetillegg; ved gyldig lease og samsvarende versjon hoppes kataloglesing over ved commit, ved utløpt lease eller versjonsmismatch tilbakestilles til autoritativ katalogfence-sjekk.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: Registrerer `UsageDelta` (rader i byte, indeks i byte, skrevne rader) per savepoint-dybde; `RELEASE` slår sammen, `ROLLBACK TO` kaster, kun i `COMMIT`s `TxnOutcome.usage` konsolideres verdiene.

### Tilstand og feil

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; etter feil er kun rollback tillatt, feilkode `25P02`.
- `Error::sqlstate`: `40001` serialiseringsfeil, `55P03` lås utilgjengelig, `57014` instruksjonsutløp, `25P04` transaksjonstidsutløp, `25P03` inaktivtidsutløp innen transaksjon, `25006` skrivebeskyttet lagdeling, `0A000` ikke støttet; innkapslede katalog- og indeksfeil beholder sin egen SQLSTATE og er konsistent med `to_pg_diag().sqlstate`.
