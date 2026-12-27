<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/it/mobile.24.svg" width="100%" alt="Fai clic per provare AnyDB, il database distribuito multiprotocollo" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB è un database multiprotocollo interamente sviluppato in Rust, costruito su un'interfaccia di storage chiave-valore unificata, un runtime condiviso senza lock su singolo core e un engine di storage locale ad alta densità.

Consolida diversi protocolli su un motore di storage unificato, con fondamenta di multi-tenancy e misurazione dell'utilizzo, eliminando la necessità di gestire istanze indipendenti per ogni engine. Supporta la scalabilità graduale e la sospensione in stato di disidratazione di milioni di connessioni inattive.

Oltre a funzionare come database primario autonomo, AnyDB può essere montato direttamente come replica di un database primario PostgreSQL (PG) o Valkey (Redis) esistente, per backup in siti remoti, offload di analisi in sola lettura e migrazioni incrementali. Le funzionalità equivalenti per MariaDB e Oracle sono ancora nella roadmap.

## Supporto dei protocolli

PostgreSQL e Valkey sono abilitati di default sul lato server e possono essere rimossi in base alle necessità tramite feature flag di Cargo. MariaDB e Oracle non fanno parte dell'insieme di feature predefinito e richiedono un'abilitazione esplicita. Ogni protocollo ascolta su una porta indipendente e viene isolato tramite prefissi di key space sul proprio intervallo dati dedicato, consentendo alla stessa istanza di ospitare più workspace senza interferenze.

