# anydb_fts

Le tre capacità di secondo livello di anydb: ricerca full-text, sicurezza a livello di riga e notifica eventi di cluster.

I tre sottosistemi sono reciprocamente indipendenti e sono tutti progettati con ownership singolo core: sessioni, cache dei piani e handle di storage non vengono condivisi tra thread; il passaggio tra core avviene esclusivamente tramite `hio_mesh`.

## Ricerca full-text

`TsVector` memorizza token ordinati per ordine lessicale, posizioni e pesi; `TsQuery` supporta `&`, `|`, `!` e frasi posizionali `<->`.

```rust
use anydb_fts_core::{TsConfig, TsQuery, TsVector};

let vector = TsVector::from_text("the quick brown fox", TsConfig::English);
assert_eq!(vector.position_li("quick"), [2]);

let query = TsQuery::parse("'quick' <-> 'brown'").unwrap();
assert!(query.matches(&vector));
```

La configurazione in inglese scarta le parole stop, ma il conteggio delle posizioni avanza regolarmente, quindi la distanza delle frasi che attraversano parole stop è coerente con PostgreSQL. La tokenizzazione esegue solo il folding in minuscolo ASCII; i caratteri multibyte vengono conservati come byte originali.

L'indice invertito non inserisce un'intera posting list in una singola chiave. Tutte le righe condividono il prefisso `t{phys}_i{idx}{scope}`; `ShardedGin::with_prefix` consente ai motori non SQL di sostituire il prefisso logico con `v{org}{db}V{ver}`:

- `\x00 || token || \x01 || frammento u48`: frammento compresso, valore `roaring::RoaringBitmap`, al massimo `2^16` offset di documento per frammento.
- `\x02 || doc_id`: riga compatta da documento a handle; `\x03 || tipo || handle`: da handle a numero di documento.
- `\x04 || token || \x01 || doc_id`: incremento `+1` / `-1` per scrittura online.
- `\x06 || doc_id`: `tsvector` completo, letto solo durante la verifica esatta di frasi o ranking.
- `\x07 || doc_id`: riga di statistiche BM25, codifica la lunghezza del documento e la frequenza di ogni token; il ranking non richiede la rilettura del vettore completo.

I numeri di documento sono assegnati dalla sequenza `GinDoc` di `anydb_autoid` e non vengono mai riutilizzati in caso di riavvio, eliminazione o compattazione.

La valutazione booleana compila prima la query in un programma postfix, poi lo esegue in modo iterativo, senza creare future impilati per ogni nodo. `Not` esegue una scansione a flusso del complemento sulle righe di documento, senza prima materializzare tutti i documenti; i termini negativi di `And` vengono sottratti direttamente dal risultato del termine precedente. La negazione di frasi e la negazione pesata richiedono ancora verifica esatta per posizione o peso, quindi si conserva l'insieme completo di candidati e si restringe tramite la verifica di callback. La verifica di callback legge vettori e handle in pagine di `SCAN_PAGE`; le query ampie non detengono contemporaneamente tutti i vettori.

```rust
use anydb_base::IndexId;
use anydb_fts::gin::{GinConfig, ShardedGin};

let cfg = GinConfig::new(1024, IndexId::new(7), None);
let gin = ShardedGin::new(cfg).unwrap();
```

In produzione, `TiKvGinStore` vincola `GinStore` alla `SqlTxn` corrente; ogni metodo di lettura/scrittura verifica e applica prima il `TimeoutBudget` del chiamante, e un budget scaduto restituisce `Error::Timeout` prima di inviare richieste batch. Le altre implementazioni di `GinStore` sono disponibili per embedding e test.

## Sicurezza a livello di riga

`RlsPolicy` corrisponde a una riga di `pg_policy`. `RlsPlanner::compile` compila un `RlsRequest` in `using`, `check`, barriera di sicurezza e chiave di cache dei piani.

