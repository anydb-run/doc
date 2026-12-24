# anydb_catalog

Il catalogo a `u64` illimitato di anydb, il layout fisico a binario unico `phys_table_id` e l'invalidazione in millisecondi.

Lo spazio di nomi a quattro livelli `OrgId -> DatabaseId -> SchemaId -> TableId` non ha un limite superiore; i metadati sono conservati nelle tabelle di sistema riservate con `phys_table_id` compreso in `1..=1023`, con point query on-demand su singoli oggetti; la memoria residente dipende solo dal numero di tabelle hot.


## Utilizzo

```rust
use anydb_catalog::{CatalogCache, TableMeta};

fn cached(cache: &CatalogCache, meta: TableMeta) -> usize {
  cache.put(meta);
  cache.len()
}
```

Gli identificatori globali sono assegnati in modo unificato da `anydb_autoid::SysIdAllocator`; il livello del catalogo non detiene più allocatori locali.

## Interfaccia

### Spazi di nomi e tabelle di sistema

- `SYS_META_DB`, `SYS_META_SCHEMA`, `SYS_META_OBJ`: righe di point query organizzate su `(org, database, schema, table)`.
- `SYS_META_OID`: ricerca inversa `(org, database, oid) -> obj_key`; l'intervallo `1..=16383` è riservato in modo fisso agli oggetti di bootstrap integrati; gli oggetti utente iniziano da `16384`.
- L'intervallo dei metadati CDC è `[SYS_META_DB, 64)`, comprendente database, schemi, oggetti, OID inversi, tabelle dei ruoli e tabelle di sistema delle organizzazioni; `meta_stream_range` usa il prefisso di tabella a nove byte come confine, coprendo contemporaneamente lo spazio righe `_r` e lo spazio indici `_i`.
- Le tabelle di coordinamento si trovano in `[64, 71]`: `SYS_SCHEMA_VER=64`, `SYS_SCHEMA_DIFF=65`, `SYS_NODE_LEASE=66`, `SYS_DDL_LEASE=67`, `SYS_ADVISORY_LOCK=68`, `SYS_SUB_LEASE=69`, `SYS_CANCEL_SIGNAL=70`, `SYS_CONN_LEASE=71`; il `SYS_SSI_EPOCH=72` ad alta frequenza. Nessuna di queste entra nel flusso CDC dei metadati.
- La zona di sistema non CDC `[128, 1024)`: `SYS_STATS=132`, `SYS_AUTOID=133`, `SYS_GC_TASK=134`, `SYS_HNSW_INTENT=135`, `SYS_USAGE_RAW_HOURLY=198`, `SYS_USAGE_DB_SUMMARY=201`, `SYS_USAGE_META_LEDGER=202`, `SYS_USAGE_USER_SUMMARY=203`, `SYS_USAGE_ORG_SUMMARY=204`, `SYS_USAGE_TABLE_END=205`; `is_system_key` copre l'intero intervallo, la codifica/decodifica delle chiavi termina con `org_id_be || db_id_be || ... || node_id`, con supporto per aggiornamenti per nodo senza lock.
- `SYS_AUTOID`: watermark della finestra autoincrementale, con chiave `(org, database, seq)`; `autoid_org_prefix` / `autoid_org_end` forniscono l'intervallo esatto per la pulizia per organizzazione.
- `SYS_GC_LEASE`: lease del coordinatore GC per Keyspace. Il detentore è un identificatore di processo univoco a 128 bit; il tempo di scadenza è espresso in millisecondi fisici del TSO di PD; `Catalog::acquire_gc_lease` completa con lo stesso `start_ts` la lettura, il controllo di scadenza e la scrittura CAS; il caso di assenza passa per `Assertion::NotExist`.
- `SYS_NODE_LEASE`: heartbeat del nodo, che registra il numero del nodo, il detentore del lease, la versione dello schema applicata e il `start_ts` della transazione attiva più antica.

Tutte le tabelle di sistema seguono il formato `b't' || encode_i64(id) || b"_r"` e possono usare direttamente transazioni TiKV, Row v2 e CDC. I livelli del catalogo e dell'autoincremento condividono lo stesso kernel di commit: quando la zona è singola e il numero di chiavi non supera il limite, si tenta un commit a una fase; se si incontra `already_committed_ts`, la richiesta è direttamente riuscita; quando il commit a una fase è pendente, si esegue una sola sondatura in lettura dello stato della chiave primaria; dopo l'ingresso nella seconda fase non vengono più inviati rollback sulle chiavi secondarie.

