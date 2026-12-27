<p align="center">
  <a href="https://anydb.run">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg#still" />
      <source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg#still" />
      <source media="(min-width: 900px)" srcset="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/wide.34.svg" />
      <img src="https://cdn.jsdmirror.com/gh/anydb-run/.github@95af260/out/en/mobile.24.svg" width="100%" alt="Clicca per provare il database distribuito multi-protocollo AnyDB" />
    </picture>
  </a>
</p>

# AnyDB

AnyDB è un database multi-protocollo scritto interamente in Rust, costruito su un'interfaccia unificata di archiviazione chiave-valore, un runtime single-core condiviso e senza lock e un motore di archiviazione locale ad alta densità.

Integra più protocolli su un motore di archiviazione unificato, con supporto al multi-tenancy e alla misurazione dell'utilizzo, eliminando la necessità di mantenere istanze separate per motori diversi. Supporta una scalabilità fluida e la sospensione disidratata di milioni di connessioni inattive.

Oltre a funzionare come database primario autonomo, AnyDB può anche essere montato direttamente come replica di un database primario PostgreSQL (PG) o Valkey (Redis) esistente per backup off-site, scaricamento di analisi in sola lettura e migrazione incrementale. Funzionalità equivalenti per MariaDB e Oracle sono ancora in programma.

## Supporto dei protocolli

PostgreSQL e Valkey sono abilitati di default sul server e possono essere rimossi su richiesta tramite flag delle feature di Cargo. MariaDB e Oracle non fanno parte del set di feature predefinito e devono essere abilitati esplicitamente. Ogni protocollo ascolta sulla propria porta e isola il proprio intervallo di dati dedicato tramite prefissi dello keyspace, consentendo a una singola istanza di ospitare più workspace senza interferenze.

