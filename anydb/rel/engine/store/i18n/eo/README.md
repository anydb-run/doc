# anydb_store

La linia konservado kaj la transakcia rutadado de anydb.

La liniaj datumoj estas koditaj laŭ TiKV Row Format v2 kaj akompanataj de CRC32-kontrolo; en `values` troviĝas la senetikedigita v2-ŝarĝo (entjeroj estas minimumlarĝe malgrand-endaj, flosnumeroj uzas kompareblan 8-bajtan kodadon, teksto kaj vektoroj estas originalaj bitoj), kongruanta kun TiKV `write_v2_as_datum`; la kontrolbajtoj estas kalkulataj laŭ la `i64_le`, `u64_le`, `u32_le(len) || raw`-reguloj de `encode_for_checksum`. La kontrolo estas ree kalkulata rekte sur la originala ŝarĝaĵo; projekcio de kelkaj kolumnoj ne malkodas nek kopias nepetitajn kolumnojn. Dum legado, projekcio estas farata laŭ la kolumna masko, kaj mankantaj kolumnoj aŭtomate ricevas `ColumnMeta::default_val`; tial `ADD COLUMN DEFAULT <konstanto>` ne bezonas reskribi ekzistantajn liniojn.

Ĉiu lega- kaj skribaŝlosilo de la kundivida tablo de Mode A portas `_scope_id`; la skanintervalo estas limigita al `[0x04 || scope, 0x04 || (scope + 1))`, tiel ke organizoj ne interlegas datumojn.

