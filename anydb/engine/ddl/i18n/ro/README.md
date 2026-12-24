# anydb_ddl

Stratul de DDL online și de reîmprospătare a vederilor materializate din anydb.

`DdlJob` este distribuit pe baza `hash64(org_id)` în mai multe fragmente din `SYS_DDL_JOB`; comenzile `CREATE`, `ALTER` și `DROP` ale diferitelor organizații folosesc chei separate, fără blocări globale sau rânduri aflate în puncte critice.

`TRUNCATE` și `DROP TABLE` execută într-o singură tranzacție de catalog schimbul numărului fizic al tabelului sau al domeniului de aplicare, elimină descrierea tabelului și scrie intervalele de rânduri vechi împreună cu toate intervalele de indici în coada GC. Distrugerea intervalelor este declanșată de `GcCoordinator` din fiecare Keyspace: `unsafe_destroy_range` este apelat doar după ce atât punctul de siguranță GC al PD API v2, cât și punctul de siguranță al serviciului depășesc `drop_ts`; prin urmare, timpul de execuție în prim-plan nu depinde de dimensiunea tabelului.

`CREATE INDEX` avansează prin patru etape: `Absent -> DeleteOnly -> WriteOnly -> WriteReorg -> Public`. Începând cu `WriteOnly`, noile scrieri mențin indexul; în timpul `WriteReorg`, rândurile existente sunt reintroduse prin tranzacții cu limite; doar stadiul `Public` devine vizibil optimizatorului, iar progresul fiecărei etape este scris în `SYS_DDL_JOB`.

`ADD COLUMN DEFAULT <constantă>` actualizează doar `ColumnMeta::default_val` și incrementează `table_version`; cititorii completează coloana folosind valoarea implicită, fără a necesita scanări. Valorile implicite variabile, precum `random()` și secvențele, sunt reintroduse în loturi cu limite.

`ALTER TABLE` rescrie doar descrierea din catalog și maparea OID, interzicând modificarea numărului fizic al tabelului sau a domeniului de aplicare; schimbarea identității fizice necesită utilizarea `TRUNCATE`.

Tabelele din Modul A care partajează regiuni folosesc `StaleRead(target_ts)` plus rescrierea tranzacțională a diferențelor, fără a îngheța regiunea; flashback-ul la nivel de regiune este apelat doar pentru tabele cu izolare fizică exclusivă, la autorizarea administratorului și când `target_ts >= gc_safe_point`.

Vederile materializate suportă reîmprospătarea completă prin schimbare atomică a tabelului, precum și reîmprospătarea concurentă bazată pe chei unice și join-uri externe. Reîmprospătarea concurentă citește instantaneele ambelor părți pe pagini definite de cheia unică și trimite diferențele minime prin tranzacții cu limite, fără a încărca integral nicio instantanee în memorie. Menținerea incrementală prin CDC acceptă doar interogări care pot fi menținute algebric și folosește o concesiune de scriere unică din `SYS_IVM_LEASE` pentru a sincroniza reîmprospătările pe mai multe noduri.

Toate scrierile în catalog sunt trimise în aceeași tranzacție cu `commit_ts`-ul lor; modificările de structură și operațiile DML observate de CDC sunt ordonate strict conform secvenței de trimitere.

## Utilizare

```rust
use anydb_catalog::TableMeta;
use anydb_ddl::{DdlExecutor, DdlQueue, Error};
use anydb_kv::MockCluster;

async fn demo(
  cluster: MockCluster,
  queue: DdlQueue<MockCluster>,
  meta: &TableMeta,
) -> Result<(), Error> {
  let mut executor = DdlExecutor::new(cluster, 1, 1)?;
  let shard = queue.shard_of(meta.org_id.get());
  // DDL-urile din aceeași organizație sunt executate secvențial; celelalte fragmente nu sunt afectate.
  if let Some(_lease) = queue.try_lease(shard) {
    executor.truncate_table(meta).await?;
  }
  Ok(())
}
```

## Interfețe

### Cozi de fragmente

- `DdlQueue::new`, `shard_of`: distribuie pe fragmente fixe pe baza hash-ului organizației.
- `DdlQueue::submit`, `next`, `pending`, `complete`: scrie, citește și elimină sarcini dintr-un fragment.
- `DdlQueue::try_lease`: obține o concesiune pentru un singur fragment; fragmente diferite pot fi concesionate simultan.

### Reconstrucție și recuperare a tabelelor

