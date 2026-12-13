# AnyDB

AnyDB è un database distribuito multi-protocollo scritto interamente in Rust, basato su storage key-value [TiKV](https://github.com/tikv/tikv) e pianificazione senza lock per core, nativamente compatibile con i protocolli PostgreSQL (PG), MariaDB (MySQL), Oracle (IvorySQL) e Valkey (Redis).

Unifica più protocolli su un'unica infrastruttura di storage distribuito, multi-tenant e metering, eliminando la necessità di gestire cluster separati per ogni motore; supporta inoltre uno scaling orizzontale fluido fino a decine di milioni di istanze e la gestione di milioni di connessioni inattive.

Oltre a funzionare come database primario autonomo, AnyDB può essere montato direttamente come replica di un database primario esistente PostgreSQL (PG), MariaDB (MySQL), Oracle o Valkey (Redis), per backup geografici, traffico di analisi in sola lettura e migrazioni progressive.

## Supporto dei protocolli

Il server abilita di default tutti i protocolli, con possibilità di ridurli tramite feature flag di Cargo; ogni protocollo ascolta su una porta dedicata e isola il proprio Keyspace tramite un prefisso configurabile, consentendo a un singolo cluster TiKV di ospitare più istanze AnyDB senza interferenze.

| Protocollo | Porta predefinita | Feature flag | Compatibilità e ambito di replica |
| --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Protocollo PostgreSQL 19 e replica logica bidirezionale con `pgoutput` |
| MariaDB(MySQL) | `3306` | `mariadb` | Protocollo MariaDB 11.8 e replica bidirezionale del Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Semantica di riferimento a [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocollo TNS e flusso di modifiche logiche |
| Valkey(Redis) | `6379` | `valkey` | Protocollo Valkey 9.2 (RESP2 di default, con aggiornamento a RESP3 tramite `HELLO 3`), Lua 5.1/Function (RESP2 di default, con abilitazione di RESP3 tramite `setresp(3)`) e replica `PSYNC2`/AOF |

I test di regressione end-to-end sulla compatibilità del flusso principale, delle applicazioni open source e degli strumenti di gestione si trovano in [compat](https://atomgit.com/anydb/compat).

## Replica secondaria e backup geografico

Grazie all'accesso ai flussi di replica nativi di ciascun protocollo, AnyDB può sincronizzare i dati come replica secondaria senza modificare la replica primaria esistente né il codice applicativo:

- Backup di disaster recovery geografico: sottoscrizione delle modifiche della replica primaria upstream da più data center, con persistenza centralizzata nello stesso cluster TiKV.
- Smistamento del traffico in sola lettura e reportistica: gestione delle query in sola lettura, dell'esportazione di statistiche e del recupero dei backup, riducendo il carico sulla replica primaria di origine.
- Prevenzione bidirezionale dei loop e commutazione graduale: identificazione dell'origine delle transazioni per evitare la replica a loop, con supporto al confronto tramite doppia scrittura e alle esercitazioni di commutazione durante la migrazione.

## Multi-tenancy e governance

- Isolamento tra tenant e database: supporta identificatori di tenant e database a livello `u64`; i tenant inattivi occupano solo circa 1 KB di metadati, senza assegnare thread dedicati o Region vuoti.
- Scheduling delle connessioni e disidratazione: basato su [hio](https://crates.io/crates/hio), implementa il binding per core e un event loop di rete lock-free; lo stato delle connessioni inattive può essere disidratato e messo in pausa per controllare il livello minimo di memoria.
- Governance dei timeout a quattro livelli: per tenant, database, utente e sessione, si adotta il minimo valore non nullo come limite massimo del timeout, applicando vincoli uniformi a query lente e transazioni lunghe.
- Ripartizione dei costi in base all'utilizzo: statistiche in tempo reale di lettura/scrittura, calcolo e archiviazione per tenant, database e utente, per facilitare la creazione di un sistema di fatturazione multi-tenant.

## Container su larga scala e segmentazione del cinese

- Archiviazione di container su scala di centinaia di milioni: Hash, Set, ZSet, List, Stream e Bitmap in Valkey(Redis) vengono suddivisi in sottochiavi versionate e archiviati in TiKV; l'eliminazione di container di grandi dimensioni avviene tramite cambio di versione e pulizia asincrona in background, mentre le code a blocco vengono risvegliate tramite il flusso di modifiche e la notifica inter-core.
- Segmentazione del cinese e ricerca full-text: la ricerca full-text SQL e la ricerca di Valkey condividono [mcut](https://crates.io/crates/mcut) per la segmentazione e [lexf](https://crates.io/crates/lexf) per la normalizzazione lessicale, per la costruzione di indici invertiti.

## Struttura dei moduli

| Directory | Responsabilità |
| --- | --- |
| `core/` | Tipi indipendenti dal protocollo, codifica aritmetica, serializzazione di tuple e valutazione di espressioni vettoriali |
| `codec/` | Codifica binaria e strumenti di code generation |
| `kv/` | Livello di trasporto gRPC di TiKV, flow control, handle del Keyspace e coordinamento delle transazioni |
| `engine/` | Metadati del catalogo, AutoID, indici, storage delle transazioni, DDL online, partizionamento e ricerca full-text |
| `pg/` | Protocollo di linea PostgreSQL, accesso di rete, SPI, replica logica e server |
| `sql/` | Parsing SQL, ottimizzatore, generazione del piano di esecuzione, viste di sistema, linguaggio procedurale e trigger |
| `plugin/` | Plugin di estensione integrati e adattamento per la compatibilità con l'ABI C di PG |
| `app/` | Runtime embedded, daemon di servizio e strumenti da riga di comando |
| `tests/` | Valutazione della compatibilità principale e casi di verifica end-to-end |

## Avvio rapido del container

Clona il repository indipendente [di distribuzione container AnyDB](https://github.com/anydb-run/docker) per provare con un solo clic un cluster di dimostrazione o un ambiente di sviluppo locale con console integrata:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster di dimostrazione minimo (dati persistiti in ./data/pd e ./data/tikv)
mkdir -p data/pd data/tikv && docker compose up -d

# Oppure avvia un ambiente di sviluppo locale con un solo clic e console pgAdmin senza password
cd dev && ./up.js
```

Per le reti in Cina è possibile utilizzare l'indirizzo AtomGit `https://atomgit.com/anydb/docker.git`; per ulteriori configurazioni e descrizioni dei parametri, consulta [docker](https://atomgit.com/anydb/docker).

## Compilazione ed esecuzione

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
./test.sh
```

I file di configurazione utilizzano il formato [NestedText](https://nestedtext.org/) (analizzato da [serde_nt](https://crates.io/crates/serde_nt)):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nome del Keyspace per l'API v2.
- `auto_create_keyspace`: indica se creare automaticamente il Keyspace tramite PD quando non esiste.
- `worker_core_cnt`: numero di core di lavoro; viene inoltre allocato automaticamente 1 core infrastrutturale per CDC e GC.
- `plain_listen`: indirizzo di ascolto per il servizio in chiaro.
- `admin_listen`: indirizzo di ascolto per il pannello di gestione e le metriche di monitoraggio.
- `default_tenant_timeout`: template di timeout predefinito per i nuovi tenant (in millisecondi; `0` indica nessun limite).
- `tls_mode`: modalità di sicurezza del trasporto; supporta `disabled`, `allow`, `require`.
- `tikv.pd_endpoint_li`: elenco di indirizzi dei nodi PD separati da virgole.

I risultati dei test di carico e dei confronti sono disponibili in [bench](https://atomgit.com/anydb/bench).
