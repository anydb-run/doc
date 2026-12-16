# anydb_pg_repl

Reproducere logică bidirecțională între PostgreSQL 19 standard și TiKV.

Direcția de ieșire convertește CDC-ul TiKV în `pgoutput` v1–v4; o replică PostgreSQL 19 nemodificată poate executa `CREATE SUBSCRIPTION` direct împotriva `anydb`.

Direcția de intrare consumă un nod primar standard, păstrează coloanele TOAST nemodificate și etichetează fiecare scriere pentru a împiedica CDC-ul de ieșire să trimită scrierile înapoi la nodul primar.

## Ieșire

`LsnTsoCodec` mapază un timestamp de commit TiKV pe trei poziții PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

Maparea formează o ordine totală peste cei 59 de biți inferiori ai TSO. La pornire, `assert_commit_ts` respinge timestampuri din afara intervalului.

`PrimaryKeepalive.wal_end` nu depășește `(min_unflushed_commit_ts - 1) << 1`; heartbeat-urile nu confirmă niciodată tranzacții încă nedeliverate replicii.

`ReplHandlerSpi` gestionează `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` și `START_REPLICATION ... LOGICAL`. `systemid` este setat la `hash64(pd_cluster_id, keyspace_id)`, fără a expune identitatea PD.

Opțiunile `streaming`, `two_phase` și `messages` de la `START_REPLICATION` sunt transmise verbatim în `StreamSetup` și în fluxul de publicare. `streaming` impune `proto_version` ≥ 2; `two_phase` impune ≥ 3 și ca `two_phase` să fi fost activat la crearea slotului, altfel se returnează o eroare de protocol.

Starea slotului este scrisă în `SYS_REPL_SLOT`; epoca lease-ului crește monoton. Acquired, confirmarea și eliberarea sunt toate scrieri de tip compare-and-put pe rândul citit anterior, astfel încât doi workers nu pot câștiga niciodată aceeași epocă simultan; un worker învechit primește `LeaseFenced` și nu va suprascrie o poziție deja confirmată. Fiecare `StandbyStatusUpdate` apelează PD `SetGCBarrier` cu `confirmed_commit_ts - 1` pentru a instala o barieră de GC, identificată de prefixul keyspace `anydb_ks{id}_slot_{id}`.

`SYS_REPL_SNAPSHOT` stochează înregistrări la nivel de cluster pentru `SNAPSHOT 'export' | 'use' | 'nothing'`, astfel încât worker-ul `tablesync` de pe orice nucleu poate citi același `snapshot_ts`. La exportarea unui snapshot, se înregistrează și un punct sigur de serviciu PD pentru a împiedica ca `COPY`-ul inițial să fie colectat de GC înainte de finalizare.

## Cadrul

`ResolvedHeap` fuzionează fluxurile de date cu evenimente `SYS_META_OBJ` / `SYS_DDL_JOB` într-o singură secvență ordonată după `(commit_ts, start_ts)`.

- Modul A: operația `TRUNCATE` emite `Truncate ('T')` la propriul său timestamp de commit, transportând biții de opțiune `CASCADE` și `RESTART IDENTITY` ai enunțului, înregistrează scope-urile vechi retrase și suprimă cheia de ștergere amânată pentru `old_scope_id`.
- Tipurile de extensie (`i8..u128`, `vector`) transmit `Type ('Y')` înaintea primului `Relation ('R')` care le face referire.
- `Relation` setează doar marcajul de cheie primară `0x01`; constrângerile `NOT NULL` și valorile implicit sunt furnizate de catalogul replicii.
- Un `OldValue` cu lipsă la nivelul cache-ului rece este căutat la `commit_ts - 1`; dacă lipsește tot, se generează o eroare — actualizările nu sunt niciodată tratate ca inserări.
- Înregistrările de anulare v4 conțin 24 de octeți pentru `abort_lsn` / `abort_time`.
- Tranzacțiile sunt emise rând cu rând; coada de trimitere este golită între rânduri, iar un singur flux bufferizează cel mult 64 MiB (`ReplConfig::max_buffer_len`).

## Recepție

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

`PgReplSubscriber` execută secvențial `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, operația inițială de `COPY` și `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indică ultima poziție de commit persistată, pe care apelantul o poate persista și o poate transmite către `resume_from` după reconectare.

`InboundState` aplică mesaje primite către `InboundSink`. `Origin` înregistrează ultima poziție din sursa upstream și este consumată; `Message` este consumată fără a altera starea; `BeginPrepare` deschide o tranzacție în două faze, iar `Prepare` delegă către `InboundSink::prepare`. La întâlnirea unei coloane `'u'`, rândul curent este mai întâi citit din TiKV, iar valoarea originală este rescrisă — nu se scrie niciodată `NULL`.

Hook-ul de persistare primește de asemenea `session_replication_role = replica`; motorul marchează fiecare tranzacție cu `REPL_INBOUND_SOURCE = 1`, ceea ce, combinat cu `filter_loop` outbound, formează o buclă zero bidirecțională.

## Limita de backend

`ReplBackend` este singurul contract de stocare. Stratul de implementare îl realizează cu un client de keyspace, un cache de catalog și un client PD; `pg/repl` se află sub `pg/server` și depinde doar de `pg/spi`.

`PgReplService` implementează `ReplHandlerSpi`. Conexiunea rămâne deținută de partea de server, care combină și dirijează comenzi SQL și de replicare conform cerințelor `tablesync` din PostgreSQL 19.

## Restricții

- Comenzile de replicare fizică (`BASE_BACKUP`, `UPLOAD_MANIFEST`) sunt respinse.
- `DELETE` pe tabele cu `REPLICA IDENTITY NOTHING` este respins: `pgoutput` nu poate furna tuplul cheie.
- `prefer` încearcă mai întâi TLS și recurge la text simplu doar dacă serverul refuză trecerea la TLS; `allow` încearcă mai întâi text simplu și reîncearcă cu TLS când serverul respinge textul simplu. Eșecurile de autentificare nu sunt reîncercate.
- Motorul este decuplat de backend; testarea cap la cap a adaptorului TiKV cu un container PostgreSQL 19 aparține stratului de implementare și integrare.