### Layout fisico a binario unico `phys_table_id`

- Tabelle fisiche, schemi, viste, sequenze, OID, numeri di riga, numeri di documento GIN, numeri di task GC e numeri di job DDL sono assegnati in modo unificato dalla finestra monotona senza stato di `anydb_autoid`; tutti i nodi di calcolo condividono la stessa riga di watermark.

### Cache e invalidazione

- `BoundedLru`: slot di `hio_slab::Slab` più lista doppiamente incrociata intrusiva; hit, inserimento ed espulsione sono tutti O(1); la tabella degli slot e l'indice crescono on-demand; al reclamation di memoria inattiva si potano i contenitori e si rilascia.
- `CatalogCache` memorizza `Rc<TableMeta>` ed estensioni di dialetto, con hit a copia zero; `get_cached` restituisce direttamente l'entry condivisa.
- `CatalogInvalidation`: messaggio `Copy` contenente solo cinque `u64`, trasmissibile in broadcast inter-nucleo tramite la mesh di `hio`; `table_id == 0` indica lo svuotamento dell'intera cache, mentre gli altri valori espulso solo la tabella di destinazione. `apply_invalidation` usa solo un riferimento `&self`.
- `MetaStream::invalidation`: proietta gli eventi CDC nell'intervallo di metadati a nove byte in messaggi di invalidazione; le chiavi non di metadati vengono saltate a allocazione zero.

### Modello dei metadati

- `ColumnMeta`: `col_id >= 1`; `default_val` supporta l'aggiunta di colonne con scrittura zero in Row v2; `attgenerated` distingue colonne normali, generate con storage e generate virtuali.
- `ConstraintMeta`: supporta i vincoli `NOT NULL` di primo livello in PostgreSQL 17+ (`contype = 'n'`) nonché `conenforced` e `conperiod`.
- `IndexMeta`: conserva i byte dell'espressione ordinale, `nulls_not_distinct`, le colonne `INCLUDE` e lo stato online.
- `OrgMeta`: `timeout_ceiling` è l'autorità di livello superiore dell'organizzazione; `max_conn` limita il numero di connessioni dell'organizzazione (`0` indica illimitato); `require_tls` impone TLS a livello di organizzazione.
- `DatabaseMeta`: oltre al nome del database, al proprietario e alle informazioni di collazione, vengono aggiunti `timeout_ceiling` e `max_conn`; in fase di scrittura non devono essere più ampi rispetto all'organizzazione di appartenenza.
- `RoleMeta`: memorizzato per `(org_id, role_id)` con indice di nome su `(org_id, name)`; include `scope`, `allowed_db_id`, flag di login e di creazione database/ruolo/audit/replicazione, `conn_limit`, `rolvaliduntil`, sottocampi di verifica SCRAM e `timeout_ceiling`. Organizzazioni diverse possono ciascuna possedere ruoli omonimi come `app` o `readonly`.
- `Catalog::update_org` / `update_database` / `create_role` / `alter_role` / `drop_role` / `get_role` / `get_role_by_name` / `list_role_li`: in fase di scrittura verifica che il livello figlio non superi l'organizzazione; in caso di sforamento restituisce SQLSTATE `42501`, per ruolo omonimo nella stessa organizzazione restituisce `42710`; la creazione e la rinomina garantiscono l'unicità dell'indice di nome tramite asserzione di inassenza, mentre eliminazione e rinomina mantengono l'indice di nome in modo sincrono.
- `TableMeta.tier_policy`: stratificazione caldo/freddo e strategia di scrittura, predefinito `HOT_ONLY`.
- `DatabaseMeta`: completa i campi `db_id`, `owner_role_id`, `datlocale`, `datlocprovider`, `encoding`, `collate`, `ctype`.
- La codifica prevede un unico formato canonico compatto: campi core fissi seguiti da una coda TLV facoltativa per dialetto. Le colonne di tipo array conservano simultaneamente sia la rappresentazione concreta `*Array` sia quella `AnyArray + elem_type`; `elem_type` garantisce un round-trip senza perdite.
- Tutte le operazioni di scrittura composita completano la lettura di verifica e la pre-scrittura entro lo stesso `start_ts`; `register_table` registra il watermark di invalidazione osservato prima della scrittura e, dopo il commit, ripopola la cache in base alla freschezza.