```rust
use anydb_base::RoleId;
use anydb_fts::rls::{Cmd, PolicyCmd, RlsExpr, RlsPlanner, RlsPolicy, RlsRequest, RlsRow};

let policies = vec![
  RlsPolicy::permissive(1, 100, PolicyCmd::Select).with_using(RlsExpr::pred("owner", true)),
  RlsPolicy::restrictive(2, 100, PolicyCmd::Select).with_using(RlsExpr::pred("region", true)),
];
let request = RlsRequest::new(100, RoleId(7), Cmd::Select, &policies);
let plan = RlsPlanner::compile(&request).unwrap();
let row = RlsRow::new().with_pred("owner", true).with_pred("region", true);
assert!(plan.visible(&row).unwrap());
```

Le regole di combinazione sono coerenti con PostgreSQL: le policy `PERMISSIVE` vengono combinate con `OR`, le policy `RESTRICTIVE` con `AND`, e i due gruppi con `AND`. In assenza di policy permissive applicabili, il comportamento predefinito è il rifiuto. `role_li` vuoto nella policy indica `PUBLIC`.

`WITH CHECK` copre `INSERT`, `UPDATE`, `INSERT ... ON CONFLICT DO UPDATE`, `MERGE` e `COPY FROM`. Quando un'istruzione di aggiornamento non specifica `WITH CHECK`, si fa riferimento a `USING`. Il fallimento della verifica restituisce `Error::RlsViolation` con SQLSTATE `42501`; l'errore riferisce la prima policy che ha effettivamente contribuito con un'espressione `WITH CHECK`, non una policy coinvolta solo in `USING` o usata solo per `SELECT`.

La barriera `LEAKPROOF` scompone il predicato della policy in due parti:

- `barrier.pushdown` contiene solo espressioni leakproof, che possono essere spinte in sicurezza verso lo storage o l'indice;
- `barrier.local` contiene le altre espressioni, che devono essere valutate sopra la barriera.

Le condizioni non leakproof fornite dall'utente non vengono mai eseguite prima del predicato della policy: `1 / (secret - 10)` non può vedere le righe nascoste dalla policy. `AND` viene scomposto elemento per elemento; se un ramo di `OR` non è leakproof, l'intero `OR` resta in locale.


La chiave di cache dei piani `PlanCacheKey { role_id, bypass_rls, policy_version, mode_a_scope }` include il ruolo effettivo dopo la risoluzione del contesto di sicurezza della vista, nonché lo scope della modalità A incorporato nel predicato. Le viste `SECURITY DEFINER` abbinano le policy in base al ruolo del proprietario e trasportano esplicitamente tramite `SecurityMode::definer` i flag `bypass_rls`/`is_owner` del proprietario; pertanto un chiamante con `BYPASSRLS` o identità di proprietario della tabella non può elevare i privilegi di tale funzione. `SECURITY INVOKER` utilizza i flag del chiamante stesso.

`INSERT ... ON CONFLICT DO UPDATE` e `MERGE`: una singola istruzione può attraversare più rami. `RlsPlan::branch_check_li` e `branch_using_li` conservano predicati indipendenti per ogni azione; `enforce_branch` e `visible_branch` verificano solo il ramo effettivamente eseguito, mentre `enforce` conserva un `AND` conservativo su tutti i rami.

`FilterPlan::barrier` indica se, dopo la fusione del predicato della policy con le condizioni dell'utente, la barriera è ancora necessaria; anche se tutte le policy sono leakproof, il flag resta true qualora le condizioni dell'utente non lo siano.

## Notifiche di cluster

`NotifyBuffer` memorizza temporaneamente `NOTIFY` all'interno della transazione:

- Limite del payload: 8000 byte; limite del nome del canale: 63 byte;
- Deduplicazione di `(canale, payload)` all'interno della stessa transazione;
- `SAVEPOINT` registra il livello di profondità; `RELEASE` fonde le notifiche del livello interno al livello padre; `ROLLBACK TO` scarta solo il livello interno;
- Solo quando il chiamante esegue `COMMIT`, `commit_buffer` scrive la notifica di sopravvivenza nel `MutationOverlay` della stessa transazione.

La chiave di `SYS_NOTIFY_LOG` è:

```text
t{10}_r {org_id} {database_id} {time_bucket} {start_ts} {seq}
```

Tutte le scansioni e le operazioni di GC partono dal prefisso `(org_id, database_id)` e non sono visibili tra organizzazioni diverse. I bucket temporali vengono suddivisi ogni 60 secondi in base ai millisecondi fisici del TSO; il GC elimina solo i bucket interi, senza toccare quello corrente.

