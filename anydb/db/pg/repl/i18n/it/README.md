# anydb_pg_repl

Replicazione logica bidirezionale tra PostgreSQL 19 standard e TiKV.

La direzione in uscita converte il CDC di TiKV in `pgoutput` v1–v4; una replica PostgreSQL 19 non modificata può eseguire direttamente `CREATE SUBSCRIPTION` su `anydb`.

La direzione in entrata consuma una master standard, conserva le colonne TOAST invariate e applica un tag a ogni scrittura, impedendo al CDC in uscita di rimandare le scritture alla master.

## In uscita

`LsnTsoCodec` mappa un timestamp di commit di TiKV in tre posizioni PostgreSQL:

```text
Begin.final_lsn   = commit_ts << 1
Commit.commit_lsn = commit_ts << 1
Commit.end_lsn    = (commit_ts << 1) | 1
```

La mappatura definisce un ordine totale sui 59 bit meno significativi del TSO. All'avvio, `assert_commit_ts` rifiuta i timestamp al di fuori della finestra consentita.

`PrimaryKeepalive.wal_end` non supera `(min_unflushed_commit_ts - 1) << 1`; i heartbeat non confermano transazioni non ancora consegnate alla replica.

`ReplHandlerSpi` gestisce `IDENTIFY_SYSTEM`, `TIMELINE_HISTORY`, `CREATE_REPLICATION_SLOT`, `DROP_REPLICATION_SLOT`, `READ_REPLICATION_SLOT` e `START_REPLICATION ... LOGICAL`. `systemid` assume il valore `hash64(pd_cluster_id, keyspace_id)`, senza esporre l'identificativo di PD.

Le opzioni `streaming`, `two_phase` e `messages` di `START_REPLICATION` vengono trasmesse inalterate a `StreamSetup` e allo stream di pubblicazione. `streaming` richiede una `proto_version` almeno pari a 2; `two_phase` richiede almeno 3 e che `two_phase` fosse abilitato al momento della creazione dello slot, altrimenti viene restituito un errore di protocollo.

Lo stato dello slot viene scritto in `SYS_REPL_SLOT` e l'epoch del lease aumenta in modo monotono. L'acquisizione, la conferma e il rilascio consistono tutti in scritture compare-and-put sulle righe già lette; due worker non possono vincere contemporaneamente la stessa epoch. Il worker precedente riceve `LeaseFenced` e non sovrascrive la posizione già confermata. Ogni `StandbyStatusUpdate` chiama `SetGCBarrier` su PD con `confirmed_commit_ts - 1` per installare una GC Barrier, identificata come `anydb_ks{id}_slot_{id}` con prefisso keyspace.

`SYS_REPL_SNAPSHOT` conserva a livello di cluster le registrazioni `SNAPSHOT 'export' | 'use' | 'nothing'`; qualsiasi worker `tablesync` su qualsiasi core può leggere lo stesso `snapshot_ts`. Durante l'esportazione dello snapshot viene inoltre registrato un safety point del servizio PD, per evitare che i dati vengano rimossi dalla GC prima del completamento del `COPY` iniziale.

## Frame

`ResolvedHeap` unisce lo stream di dati e gli eventi `SYS_META_OBJ` / `SYS_DDL_JOB` in una sequenza ordinata secondo `(commit_ts, start_ts)`.

- Un `TRUNCATE` nello schema A emette `Truncate ('T')` al proprio timestamp di commit, includendo i bit delle opzioni `CASCADE` e `RESTART IDENTITY` dell'istruzione, registra gli scope obsoleti e blocca le chiavi di eliminazione differita di `old_scope_id`.
- I tipi estesi (`i8..u128`, `vector`) inviano `Type ('Y')` prima della prima `Relation ('R')` che li fa riferimento.
- `Relation` imposta solo il flag di chiave primaria `0x01`; `NOT NULL` e i valori predefiniti sono forniti dal catalogo della replica.
- Un `OldValue` mancante in cold miss viene recuperato a `commit_ts - 1`; se risulta ancora assente, si genera un errore. Gli aggiornamenti non vengono mai trattati come inserimenti.
- I record di abort v4 includono 24 byte per `abort_lsn` / `abort_time`.
- Le transazioni vengono prodotte riga per riga; tra una riga e l'altra la coda di invio viene svuotata. Ogni stream può bufferizzare al massimo 64 MiB (`ReplConfig::max_buffer_len`).

## In entrata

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

`SslMode` accetta `disable`, `allow`, `prefer`, `require`, `verify-ca` e `verify-full`.

`PgReplSubscriber` esegue in sequenza `IDENTIFY_SYSTEM`, `CREATE_REPLICATION_SLOT`, il `COPY` iniziale e `START_REPLICATION ... (origin 'none', proto_version '4')`. `applied_lsn` indica l'ultima posizione di commit persistita; il chiamante può memorizzarla e trasmetterla a `resume_from` dopo una riconnessione.

`InboundState` applica i messaggi ricevuti a `InboundSink`. `Origin` registra e consuma l'ultima posizione della sorgente upstream; `Message` viene consumato senza modificare lo stato; `BeginPrepare` avvia una transazione a due fasi, che `Prepare` affida a `InboundSink::prepare`. Quando si incontra una colonna `'u'`, viene prima letta la riga corrente di TiKV e poi il valore originale viene riscritto, senza mai scrivere `NULL`.

Il hook di persistenza riceve contemporaneamente `session_replication_role = replica`; il motore contrassegna ogni transazione con `REPL_INBOUND_SOURCE = 1`, formando insieme al `filter_loop` in uscita un ciclo bidirezionale privo di loopback.

## Confine del backend

`ReplBackend` costituisce l'unico contratto di storage. Il livello di deployment lo implementa tramite client keyspace, cache del catalogo e client PD; `pg/repl` si trova al di sotto di `pg/server` e dipende esclusivamente da `pg/spi`.

`PgReplService` implementa `ReplHandlerSpi`; la connessione rimane in possesso del server, che instrada e mixa SQL e comandi di replicazione secondo i requisiti del `tablesync` di PostgreSQL 19.

## Limitazioni

- Rifiutare le istruzioni di replica fisica (`BASE_BACKUP`, `UPLOAD_MANIFEST`).
- Gli `DELETE` su tabelle con `REPLICA IDENTITY NOTHING` vengono rifiutati: `pgoutput` non è in grado di fornire le tuple chiave.
- `prefer` utilizza prima TLS e ripiega sul testo in chiaro solo se il server rifiuta l'upgrade; `allow` utilizza prima il testo in chiaro e, se il server lo rifiuta, riprova con TLS. I fallimenti di autenticazione non vengono riprovati.
- Il motore è disaccoppiato dal backend; i test end-to-end dell'adattatore TiKV con il container PostgreSQL 19 appartengono al livello di deployment e integrazione.
