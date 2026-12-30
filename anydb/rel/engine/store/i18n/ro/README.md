# anydb_store

Stocarea pe rânduri și rutarea tranzacțiilor din anydb.

Datele pe rânduri sunt codificate în formatul TiKV Row Format v2 cu verificare CRC32; `values` conține sarcina v2 fără etichete (întregi pe lățimea minimă little-endian, numere cu virgulă mobilă în codificare comparabilă pe 8 octeți, text și vectori ca octeți bruți), aliniat cu `write_v2_as_datum` din TiKV, iar octeții de verificare se calculează conform specificației `i64_le`, `u64_le`, `u32_le(len) || raw` din `encode_for_checksum`. Verificarea se recalculează direct pe bucata de sarcină brută; proiecția pe un subset de coloane nu decodifică și nu copiază coloanele nesolicitate. La citire, proiecția se face pe mască de coloane; coloanele lipsă iau automat `ColumnMeta::default_val`, astfel încât `ADD COLUMN DEFAULT <constantă>` nu necesită rescrierea rândurilor existente.

În Mode A, fiecare cheie de citire/scriere a tabelului partajat poartă `_scope_id`; intervalul de scanare este limitat la `[0x04 || scope, 0x04 || (scope + 1))`, ceea ce previne citirea încrucișată între organizații.

Stratul de tranzacții pilotează uniform trei forme — pesimist, optimist și pipeline: blocajul punct pe o singură cheie folosește `WakeUpModeForceLock`, blocajul pe lot de mai multe chei folosește `WakeUpModeNormal`; `FOR SHARE` / `FOR KEY SHARE` se mapează pe blocaj partajat TiKV 9, `FOR UPDATE` / `FOR NO KEY UPDATE` se mapează pe blocaj exclusiv; toate suportă `NOWAIT` și `SKIP LOCKED`.

`READ COMMITTED` activează implicit `RcCheckTs`: conflictelor li se aplică reîncercare limitată în interiorul `TimeoutBudget`; scanarea pe pagini reia complet scanarea la actualizarea horizei, pentru a evita ca aceeași instrucțiune să vadă snapshouri diferite între pagini.

`SAVEPOINT` stochează pe stratul local de suprapunere, în funcție de adâncime, scrierile, evenimentele `NOTIFY` și forța blocajului pe fiecare cheie; rularea înapoi a unei subtranzacții eliberează doar blocajele pe rânduri adăugate pe acest strat; când stratul actual upgradează un blocaj partajat din stratul extern la exclusiv, rularea înapoi îl revine la partajat, blocul extern rămânând intact. Blocajele de eliberat se deduplichează printr-o mulțime hash; costul rulării înapoi este proporțional cu numărul de blocaje de pe acest strat.

`SERIALIZABLE` utilizează `Mutation::Lock` pe cheile de citire punctiformă și verificarea rândului de versiune `SYS_SSI_EPOCH` la nivel de tabel pentru a respinge devierile de scriere concurrente la commit, returnând `40001`. Blocajele setului de citire și pre-scrierea rândului de epocă includ `DoConstraintCheck`, pentru a evita ca TiKV 9 să sune peste verificarea conflictelor de versiune. La apelarea directă `SqlTxn::scan*`, epoca se înregistrează pe prefixul de interval: cheile primare fără semne sau manele publice și scopurile Mode A sunt indistinguibile la nivel de octeți, deci se înregistrează simultan două epoci — cea fără scop și scopul candidat — pentru a evita ca scanarea Mode B să omită citirile fantomă la nivel de tabel. Epoca aceluiași tabel sau scop se citește o singură dată.

## Utilizare

Următoarele exemple activează funcția `mock` și pilotează direct un cluster simulat în proces:

```rust
use anydb_kv::MockCluster;
use anydb_store::{Error, SqlTxn, SqlTxnCfg};

async fn demo(cluster: MockCluster) -> Result<(), Error> {
  let codec = cluster.codec("anydb")?;
  let mut txn = SqlTxn::begin_mock(cluster, codec, SqlTxnCfg::new().pessimistic()).await?;
  txn.savepoint("sp")?;
  // Scrierile rămân pe stratul local de suprapunere; intră în TiKV abia la commit.
  txn.put(b"logical-key", b"value")?;
  txn.rollback_to_savepoint("sp").await?;
  txn.commit().await?;
  Ok(())
}
```

## Interfață

### Stocare pe rânduri