- PostgreSQL (`pg`, abilitato di default, porta predefinita `5432`): protocollo PostgreSQL 19 e replicazione logica bidirezionale basata su `pgoutput`.
- Valkey (`valkey`, abilitato di default, porta predefinita `6379`): protocollo Valkey 9.2 (RESP2 di default, aggiornato a RESP3 tramite `HELLO 3`), Lua 5.1/function (RESP2 di default, RESP3 abilitato tramite `setresp(3)`) e replicazione `PSYNC2`/AOF.
- MariaDB (`mariadb`, disabilitato di default, in programma, porta predefinita `3306`): protocollo MariaDB 13.2 e replicazione Binlog bidirezionale.
- Oracle (`oracle`, disabilitato di default, in programma, porta predefinita `1521`): semantica basata su [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocollo TNS e flussi di modifiche logiche.

Test di regressione end-to-end che coprono la compatibilità con i flussi di lavoro principali delle applicazioni open source e degli strumenti di gestione; per i dettagli, consultare [compat](https://atomgit.com/anydb/compat).

## Replicazione e backup off-site

Ingestendo i flussi di replicazione nativi di ciascun protocollo, AnyDB può sincronizzare i dati come replica senza modificare i database primari esistenti né il codice applicativo:

- Backup per il disaster recovery tra data center: iscriversi alle modifiche sui database primari upstream distribuiti tra data center e persistere tali modifiche nel key-value store unificato.
- Sgravio per letture sole e reporting: gestire le query aziendali in sola lettura, le esportazioni di statistiche e i pull di backup per ridurre il carico sul primario sorgente.
- Prevenzione di loop bidirezionali e cutover graduale: utilizzare gli identificatori di origine delle transazioni per prevenire loop di replicazione, supportando il confronto dual-write e le esercitazioni di cutover durante la migrazione.

## Multi-tenancy e governance

- Isolamento di organizzazioni e database: supporta identificatori di organizzazione `u64` e identificatori di database `u64`. Un'organizzazione inattiva consuma circa 1 KB di metadati e non alloca thread o arene dedicate.
- Pianificazione delle connessioni e disidratazione dello stato: il binding per core e i loop di eventi di rete senza lock sono implementati tramite [hio](https://crates.io/crates/hio). Lo stato delle connessioni inattive può essere disidratato e sospeso per mantenere la baseline di memoria entro limiti ragionevoli.
- Governance dei timeout a quattro livelli: il valore non nullo più piccolo tra i livelli di organizzazione, database, utente e sessione funge da tetto massimo per i timeout, imponendo un vincolo uniforme su query lente e transazioni di lunga esecuzione.
- Misurazione dell'utilizzo e allocazione dei costi: l'utilizzo per letture/scritture, calcolo e archiviazione viene tracciato in tempo reale per organizzazione, database e utente, facilitando i sistemi di fatturazione multi-organizzazione.

## Container ultra-grandi e segmentazione di parole cinesi

- Archiviazione di container su scala di centinaia di milioni: i container Hash, Set, ZSet, List, Stream e Bitmap in Valkey (Redis) vengono scomposti in sottochiavi versionate e archiviati nel key-value store. I container di grandi dimensioni vengono eliminati tramite il cambio di versione combinato con una pulizia asincrona in background, mentre le risvegliate delle code bloccanti sono gestite da flussi di modifiche e notifiche inter-core.
- Segmentazione di parole cinesi e ricerca full-text: sia la ricerca full-text SQL sia Valkey Search utilizzano [mcut](https://crates.io/crates/mcut) per la segmentazione di parole cinesi e [lexf](https://crates.io/crates/lexf) per la lemmatizzazione, al fine di costruire indici invertiti.

## Roadmap: MariaDB & Oracle

Lo scope di consegna rivolto all'utente per questa fase include PostgreSQL, Valkey e le infrastrutture condivise. I protocolli, i dialetti, le viste di sistema, la replicazione e le suite di compatibilità per MariaDB e Oracle rimangono nel codice e nei gate di test di regressione, ma non sono inclusi nella distribuzione predefinita:

- Le feature predefinite di Cargo per `app/srv` e `app/embed` includono solo `pg`, `valkey`, `builtin_all` e `pg_abi`; per compilare MariaDB o Oracle è necessario abilitare esplicitamente la feature `mariadb` o `oracle`.
- Le configurazioni per container e sviluppo locale impostano di default `mariadb.enabled` e `oracle.enabled` su `false`; i profili di integrazione dedicati possono riabilitarli.
- Le task card correlate si trovano in `issue/next/`, raggruppate per categorie quali suite di compatibilità, amministrazione, replicazione, applicazioni dell'ecosistema e prestazioni. Nessuna traccia di sviluppo parallela è stata loro assegnata sulla linea principale attuale.
- `./test.sh` e `./sh/clippy.sh` utilizzano ancora `--all-features`, pertanto i test esistenti per entrambi i motori rimangono come gate di test di regressione anziché come criteri di accettazione attuali.

Per riabilitarli, è necessario prima completare le voci di backlog P0/P1 per PostgreSQL, Valkey e le infrastrutture condivise, fornire almeno un percorso di accettazione riproducibile basato su applicazioni reali e confermare che non entreranno nuovamente in competizione per executor condivisi o percorsi di protocollo.

## Struttura dei moduli

- `core/`: Tipi primitivi agnostici rispetto al protocollo, codifica aritmetica, serializzazione di tuple, infrastruttura per la ricerca full-text e valutazione vettorizzata delle espressioni.
- `net/`: Primitivi di rete condivisi e assemblaggio di listener multi-protocollo.
- `kv/`: Interfaccia di storage unificata (`spi`), formati compatti, motore LSM locale, transazioni MVCC, routing degli shard, RPC e compressione asincrona.
- `engine/`: Metadati del catalogo, AutoID, indici, storage transazionale, DDL online, partizionamento, ricerca full-text, directory dell'organizzazione, misurazione dell'utilizzo e change data capture.
- `sql/`: Dialetti SQL, rappresentazione intermedia, ottimizzazione dei piani, esecutore, macchina virtuale e trigger.
- `db/pg/`: Protocollo PostgreSQL, parsing, binding, accesso di rete, motore, viste di sistema e replicazione logica.
- `db/valkey/`: Protocollo Valkey, storage, server, replicazione, code, Lua, JSON e ricerca.
- `db/mariadb/`, `db/oracle/`: Protocolli e implementazioni di MariaDB e Oracle presenti nella roadmap.
- `plugin/`: Plugin di estensione integrati e adapter compatibili con l'ABI C di PG.
- `app/`: Runtime embedded, daemon di servizio, interfacce di gestione e strumenti da riga di comando.
- Stub di test e runtime di supporto per lo sviluppo.
- Casi di test per la valutazione della compatibilità di base e la verifica end-to-end.

## Avvio rapido con i container

Clona il repository autonomo [per il deployment del container AnyDB](https://github.com/anydb-run/docker) per avviare con un solo comando un ambiente di sviluppo locale a nodo singolo o una console integrata:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Servizio minimo a nodo singolo (dati persistiti in ./data/anydb)
./up.js

# Oppure avvia un ambiente di sviluppo locale con un solo clic, che include le console pgAdmin 4, phpMyAdmin e DbGate senza password
./dev.js
```

Per le reti nella Cina continentale, è possibile utilizzare l'indirizzo AtomGit `https://atomgit.com/anydb/docker.git`; per maggiori informazioni sulle opzioni di configurazione e sui parametri, consulta [docker](https://atomgit.com/anydb/docker).

## Compilazione ed esecuzione

```bash
./init.sh
cargo build -p anydb_srv
cargo build -p anydb_srv --no-default-features --features pg
target/debug/anydbd --mock --worker-core-cnt 2
target/debug/anydbd --config anydb.nt
./sh/clippy.sh
```

### Esegui i test

Esegui `./test.sh` nella radice del repository per abilitare tutte le funzionalità, eseguire i test regolari e riepilogare i fallimenti. Durante lo sviluppo, usa `-p` per selezionare i pacchetti e `--test` per selezionare i gruppi di test, evitando di compilare test non correlati. È possibile aggiungere alla fine un frammento del nome del caso di test.

```bash
./test.sh -p anydb_org --test directory
./test.sh -p anydb_valkey_server --test access --test pipeline
./test.sh -p anydb --test core_cluster_runtime_test cancel_hub_and_gc_tick
```

I casi di test di Valkey relativi a permessi, comandi, rete, pipeline e archiviazione si trovano rispettivamente in `access`, `command`, `network`, `pipeline` e `storage`. Inserisci i nuovi casi di test nella directory corrispondente e registra il modulo in `main.rs`. I test che richiedono un allocatore globale indipendente devono essere compilati separatamente.

L'interfaccia di gestione dispone di un proprio spazio di lavoro; esegui `./app/admin/test.sh` per verificare i permessi locali e le operazioni di lettura/scrittura. Aggiungendo `--all` si verificano anche la creazione effettiva del database, i gruppi di calcolo e i flussi di misurazione, ma è necessario prima compilare `anydbd`.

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

- `keyspace_prefix`: Prefisso dello spazio delle chiavi condiviso tra i motori.
- `node_id`: Identificatore del nodo univoco a livello globale.
- `auto_create_keyspace`: Indica se creare automaticamente lo spazio delle chiavi qualora non esista.
- `worker_core_cnt`: Numero di core per i worker. Il sistema alloca automaticamente un core aggiuntivo per le infrastrutture relative a CDC e GC.
- `admin_listen`: Indirizzo di ascolto per l'interfaccia di gestione e le metriche di monitoraggio.
- `default_org_timeout`: Il timeout predefinito per le organizzazioni di nuova creazione, espresso in millisecondi (`0` indica illimitato).
- `tls_mode`: La modalità di sicurezza del trasporto; supporta `disabled`, `allow` e `require`, e le ultime due richiedono la configurazione sia di `tls_cert` che di `tls_key`.
- `pg`, `mariadb`, `oracle`, `valkey`: Sezioni di configurazione indipendenti per ciascun motore; `enabled` controlla se il listener è abilitato e `plain_listen` configura l'indirizzo di ascolto in chiaro.
- `valkey.inline_value_max_byte`: La dimensione massima per l'inlining dei valori; i valori che superano questo limite vengono trattati tramite il percorso a blocchi.

## Rilasci precompilati e build multipiattaforma

Ogni volta che viene inviato un tag `pg-v*`, il workflow compila in parallelo i pacchetti di rilascio per sei target su Linux, macOS e Windows (MSVC) all'interno di un container Linux (`anydb.pg-<os>-<arch>.tar.zst` e `SHA256SUMS.txt`) e li pubblica su GitHub Releases.

Processo locale di build di prova, verifica e rilascio con un solo clic:

```bash
# Compilazione incrociata e verifica di tutti i target in locale con Docker (per impostazione predefinita utilizza la sorgente mirror di ci/env/local.env)
bun ./ci/tool/build.js
bun ./ci/tool/verify.js

# Anteprima o esecuzione del rilascio con un solo clic (aggiorna VERSION, effettua commit, tag e push su GitHub via SSH)
./dist.js --dry-run
./dist.js
```

Per le variabili d'ambiente stratificate (`ci/env/base.env`, `ci/env/ci.env`, `ci/env/local.env`), gli aggiornamenti programmati delle immagini e la documentazione degli script del workflow, consulta [Rilasci multipiattaforma e integrazione continua](https://atomgit.com/anydb/anydb/blob/main/ci/README.md).

Per i risultati dei test di stress e di confronto delle prestazioni, consulta [bench](https://atomgit.com/anydb/bench).
