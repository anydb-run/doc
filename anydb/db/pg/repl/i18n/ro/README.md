# anydb_pg_repl

Replicare logică bidirecțională între PostgreSQL 19 standard și TiKV.

În direcția de ieșire, TiKV CDC este transformat în `pgoutput` v1–v4; o bază de date secundară PostgreSQL 19 nemodificată poate executa direct `CREATE SUBSCRIPTION` pe `anydb`.

În direcția de intrare, se consumă baza de date principală standard, se păstrează coloanele TOAST neschimbate și se etichetează fiecare scriere, pentru a preveni ca CDC-ul de ieșire să trimită scrierile înapoi la baza de date principală.

## Ieșire

`LsnTsoCodec` mapează un marcaj temporal de commit din TiKV la trei poziții PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Această mapare constituie o ordine totală pe cei 59 de biți inferiori ai TSO-ului. La pornire, `assert_commit_ts` respinge marcajele temporale care depășesc fereastra.

`PrimaryKeepalive.wal_end` nu depășește `(min_unflushed_commit_ts - 1) << 1`; heartbeat-ul nu confirmă tranzacții care nu au fost încă livrate bazei de date secundare.

`ReplHandlerSpi` gestionează `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` și `START_REPLICATION ... LOGICAL`. `systemid` preia valoarea `hash64(pd_cluster_id, keyspace_id)` și nu expune identificatorul PD.

Opțiunile `streaming`, `two_phase` și `messages` din `START_REPLICATION` sunt transmise nemodificate către `StreamSetup` și fluxul de publicare. `streaming` necesită `proto_version` de cel puțin 2, iar `two_phase` de cel puțin 3 și ca slotul să fi fost creat cu `two_phase` activat; în caz contrar se returnează o eroare de protocol.

Starea slotului este scrisă în `SYS_REPL_SLOT`, iar epoch-ul închirierii crește monoton. Obținerea, confirmarea și eliberarea sunt operații compare-and-put pe rândurile deja citite; doi workeri nu pot câștiga simultan același epoch. Workerul vechi primește `LeaseFenced` și nu suprascrie poziția deja confirmată. Fiecare `StandbyStatusUpdate` apelează PD `SetGCBarrier` cu `confirmed_commit_ts - 1` pentru a instala o barieră GC, identificată ca `anydb_ks{id}_slot_{id}` cu prefixul keyspace-ului.

`SYS_REPL_SNAPSHOT` salvează la nivel de cluster înregistrări `SNAPSHOT 'export' | 'use' | 'nothing'`; orice worker `tablesync` de pe orice nucleu poate citi același `snapshot_ts`. La exportarea instantanei se înregistrează și un punct de siguranță al serviciului PD, pentru a preveni eliminarea prin GC înainte de finalizarea `COPY`-ului inițial.

## Cadre

`ResolvedHeap` combină fluxul de date și evenimentele `SYS_META_OBJ` / `SYS_DDL_JOB` într-o singură secvență ordonată după `(commit_ts, start_ts)`.

- În modul A, `TRUNCATE` emite `Truncate ('T')` la propriul marcaj temporal de commit, incluzând biții pentru opțiunile `CASCADE` și `RESTART IDENTITY` ale instrucțiunii, înregistrează vechiul domeniu retras și blochează cheile de ștergere întârziată din `old_scope_id`.
- Tipurile extinse (`i8..u128`, `vector`) trimit `Type ('Y')` înainte de prima `Relation ('R')` care le referă.
- `Relation` setează doar indicatorul de cheie primară `0x01`; constrângerile `NOT NULL` și valorile implicite sunt furnizate de directorul bazei de date secundare.
- Un `OldValue` lipsă la pornirea la rece se interoghează retroactiv la `commit_ts - 1`; dacă tot nu este găsit se returnează o eroare, actualizarea nu este niciodată tratată ca inserare.
- Înregistrările de anulare v4 conțin 24 de octeți pentru `abort_lsn` / `abort_time`.
- Tranzacțiile sunt generate rând cu rând; între rânduri coada de trimitere este golită, iar un singur flux poate bufferiza cel mult 64 MiB (`ReplConfig::max_buffer_len`).

## Intrare

```rust
use anydb_pg_repl::{PgReplSubscriber, SslMode, SubscriberCfg};

async fn subscribe() -> anydb_pg_repl::Result<()> {
  let mut cfg = SubscriberCfg::new("publisher", 5432, "repl", "app", "secret", "slot_a");
  cfg.ssl_mode = SslMode::VerifyFull;
  cfg.publication_li = vec!["pub".into()];
  let mut subscriber = PgReplSubscriber::connect(cfg).await?;
  let identity = subscriber.identify_system().await?;
  assert_eq!(identity.timeline, 1);
  Ok(())
}
```

`SslMode` acceptă `disable`, `allow`, `prefer`, `require`, `verify-ca` și `verify-full`.

`PgReplSubscriber` execută succesiv `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, `COPY`-ul inițial și `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indică ultima poziție de commit scrisă pe disc; apelantul o poate persista și o poate transmite ulterior prin `resume_from` după reconectare.

`InboundState` aplică mesajele primite la `InboundSink`. `Origin` înregistrează cea mai recentă poziție a sursei din amonte și o consumă; `Message` este consumat, dar nu modifică starea; `BeginPrepare` inițiază o tranzacție în două faze, iar `Prepare` o transmite către `InboundSink::prepare`. La întâlnirea unei coloane `'u'`, se citește mai întâi rândul curent din TiKV și se rescrie valoarea originală, fără a scrie niciodată `NULL`.

Când hook-ul de scriere pe disc primește simultan `session_replication_role = replica`, motorul adaugă fiecărei tranzacții eticheta `REPL_INBOUND_SOURCE = 1`, ceea ce, împreună cu `filter_loop` de ieșire, realizează o replicare bidirecțională fără buclă proprie.

## Frontiera de backend

`ReplBackend` reprezintă singurul contract de stocare. Stratul de implementare îl realizează prin clientul keyspace, memoria cache a directorului și clientul PD; `pg/repl` se află sub `pg/server` și depinde doar de `pg/spi`.

`PgReplService` implementează `ReplHandlerSpi`; conexiunea rămâne deținută de server, care mixează și direcționează instrucțiunile SQL și de replicare conform cerințelor `tablesync` din PostgreSQL 19.

## Limite

- Se resping instrucțiunile de replicare fizică (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Instrucțiunile `DELETE` pe tabelele cu `REPLICA IDENTITY NOTHING` vor fi respinse: `pgoutput` nu poate furniza tuplul de chei.
- `prefer` folosește mai întâi TLS și revine la text clar doar dacă serverul refuză upgrade-ul; `allow` folosește mai întâi text clar și, dacă serverul îl refuză, reîncearcă cu TLS. Autentificarea eșuată nu este reîncercată.
- Motorul este decuplat de backend; testarea end-to-end a adaptorului TiKV cu un container PostgreSQL 19 face parte din stratul de implementare și integrare.
