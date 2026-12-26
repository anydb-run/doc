<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/mobile.24.svg" width="100%" alt="Clicca per provare AnyDB, un database distribuito multi-protocollo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB è un database distribuito multiprotocollo scritto interamente in Rust. Si basa su [TiKV](https://github.com/tikv/tikv) key-

Consolida più protocolli su una base unificata di storage distribuito, multi-tenant e metering dei consumi, senza dover mantenere cluster indipendenti per ogni motore. Supporta l'espansione orizzontale fluida fino a decine di milioni di istanze e può gestire milioni di connessioni idle.

Oltre a funzionare come database primario autonomo, AnyDB può essere montato direttamente come replica di un database primario PostgreSQL (PG) o Valkey (Redis) esistente, per backup in siti remoti, offload di analisi in sola lettura e migrazioni incrementali. Le funzionalità equivalenti per MariaDB e Oracle sono ancora nella roadmap.

## Supporto dei protocolli

PostgreSQL e Valkey sono abilitati di default sul lato server e possono essere ridotti tramite feature flag di Cargo. MariaDB e Oracle non fanno parte del set di feature predefinito e vanno attivati esplicitamente. Ogni protocollo ascolta su una porta indipendente e isola il proprio spazio chiave tramite un prefisso configurabile, consentendo a un singolo cluster TiKV di ospitare più istanze AnyDB senza interferenze.

| Protocollo | Porta predefinita | Feature flag | Stato predefinito | Compatibilità e ambito di replica |
| --- | --- | --- | --- | --- |
| PostgreSQL (PG) | `5432` | `pg` | Abilitato | Protocollo PostgreSQL 19 e replica logica bidirezionale basata su `pgoutput` |
| Valkey (Redis) | `6379` | `valkey` | Abilitato | Protocollo Valkey 9.2 (RESP2 di default, upgrade a RESP3 tramite `HELLO 3`), Lua 5.1/funzioni (RESP2 di default, RESP3 abilitato tramite `setresp(3)`) e replica `PSYNC2`/AOF |
| MariaDB (MySQL) | `3306` | `mariadb` | Disabilitato, roadmap | Protocollo MariaDB 13.2 e replica Binlog bidirezionale |
| Oracle (IvorySQL) | `1521` | `oracle` | Disabilitato, roadmap | Semantica, protocollo TNS e flusso di variazioni logiche basati su [IvorySQL](https://github.com/IvorySQL/IvorySQL) |

Test di regressione end-to-end che coprono la compatibilità con i workflow principali delle applicazioni open source e degli strumenti di gestione; dettagli in [compat](https://atomgit.com/anydb/compat).

## Replica e backup in siti remoti

Tramite l'ingestione dei flussi di replica nativi di ciascun protocollo, AnyDB è in grado di sincronizzare i dati come replica senza modificare il database primario esistente né il codice applicativo:

- Backup DR in siti remoti: sottoscrizione delle variazioni del database primario a monte tra data center, con persistenza centralizzata nello stesso cluster TiKV.
- Offload dei carichi in sola lettura e reportistica: gestione di query di business in sola lettura, esportazione di statistiche e prelievo di backup, per ridurre il carico sul database primario di origine.
- Prevenzione dei loop bidirezionali e switchover graduale: utilizzo di identificatori di origine della transazione per prevenire loop di replica, con supporto al confronto di scrittura doppia e alle esercitazioni di switchover durante le migrazioni.

## Multi-tenancy e governance

- Isolamento di organizzazioni e database: supporta identificatori di organizzazione `u64` e identificatori di database `u64`. Un'organizzazione idle consuma circa 1 KB di metadati e non alloca thread dedicati né Region vuoti.
- Scheduling delle connessioni e disidratazione dello stato: binding per core e loop di eventi di rete lock-free grazie a [hio](https://crates.io/crates/hio). Lo stato delle connessioni idle può essere disidratato e sospeso per contenere la baseline di memoria entro limiti ragionevoli.
- Governance dei timeout a quattro livelli: il timeout massimo è determinato dal valore non nullo più piccolo tra i livelli di organizzazione, database, utente e sessione, imponendo un vincolo uniforme su query lenti e transazioni lunghe.
- Metering dei consumi e allocazione dei costi: contabilità in tempo reale di operazioni di lettura/scrittura, di calcolo e di storage per organizzazione, database e utente, a supporto della costruzione di sistemi di fatturazione multi-organizzazione.

## Container di scala ultra-grande e tokenizzazione cinese

- Storage di container di scala di centinaia di milioni: i container Hash, Set, ZSet, List, Stream e Bitmap in Valkey (Redis) vengono scomposti in sub-chiavi versionate e persistiti in TiKV. I container di grandi dimensioni vengono rimossi tramite switch di versione unitamente a una pulizia di sfondo asincrona, mentre il risveglio delle code bloccate è guidato dai flussi di variazione e dalle notifiche inter-core.
- Tokenizzazione cinese e full-text search: sia la ricerca full-text SQL che Valkey Search utilizzano [mcut](https://crates.io/crates/mcut) per la tokenizzazione cinese e [lexf](https://crates.io/crates/lexf) per la normalizzazione lemmatica nella costruzione dell'indice inverso.

## Roadmap: MariaDB e Oracle

La consegna di questo stadio per l'utente comprende PostgreSQL, Valkey e i componenti di base condivisi. I protocolli, i dialetti, le viste di sistema, la replica e le suite di compatibilità per MariaDB e Oracle restano presenti nel codice e nei gate di regressione, ma non fanno parte della release predefinita:

- Le feature Cargo predefinite di `app/srv` e `app/embed` includono solo `pg`, `valkey`, `builtin_all` e `pg_abi`; per costruire con MariaDB o Oracle è necessario attivare esplicitamente la feature `mariadb` o `oracle`.
- Le configurazioni per container e sviluppo locale impostano di default `mariadb.enabled` e `oracle.enabled` a `false`; configurazioni di integrazione dedicate possono riattivarle.
- Le card di lavoro correlate si trovano nella directory `issue/next/`, raggruppate per categoria: suite di compatibilità, gestione, replica, applicazioni di ecosistema e prestazioni. La linea principale attuale non ha ancora assegnato canali di sviluppo paralleli.
- `./test.sh` e `./sh/clippy.sh` utilizzano ancora `--all-features`, pertanto i test esistenti per entrambi i motori fungono da gate di regressione e non da criterio di accettazione corrente.

Per riattivarli è necessario prima completare i backlog P0/P1 di PostgreSQL, Valkey e dei componenti di base condivisi, fornire almeno un percorso di accettazione con applicazioni reali riproducibile e verificare che non occupino nuovamente l'esecutore condiviso o i percorsi di protocollo.

## Struttura dei moduli

| Directory | Responsabilità |
| --- | --- |
| `core/` | Tipi protocol-agnostic, codifica/decodifica frame, codifica aritmetica, serializzazione tuple, strutture di base per full-text e valutazione di espressioni vettorizzate |
| `net/` | Primitivi di rete condivisi tra protocolli e assemblaggio degli ascoltatori |
| `kv/` | Layer di trasporto gRPC per TiKV, coprocessor, controllo del traffico, handle dei Keyspace e coordinamento transazionale |
| `engine/` | Metadati del catalogo, AutoID, indici, storage transazionale, DDL online, partizionamento, full-text search, catalogo delle organizzazioni, metering dei consumi e change data capture |
| `sql/` | Dialecti SQL, rappresentazione intermedia, ottimizzazione del piano, esecutore, macchina virtuale e trigger |
| `db/pg/` | Protocollo PostgreSQL, parsing, binding, accesso di rete, motore, viste di sistema e replica logica |
| `db/valkey/` | Protocollo Valkey, archiviazione, server, replica, code, Lua, JSON e ricerca |
| `db/mariadb/`, `db/oracle/` | Protocolli e implementazioni di MariaDB e Oracle previsti nella roadmap |
| `plugin/` | Plugin di estensione integrati e adattatori compatibili con l'ABI C di PG |
| `app/` | Runtime incorporato, daemon di servizio, interfacce di gestione e strumenti da riga di comando |
| `dev/` | Stub di test e runtime di supporto per lo sviluppo |
| `tests/` | Casi di test per la valutazione della compatibilità del nucleo e la verifica end-to-end |

## Avvio rapido con i container

Clonare il repository autonomo [container deployment di AnyDB](https://github.com/anydb-run/docker) per avviare con un solo comando un cluster di dimostrazione oppure un ambiente di sviluppo locale con console integrata:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster minimale del nucleo (dati persistenti montati in ./data/pd e ./data/tikv)
./up.js

# Oppure avviare l'ambiente di sviluppo locale con un solo comando, che include le console pgAdmin 4 e phpMyAdmin accessibili senza password
./dev.js
```

Per le reti nella Cina continentale, è possibile sostituire l'indirizzo con quello di AtomGit `https://atomgit.com/anydb/docker.git`; per maggiori informazioni sulle opzioni di configurazione e sui parametri, consultare [docker](https://atomgit.com/anydb/docker).

## Compilazione ed esecuzione

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Esecuzione dei test

Nella directory radice del repository, eseguire `./test.sh` per abilitare tutte le funzionalità, eseguire i test di routine e riepilogare gli elementi falliti. Durante lo sviluppo, usare `-p` per selezionare i pacchetti e `--test` per selezionare i gruppi di test, evitando di compilare test non pertinenti. Alla fine è possibile aggiungere un frammento con il nome del caso di test.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

I casi di test relativi a permessi, comandi, rete, pipeline e archiviazione di Valkey si trovano rispettivamente in `access`, `command`, `network`, `pipeline` e `storage`. Inserire i nuovi casi di test nella directory corrispondente e registrare il modulo in `main.rs`. I test che richiedono un allocatore globale indipendente devono essere compilati separatamente.

L'interfaccia di gestione dispone di uno spazio di lavoro autonomo: eseguire `./app/admin/test.sh` per verificare i permessi locali e le operazioni di lettura/scrittura relative all'utilizzo. Aggiungendo `--all` è possibile verificare contemporaneamente l'apertura effettiva del database, i gruppi di calcolo e il processo di misurazione; è necessario prima compilare `anydbd`.

### Configurazione

I file di configurazione utilizzano il formato [NestedText](https://nestedtext.org/) e vengono analizzati da [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace_prefix: anydb
auto_create_keyspace: true
node_id: 1
worker_core_cnt: 4
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: disabled
pg:
  enabled: true
  plain_listen: 127.0.0.1:5432
mariadb:
  enabled: false
oracle:
  enabled: false
valkey:
  enabled: true
  plain_listen: 127.0.0.1:6379
  inline_value_max_byte: 1024
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace_prefix`: prefisso dello spazio delle chiavi API v2 condiviso tra i vari motori.
- `node_id`: identificativo univoco a livello globale per il nodo di calcolo.
- `auto_create_keyspace`: se lo spazio delle chiavi non esiste, se debba essere creato automaticamente tramite PD.
- `worker_core_cnt`: numero di core di lavoro. Il sistema assegnerà automaticamente un core aggiuntivo per le infrastrutture, destinato a CDC e GC.
- `admin_listen`: indirizzo di ascolto per l'interfaccia di gestione e le metriche di monitoraggio.
- `default_org_timeout`: modello di timeout predefinito per le organizzazioni di nuova creazione, espresso in millisecondi (`0` indica assenza di limite).
- `tls_mode`: modalità di sicurezza del trasporto; sono supportati `disabled`, `allow` e `require`. Per gli ultimi due è necessario configurare contemporaneamente `tls_cert` e `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: sezioni di configurazione indipendenti per ciascun motore; `enabled` controlla l'abilitazione dell'ascolto, mentre `plain_listen` configura l'indirizzo di ascolto in chiaro.
- `valkey.inline_value_max_byte`: limite massimo per la memorizzazione inline dei valori; superato tale limite, i valori vengono trasferiti al percorso frammentato.
- `tikv.pd_endpoint_li`: elenco separato da virgole degli indirizzi dei nodi PD.

## Precompilazione del rilascio e build multi-piattaforma

Ogni volta che viene pushato un tag `pg-v*`, il workflow compila in modo concorrente, all'interno di un contenitore Linux, i pacchetti di rilascio per i sei target di Linux, macOS e Windows (MSVC) (`anydb.pg-<os>-<arch>.tar.zst` e `SHA256SUMS.txt`) e li pubblica su GitHub Releases.

Flusso di precompilazione, verifica e rilascio in un clic a livello locale:

```bash
# Compilazione incrociata locale via Docker e verifica di tutti i target (di default utilizza le origini immagini in ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Anteprima o esecuzione del rilascio in un clic (aggiorna VERSION, commit, tag e push su GitHub tramite SSH)
./dist.js --dry-run
./dist.js
```

Per le variabili d'ambiente stratificate (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), gli aggiornamenti periodici delle immagini e la descrizione degli script del workflow, consultare [Rilascio multi-piattaforma e integrazione continua](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Per i risultati dei test di stress prestazionali e dei confronti, consultare [bench](https://atomgit.com/anydb/bench).