La transakcia tavolo unue igas tri formojn: pesimistan, optimistan kaj pipeline-an; unuŝlosila punkta ŝlosado uzas `WakeUpModeForceLock`, grupoŝlosado de pluraj ŝlosiloj uzas `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` estas mapitaj al la kundivida ŝlosilo de TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` estas mapitaj al ekskluziva ŝlosilo, ambaŭ subtenas `NOWAIT` kaj `SKIP LOCKED`.

`READ COMMITTED` defaŭlte aktivigas `RcCheckTs`: konfliktoj estas limigite provataj denove ene de `TimeoutBudget`; paĝiga skanado restartigas la tutan skanadon ĉe ĉiu ĝisdatigo de la tempomarko, por eviti ke la sama instrukcio vidu malsamajn momentbildojn inter paĝoj.

`SAVEPOINT` konservas en la loka supermetita tavolo, laŭ profundo, la skribojn, `NOTIFY` kaj la ŝlosilforton de ĉiu ŝlosilo; revenigo de subtransakcio liberigas nur la liniajn ŝlosilojn aldonitajn en tiu tavolo. Kiam tiu tavolo promocias la kundividan ŝlosilon de la ekstera tavolo al ekskluziva ŝlosilo, revenigo ĝin malpromocias reen al kundivida ŝlosilo; la ekstera ŝlosilo mem restas senŝanĝa. Ŝlosiloj atendantaj liberigon estas deduplikitaj per haka kolekto; la kosto de revenigo estas proporcia al la nombro de ŝlosiloj en tiu tavolo.

`SERIALIZABLE` kontrolas per `Mutation::Lock` de la punktleĝataj ŝlosiloj kaj per la tablo-nivela `SYS_SSI_EPOCH`-versia linio; ĉe submeto ĝi rifuzas konkurencan skriban oblikvecon kaj returnas `40001`. Kaj la ŝlosado de la lega kolekto kaj la antaŭskribo de la epoka linio portas `DoConstraintCheck`, por eviti ke TiKV 9 preteriru la kontrolon de versia konflikto. Kiam `SqlTxn::scan*` estas rekte alvokata, la epoko estas registrita laŭ la antaŭmetaĵo de la intervalo: ĉar senmarkaj aŭ publika-manĝilaj ĉefŝlosiloj kaj la skopo de Mode A estas nedistingebaj je bajta nivelo, ambaŭ epokoj — sen skopo kaj kun kandidata skopo — estas samtempe registritaj, por eviti ke skanado en Mode B preterlasu tablo-nivelajn fantomajn legojn. La epoko de la sama tablo aŭ skopo estas legita nur unufoje.

## Uzo

La jena ekzemplo aktivigas la funkcion `mock` kaj rekte funkciigas simulitan klustron ene de la procezo:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Skriboj restas en la loka supermetita tavolo kaj eniras TiKV nur ĉe submeto.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfacoj

### Linia konservado

- `TableStore::new`: ligas la tablopriskribon kaj la ĉefŝlosilan kolumnon, kaj kontrolas la fizikan tablo-numeron kaj la skopon de Mode A.
- `TableStore::row_key`, `row_range`: liniaj ŝlosiloj kaj intervaloj kun skopo.
- `TableStore::get`, `batch_get`, `scan`: legas laŭ kolumna masko kaj kompletigas mankantajn kolumnojn per la defaŭlta valoro de la katalogo; `batch_get` unue serĉas en la transakcia supermetita tavolo, kaj la ceterajn ŝlosilojn kunigas en unu amasan legon el momentbildo, por uzo de `BatchPointGet` kaj `IndexLookUp` por reveni al la tablo.
- `TableStore::scan_index`: skanas sekundaran indekson; sub `SERIALIZABLE` ĝi samtempe registras la version de la tablo-nivela predikato. La ŝlosila intervalo konvertas la `Included` / `Excluded`-finpunktojn en duonmalfermitajn skanlimojn.
- `TableStore::put_row`, `insert`, `update`, `delete`: skribas kaj prizorgas sekundarajn indeksojn; `put_row` ne prizorgas indeksojn; kiam `tier_policy` rifuzas skribon, ĝi returnas `Error::ReadOnlyTier` (`25006`). `insert` aldonas `Assertion::NotExist` al la ĉefa ŝlosilo kaj al ne-malaltigita `NULL`-unikeca indiksa ŝlosilo; duobla enmeto estas rifuzata per antaŭskribo. Forigo kaj ĝisdatigo reuzas la longon de la jam legita originala linio; forigo malkodas nur la ŝlosilon kaj la kolumnojn bezonatajn de la predikato; por kovra indiksa forigo estas uzata nur `IndexSpec::key_of` por konstrui la ŝlosilon, tial kolumnoj en `INCLUDE` ne bezonas eniri la forigan projekcion.
- `TableStore::prepare_backfill`: generas reuzeblan indikanan specifon por reta konstruado de indekso, por ke DDL-replenigo povu ĝin reuzi linio post linio.
- `encode_row`, `decode_row`: kodado kaj malkodado de Row v2; la ŝarĝo estas senetikedigita, kaj `decode_row` ree kalkulas CRC32 sur la originala ŝarĝo laŭ la normo de TiKV.

### Transakcioj

- `SqlTxn::begin_mock`, `begin_tikv`: kreas transakcion; `SqlTxnCfg` specifas la izolnivelon, konkurencan reĝimon, `txn_source` kaj la buĝeton de tempolimo. `begin_mock` estas kompilata nur kiam la funkcio `mock` estas aktivigita; en produktaj konstruoj la proceza simulita klustro ne estas inkluzivita defaŭlte.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: punkta legado unue serĉas en la supermetita tavolo kaj poste legas el la TiKV-momentbildo; `batch_get` sendas al amasa momentbilda legado nur tiujn ŝlosilojn, kiuj ne troviĝis en la supermetita tavolo; skanado legas paĝe kaj kunigas lokajn skribojn, kaj forigoj en la loka tavolo ne povas redukti la rezulton sub `limit`; skanado de intervalo post pipeline-flustro ne estas subtenata.
- `SqlTxn::lock_key_li`, `get_for_update`: ŝlosas laŭ `LockStrength` kaj `LockWait`; `NoWait` returnas `55P03`, kaj `SkipLocked` preterlasas konflikantajn ŝlosilojn.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: buferas skribojn kaj mesaĝojn de subtransakcioj; la baza profundo ne registras nuligan logon de superaj tavoloj; `RELEASE` kaj `ROLLBACK TO` simple forigas la subtransakcian logon kaj kunigas ĝin kun la patra tavolo, sen klonado por ĉiu ŝlosilo.
- `SqlTxn::flush_chunk`: nur kiam ne ekzistas pesimismaj blokoj nek konservpunktoj, aktivigas la tubulinan Brusadon; post Brusado rifuzas `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: antaŭ komitado plenumas SSI-kontrolon; revenkomo tuj liberigas ĉiujn blokojn. Vera TiKV uzas la punktan legaro de `RcCheckTs` ĉe `start_ts` por unufoje detekti samtempajn komitadojn, sen plia peto de PD-tempomarkoj; la emulilo konsultas la lokan versian tabelon.
- `SqlTxn::attach_schema_validator`: ligas la lokan ateston pri kontrakta periodo de la nodo; kiam la periodo estas valida kaj la versio kongruas, komitado preterlasas la kataloglegadon; kiam ĝi eksvalidiĝis aŭ la versio ne kongruas, revenas al la aŭtoritata kontrolado de la kataloga barilo.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: laŭ la profundo de konservpunkto registras `UsageDelta` (vicoj-bajtoj, indekso-bajtoj, skribitaj vicoj); `RELEASE` kunigas, `ROLLBACK TO` forĵetas, kaj nur en `TxnOutcome.usage` de `COMMIT` kunfaldas.

### Statoj kaj eraroj

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; post malsukceso nur revenkomo estas permesata, erarkodo `25P02`.
- `Error::sqlstate`: `40001` seriada malsukceso, `55P03` bloko nehavebla, `57014` instrukcia tempolimo, `25P04` transakcia tempolimo, `25P03` senaktiva tempolimo ene de transakcio, `25006` sola-lega tavolo, `0A000` neapogata; envolvitaj katalogaj kaj indekseraroj konservas siajn proprajn SQLSTATE-kodojn, kiuj kongruas kun `to_pg_diag().sqlstate`.