- `TableStore::new`: leagă descrierea tabelului și coloanele cheie primară, validează numărul fizic de tabel și scopul Mode A.
- `TableStore::row_key`, `row_range`: cheie și interval de rânduri cu scop.
- `TableStore::get`, `batch_get`, `scan`: citire pe mască de coloane, coloanele lipsă completate cu valorile implicite din catalog; `batch_get` interoghează mai întâi stratul de suprapunere al tranzacției, iar celelalte chei se consolidează într-o singură citire de lot din snapshot, pentru `BatchPointGet` și `IndexLookUp` care revin la tabel.
- `TableStore::scan_index`: scanare a indexului secundar; sub `SERIALIZABLE` se înregistrează simultan versiunea predicatului la nivel de tabel. Capetele `Included` / `Excluded` ale intervalului de chei se convertează în limite de scanare semideschise.
- `TableStore::put_row`, `insert`, `update`, `delete`: scriere și mentenanța indexului secundar; `put_row` nu întreține index; când `tier_policy` refuză scrierea, se returnează `Error::ReadOnlyTier` (`25006`). `insert` adaugă `Assertion::NotExist` pentru cheile de rând principal și pentru cheile de index unic cu `NULL` nedegradat; inserările duplicate sunt respinse la pre-scriere. Ștergerea și actualizarea reusec lungimea brută a rândului deja citit; ștergerea decodifică doar cheile și coloanele necesare predicatului; ștergerea din indexul de acoperire folosește doar `IndexSpec::key_of` pentru a construi cheia, deci coloanele `INCLUDE` nu trebuie să intre în proiecția de ștergere.
- `TableStore::prepare_backfill`: generează specificații de index reutilizabile pentru construirea online a indexului, folosite de DDL pentru a reîmplini rând cu rând.
- `encode_row`, `decode_row`: codificare/decodificare Row v2; sarcina este fără etichete, `decode_row` recalculează CRC32 pe sarcina brută conform specificației TiKV.

### Tranzacții

- `SqlTxn::begin_mock`, `begin_tikv`: creează o tranzacție; `SqlTxnCfg` specifică nivelul de izolare, modul de concurență, `txn_source` și bugetul de timeout. `begin_mock` se compilează doar când funcția `mock` este activată; compilarea de producție nu include implicit un cluster simulat în proces.
- `SqlTxn::get`, `batch_get`, `scan`, `put`, `delete`: citirea punctiformă interoghează mai întâi stratul de suprapunere, apoi snapshotul TiKV; `batch_get` trimite doar cheile care nu au nimerit stratul într-o singură citire de lot din snapshot; scanarea citește pe pagini și fuzionează scrierile locale, ștergerile locale nu reduc rezultatul sub `limit`; scanarea pe interval după flush de pipeline returnează nesuportat.
- `SqlTxn::lock_key_li`, `get_for_update`: blochează conform `LockStrength` și `LockWait`; `NoWait` returnează `55P03`, `SkipLocked` sărește cheile în conflict.
- `SqlTxn::savepoint`, `release_savepoint`, `rollback_to_savepoint`, `notify`: scrieri și buffer de notificări pentru subtranzacții; adâncimea de bază nu înregistrează jurnal de anulare pentru stratul de suprapunere superior; `RELEASE` și `ROLLBACK TO` extrag direct jurnalul subtranzacției și îl fuzionează în stratul părinte, fără a clona fiecare cheie.
- `SqlTxn::flush_chunk`: activează flush pe pipeline doar în absența oricărei blocări pesimiste și a oricărui punct de salvare; după flush, respinge `ROLLBACK TO SAVEPOINT`.
- `SqlTxn::commit`, `rollback`: înainte de commit, execută validarea SSI; rollback-ul eliberează imediat toate blocările. În TiKV real, o mulțime de citiri punctuale `RcCheckTs` la `start_ts` detectează dintr-o singură trecere commiturile concurente, fără a mai solicita suplimentar un marcaj temporal de la PD; emulatorul interoghează tabelul local de versiuni.
- `SqlTxn::attach_schema_validator`: atașează dovada locală a închirierii nodului; dacă închirierea este valabilă și versiunea corespunde, commit-ul omite citirea din catalog; dacă a expirat sau versiunea nu corespunde, revine la verificarea autoritară a gardului de catalog.
- `SqlTxn::record_usage`, `usage_pending`, `TxnUsageBuf`: înregistrează `UsageDelta` (octeți de rând, octeți de index, numărul de rânduri scrise) în funcție de adâncimea punctului de salvare; la `RELEASE` se combină, la `ROLLBACK TO` se aruncă, fiind reduse exclusiv în `TxnOutcome.usage` la `COMMIT`.

### Stare și erori

- `IsolationLevel`: `ReadCommitted`, `RepeatableRead`, `Serializable`.
- `TxnStateTag`: `Idle`, `Active`, `Failed`; după eșec, este permisă doar anularea, cu codul de eroare `25P02`.
- `Error::sqlstate`: `40001` eșec de serializare, `55P03` blocare indisponibilă, `57014` expirare a instrucțiunii, `25P04` expirare a tranzacției, `25P03` expirare a perioadei de inactivitate în tranzacție, `25006` strat de doar citire, `0A000` nesuportat; erorile de catalog și index ambalate își păstrează propriul SQLSTATE, consistent cu `to_pg_diag().sqlstate`.