- `DdlExecutor::truncate_table`: în Modul B alocă un nou număr fizic de tabel; în Modul A avansează domeniul de aplicare; returnează sarcinile GC corespunzătoare intervalelor vechi.
- `DdlExecutor::drop_table`: elimină descrierea tabelului și maparea OID, înregistrând simultan toate intervalele.
- `DdlExecutor::alter_table`: incrementează versiunea tabelului și rescrie atomic descrierea și maparea OID; modificările identității fizice sunt respinse.
- `DdlExecutor::create_index`: creează indexul online și returnează descrierea finală, numărul de rânduri reintroduse, `job_id` și fragmentul; în caz de eșec, marchează sarcina ca `Failed`, iar etapele deja trimise pot fi reluate pe baza acestei stări.
- `DdlOutcome.reset_byte_li` / `ResetTableByte`: la trimiterea `DROP` sau `TRUNCATE`, resetează contorul de biți logici al tabelului respectiv, astfel încât sistemul de facturare să nu aștepte compensarea diferențelor.
- `GcQueue::enqueue`, `drain`, `advance_and_drain`: elimină intervalele doar după ce punctul de siguranță depășește `drop_ts`.
- `GcQueue::acquire_lease`: obține sau reînnoiește concesiunea prin comparare și scriere concurentă a rândurilor din catalog; în cazul unei competiții concurente, doar un singur nucleu reușește, iar concesiunile expirate sunt protejate de un `lease_epoch` mai mare.
- `prefix_next`, `table_range`: limite superioare ale intervalelor fără depășire; când valoarea este `i64::MAX`, intervalul se termină la `b'u'`.

### Coloane și recuperare

- `DdlExecutor::add_column`: valorile implicite constante sunt scrise direct în catalog; valorile implicite variabile returnează un `BackfillJob`.
- `DdlExecutor::run_backfill`: împarte sarcinile de scanare pe baza cache-ului local al regiunii și rescrie rândurile existente în loturi; cererile includ sursele `not_fill_cache` și `internal_ddl`, iar în caz de conflict la scriere, dimensiunea lotului este redusă și operațiunea este reîncercată; între iterații se cedează controlul planificatorului, iar întregul proces este limitat de `TimeoutBudget`.
- `DdlExecutor::flashback_shared`: scanare cu `StaleRead` plus rescrierea diferențelor; rândurile și toți indexii secundari sunt recuperați în aceeași tranzacție, fără a îngheța regiunea.
- `DdlExecutor::flashback_isolated`: verifică autorizarea administratorului și punctul de siguranță, apoi apelează `RegionFlashbackHook`.
- `load_table`: citește cea mai recentă descriere a tabelului folosind cheia obiectului din catalog.

### Vederi materializate și menținere incrementală

- `MatView`: identificatorul vederii, numele, tabelul fizic vizibil, algebra de reîmprospătare monotonă, indicatorul de completare și lista indexelor unice candidați; `MatView::new` creează o vedere completată, iar `MatView::new_without_data` creează o vedere necompletată.
- `UniqueIndex`, `UniqueIndexSpec`: descrierea indexului unic necesară pentru reîmprospătarea concurentă; doar indexele unice simple, valide, nepartiale, neamânate și neexpresive pot fi utilizate pentru potrivirea diferențelor.
- `validate_concurrent`: respinge reîmprospătările concurente pentru vederi necompletate sau care nu dispun de un index unic adecvat, returnând `55000`.
- `refresh_full`: schimbă atomic `phys_table_id`, predă intervalele tabelului vechi către `DestroyHost` pentru recuperare amânată și avansează algebra de reîmprospătare.
- `refresh_concurrently`：citește snapshot-urile vechi și noi, paginat după cheiea unică, și execută commit-ul diferențialelor minime în tranzacții delimitate; `begin_refresh` ocupă mai întâi gardul de refresh per view, un al doilea refresh concurent primește direct `RefreshEpochChanged`, iar la eșec intermediar se eliberează gardul și se marchează view-ul pentru reîncărcare completă, astfel încât tabelul vizibil să nu rămână într-o stare de refresh parțial, nemarcat.
- `MatViewHost`：rolul gazdă pentru schimbarea tabelului, timestamp-ul de citire partajat, scanarea paginată a snapshot-urilor, aplicarea diferențială într-o singură tranzacție, precum și ocuparea și eliberarea gardului de refresh la eșec; aplicarea diferențială trebuie să verifice `expected_phys_table_id` și `expected_refresh_epoch`.
- `ViewShape`, `action_for`：stabilesc dacă o interogare poate fi menținută incremental; proiecția de filtrare pe un singur tabel, joinul intern cu cheie primară–străină delimitat, precum și `COUNT`/`SUM`/`AVG` generează `Delta`, iar în celelalte cazuri se revine la refresh complet.
- `ivm_lease_key`：lease-ul de menținere incrementală este stocat în `SYS_IVM_LEASE`, cheia fiind formată din organizație, bază de date și view.
- `acquire`, `renew`, `mark_applied`, `release`：menținerea lease-ului prin operație de comparare și scriere; `acquire` respinge sentinela cu zero deținători (returnează `22023`), lease-urile expirate sunt preluate la un epoch superior, iar scriitorul vechi este blocat de gard la următoarea scriere.