```rust
use anydb_base::{DatabaseId, OrgId};
use anydb_fts::notify::{MemNotifyLog, NotifyBuffer, commit_buffer};

let mut log = MemNotifyLog::new();
let mut buffer = NotifyBuffer::new();
buffer.notify("orders", "created").unwrap();
commit_buffer(&mut buffer, &mut log, OrgId(1), DatabaseId(2), 1 << 18).unwrap();
```

`NotifyHub` riceve al momento della costruzione il `now_tso` di avvio e inizia a iscriversi da quel timestamp, senza replay di dati storici precedenti. Ogni `poll` risegue dalla relativa acqua e deduplica per chiave di persistenza: le chiavi sono ordinate per `start_ts`, ma le transazioni sono visibili in ordine di commit; se l'ordine delle chiavi fosse usato come livello, le transazioni lunghe in commit tardivo verrebbero saltate permanentemente. L'insieme di deduplica è il costo di questa correttezza; `advance_since_ts` avanza il livello al confine di commit sicuro per il GC e pulisce tutte le chiavi al di sotto di esso, mantenendo la dimensione dell'insieme bounded in presenza di iscrizioni a lungo termine.

`poll` immette il frame `'A'` nella coda della sessione di destinazione, quindi risveglia il Worker Core corrispondente tramite `CoreWakeGate` di `WakeMatrix`; un core in esecuzione non genera chiamate di sistema, solo il fronte di sonno provoca un risveglio effettivo. `drain_core_frame_li` passa tutti i frame in attesa di un core all'Infra Core, che li invia tramite mesh; alla fine `SessionNotifyQueue` resta in possesso del Worker Core stesso, che chiama `ready_for_query` per rilasciarla.

I frame di ciascuna sessione vengono emessi solo al confine `ReadyForQuery('I')`. I confini `T` o `E` continuano a mettere in cache, così le notifiche non si inseriscono nel mezzo di un `DataRow` multi-riga.

```rust
use hio_mesh::WakeMatrix;
use anydb_fts::notify::{NotifyHub, ReadyTag, SessionId};
```

## Vincoli d'uso

- Un indice, un insieme di iscrizioni a un canale sono posseduti da un unico core; gli scrittori non condividono memoria, la consegna tra core avviene tramite `hio_mesh`.
- Le posizioni nei documenti utilizzano `u16`; un singolo documento può rappresentare 16383 posizioni di token.
- La tokenizzazione converte solo le maiuscole e minuscole ASCII; il tokenizzatore non esegue stemming, la configurazione `english` filtra soltanto le stop word.
- Gli operandi di un'espressione posizionale devono essere token o catene di frasi; una sottoespressione booleana che partecipa a `<->` non può fornire un intervallo di posizione.
- `NotifyHub` si iscrive al livello di Hub e si affida alla deduplica per chiave per garantire che le transazioni in commit tardivo non vadano perse; il log di persistenza non è di per sé una coda in ordine di commit.
- `drain_core_frame_li` è il punto di consegna tra core: i frame lasciano la mappatura dell'Hub e, tramite mesh, raggiungono il Worker che possiede la sessione.
- Il GC opera a unità di bucket temporale interi; il bucket corrente non viene mai pulito in anticipo.

## Test

`engine/fts/tests/` copre:

- Intersezione di termini ad alta frequenza tra shard e fusione compressa. Il test inizia ad assegnare i numeri dei documenti prima del confine tra shard, verificando la fusione automatica, la pulizia manuale degli incrementi e la coerenza dell'insieme dei match prima e dopo la fusione;
- Frasi `<->` e distanza `<N>`, tombstone e ricostruzione;
- Combinazioni RLS permissive/strict, default deny, `42501` per `WITH CHECK`, verifica dei rami ON CONFLICT/`MERGE`, barriera `LEAKPROOF`, ambito del pattern A e chiave di cache del piano;
- Deduplica delle notifiche, rollback di `SAVEPOINT`, scrittura del log di commit/rollback, isolamento per organizzazione e database, assenza di replay dello storico di avvio, transazioni in commit tardivo, consegna di frame tra core, risveglio di core addormentati, confine di frame `ReadyForQuery('I')`.