- PostgreSQL (`pg`, abilitato di default, porta predefinita `5432`): protocollo PostgreSQL 19 e replica logica bidirezionale basata su `pgoutput`.
- Valkey (`valkey`, abilitato di default, porta predefinita `6379`): protocollo Valkey 9.2 (RESP2 di default, upgrade a RESP3 tramite `HELLO 3`), Lua 5.1/funzioni (RESP2 di default, RESP3 abilitato tramite `setresp(3)`) e replica `PSYNC2`/AOF.
- MariaDB (`mariadb`, disabilitato di default, in roadmap, porta predefinita `3306`): protocollo MariaDB 13.2 e replica Binlog bidirezionale.
- Oracle (`oracle`, disabilitato di default, in roadmap, porta predefinita `1521`): semantica basata su [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocollo TNS e flusso di modifiche logiche.

Test di regressione end-to-end che coprono la compatibilità con i workflow principali delle applicazioni open source e degli strumenti di gestione; dettagli in [compat](https://atomgit.com/anydb/compat).

## Replica e backup in siti remoti

Tramite l'ingestione dei flussi di replica nativi di ciascun protocollo, AnyDB è in grado di sincronizzare i dati come replica senza modificare il database primario esistente né il codice applicativo:

- Backup di disaster recovery su sito remoto: sottoscrizione delle modifiche del primary upstream cross-datacenter e loro persistenza nello storage chiave-valore unificato.
- Offload dei carichi in sola lettura e reportistica: gestione di query di business in sola lettura, esportazione di statistiche e prelievo di backup, per ridurre il carico sul database primario di origine.
- Prevenzione dei loop bidirezionali e switchover graduale: utilizzo di identificatori di origine della transazione per prevenire loop di replica, con supporto al confronto di scrittura doppia e alle esercitazioni di switchover durante le migrazioni.

## Multi-tenancy e governance

- Isolamento tra organizzazioni e database: supporta identificatori di organizzazione `u64` e identificatori di database `u64`. Un'organizzazione inattiva consuma circa 1 KB di metadati e non alloca thread dedicati né aree vuote.
- Scheduling delle connessioni e disidratazione dello stato: binding per core e loop di eventi di rete lock-free grazie a [hio](https://crates.io/crates/hio). Lo stato delle connessioni idle può essere disidratato e sospeso per contenere la baseline di memoria entro limiti ragionevoli.
- Governance dei timeout a quattro livelli: il timeout massimo è determinato dal valore non nullo più piccolo tra i livelli di organizzazione, database, utente e sessione, imponendo un vincolo uniforme su query lenti e transazioni lunghe.
- Metering dei consumi e allocazione dei costi: contabilità in tempo reale di operazioni di lettura/scrittura, di calcolo e di storage per organizzazione, database e utente, a supporto della costruzione di sistemi di fatturazione multi-organizzazione.

## Container di scala ultra-grande e tokenizzazione cinese

- Storage per centinaia di milioni di container: i container Hash, Set, ZSet, List, Stream e Bitmap di Valkey (Redis) vengono suddivisi in sotto-chiavi versionate e memorizzati nello storage chiave-valore. I container di grandi dimensioni vengono eliminati tramite commutazione di versione combinata a pulizia asincrona in background, mentre il risveglio delle code bloccanti è guidato dal flusso di modifiche e dalle notifiche tra i core.
- Tokenizzazione cinese e full-text search: sia la ricerca full-text SQL che Valkey Search utilizzano [mcut](https://crates.io/crates/mcut) per la tokenizzazione cinese e [lexf](https://crates.io/crates/lexf) per la normalizzazione lemmatica nella costruzione dell'indice inverso.

## Roadmap: MariaDB e Oracle

La consegna di questo stadio per l'utente comprende PostgreSQL, Valkey e i componenti di base condivisi. I protocolli, i dialetti, le viste di sistema, la replica e le suite di compatibilità per MariaDB e Oracle restano presenti nel codice e nei gate di regressione, ma non fanno parte della release predefinita:

- Le feature Cargo predefinite di `app/srv` e `app/embed` includono solo `pg`, `valkey`, `builtin_all` e `pg_abi`; per costruire con MariaDB o Oracle è necessario attivare esplicitamente la feature `mariadb` o `oracle`.
- Le configurazioni per container e sviluppo locale impostano di default `mariadb.enabled` e `oracle.enabled` a `false`; configurazioni di integrazione dedicate possono riattivarle.
- Le card di lavoro correlate si trovano nella directory `issue/next/`, raggruppate per categoria: suite di compatibilità, gestione, replica, applicazioni di ecosistema e prestazioni. La linea principale attuale non ha ancora assegnato canali di sviluppo paralleli.
- `./test.sh` e `./sh/clippy.sh` utilizzano ancora `--all-features`, pertanto i test esistenti per entrambi i motori fungono da gate di regressione e non da criterio di accettazione corrente.

Per riattivarli è necessario prima completare i backlog P0/P1 di PostgreSQL, Valkey e dei componenti di base condivisi, fornire almeno un percorso di accettazione con applicazioni reali riproducibile e verificare che non occupino nuovamente l'esecutore condiviso o i percorsi di protocollo.

## Struttura dei moduli

- `core/`: tipi di base indipendenti dal protocollo, codifica aritmetica, serializzazione di tuple, strutture di base per la ricerca full-text e valutazione vettoriale di espressioni.
- `net/`: primitive di rete condivise tra protocolli e assemblaggio di listener.
- `kv/`: interfaccia di storage unificata (`spi`), formati compatti, engine LSM locale, transazioni MVCC, instradamento a sharding, RPC e compressione asincrona.
- `engine/`: metadati del directory, AutoID, indici, storage transazionale, DDL online, partizionamento, ricerca full-text, directory organizzazioni, misurazione dell'utilizzo e change data capture.
- `sql/`: dialetti SQL, rappresentazione intermedia, ottimizzazione del piano, esecutore, macchina virtuale e trigger.
- `db/pg/`: protocollo PostgreSQL, parsing, binding, accesso di rete, engine, viste di sistema e replica logica.
- `db/valkey/`: protocollo Valkey, storage, server, replica, code, Lua, JSON e ricerca.
- `db/mariadb/`, `db/oracle/`: protocolli e implementazioni MariaDB e Oracle in roadmap.
- `plugin/`: plugin di estensione integrati e adattatore compatibile con PG C ABI.
- `app/`: runtime integrato, demone di servizio, interfaccia di gestione e strumenti da riga di comando.
- `dev/`: doppioni di test e runtime di supporto per lo sviluppo.
- `tests/`: test di valutazione di compatibilità del core e test di verifica end-to-end.

## Avvio rapido con i container

Clona il [repository di deploy in container per AnyDB](https://github.com/anydb-run/docker) indipendente per avviare con un clic un ambiente di sviluppo locale single-node o con console integrata:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Servizio single-node minimo (mount di persistenza dati in ./data/anydb)
./up.js

# Oppure avvio tramite l'ambiente di sviluppo locale one-click, che include console pgAdmin 4, phpMyAdmin e DbGate senza password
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
```

- `keyspace_prefix`: prefisso di key space condiviso tra tutti gli engine.
- `node_id`: identificativo nodo globalmente univoco.
- `auto_create_keyspace`: se il key space non esiste, se crearlo automaticamente.
- `worker_core_cnt`: numero di core di lavoro. Il sistema assegnerà automaticamente un core aggiuntivo per le infrastrutture, destinato a CDC e GC.
- `admin_listen`: indirizzo di ascolto per l'interfaccia di gestione e le metriche di monitoraggio.
- `default_org_timeout`: modello di timeout predefinito per le organizzazioni di nuova creazione, espresso in millisecondi (`0` indica assenza di limite).
- `tls_mode`: modalità di sicurezza del trasporto; sono supportati `disabled`, `allow` e `require`. Per gli ultimi due è necessario configurare contemporaneamente `tls_cert` e `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: sezioni di configurazione indipendenti per ciascun motore; `enabled` controlla l'abilitazione dell'ascolto, mentre `plain_listen` configura l'indirizzo di ascolto in chiaro.
- `valkey.inline_value_max_byte`: limite massimo per la memorizzazione inline dei valori; superato tale limite, i valori vengono trasferiti al percorso frammentato.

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
