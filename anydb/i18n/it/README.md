# AnyDB

AnyDB è un database distribuito multi-protocollo scritto interamente in Rust. Basato sul key-value store [TiKV](https://github.com/tikv/tikv) e sulla schedulazione lock-free per core, offre attualmente PostgreSQL (PG) e Valkey (Redis) come linea principale, continuando al contempo a consolidare le fondamenta condivise per organizzazioni, cataloghi, transazioni, indici e garbage collection. MariaDB (MySQL) e Oracle (IvorySQL) mantengono le proprie implementazioni e test, ma sono disabilitati di default e sono stati spostati sulla roadmap.

Consolida più protocolli su un'unica fondazione di archiviazione distribuita, multi-tenancy e metering, eliminando la necessità di mantenere cluster separati per diversi engine. Supporta inoltre un'espansione orizzontale fluida fino alla scala delle decine di milioni ed è in grado di gestire milioni di connessioni inattive.

Oltre a funzionare come database primario autonomo, AnyDB può essere agganciato direttamente come replica di un database primario PostgreSQL (PG) o Valkey (Redis) esistente per backup fuori sede, scarico di analytics in sola lettura e migrazione incrementale. Le stesse capacità per MariaDB e Oracle restano sulla roadmap.

## Supporto dei protocolli

PostgreSQL e Valkey sono abilitati sul server di default e possono essere ridotti selettivamente tramite flag di funzionalità Cargo. MariaDB e Oracle non fanno parte del set di funzionalità predefinito e richiedono un opt-in esplicito. Ogni protocollo ascolta su una porta separata e isola il proprio Keyspace utilizzando un prefisso configurabile, consentendo a un singolo cluster TiKV di ospitare più istanze AnyDB senza interferenze.

| Protocollo | Porta predefinita | Flag di funzionalità | Stato predefinito | Ambito di compatibilità e replica |
| --- | --- | --- | --- | --- |
| PostgreSQL(PG) | `5432` | `pg` | Abilitato | Protocollo PostgreSQL 19 e replica logica bidirezionale tramite `pgoutput` |
| Valkey(Redis) | `6379` | `valkey` | Abilitato | Protocollo Valkey 9.2 (RESP2 di default, con aggiornamento a RESP3 tramite `HELLO 3`), Lua 5.1/Function (RESP2 di default, con RESP3 abilitato tramite `setresp(3)`), e replica `PSYNC2`/AOF |
| MariaDB(MySQL) | `3306` | `mariadb` | Disabilitato, roadmap | Protocollo MariaDB 11.8 e replica bidirezionale del Binlog |
| Oracle(IvorySQL) | `1521` | `oracle` | Disabilitato, roadmap | Semantica basata su [IvorySQL](https://github.com/IvorySQL/IvorySQL), protocollo TNS e flussi di modifiche logiche |

Test di regressione end-to-end che coprono la compatibilità dei workflow principali con applicazioni open-source e strumenti di amministrazione sono disponibili in [compat](https://atomgit.com/anydb/compat).

## Repliche e backup fuori sede

Ingerendo lo stream di replicazione nativo di ciascun protocollo, AnyDB può sincronizzare i dati come replica senza modificare i database primari esistenti né il codice applicativo:

- Backup per il ripristino dopo disastri offsite: iscriversi alle modifiche provenienti da un primario upstream distribuito tra data center e conservarle centralmente nello stesso cluster TiKV.
- Delegare le letture e la generazione di report: gestire le query di business in sola lettura, le esportazioni statistiche e i backup per ridurre il carico sul primario sorgente.
- Prevenzione di loop bidirezionali e passaggio graduale: utilizzare gli identificatori di origine delle transazioni per evitare loop di replicazione, con supporto per il confronto delle scritture doppie e simulazioni di passaggio durante la migrazione.

## Multi-tenancy e governance

- Isolamento di organizzazioni e database: supporta identificatori di organizzazione `u64` e identificatori di database `u64`. Un'organizzazione inattiva consuma solo circa 1 KB di metadati e non le vengono assegnati thread dedicati né Region vuote.
- Pianificazione delle connessioni e disidratazione: implementa il pinning per core e loop di eventi di rete senza lock tramite [hio](https://crates.io/crates/hio). Lo stato delle connessioni inattive può essere disidratato e messo in pausa per mantenere sotto controllo il consumo minimo di memoria.
- Governance dei timeout a quattro livelli: il valore non nullo più piccolo tra i livelli organizzazione, database, utente e sessione viene utilizzato come limite di timeout, fornendo vincoli uniformi per le query lente e le transazioni di lunga esecuzione.
- Misurazione dell'utilizzo e allocazione dei costi: fornisce statistiche in tempo reale su letture e scritture, utilizzo di calcolo e storage per organizzazione, database e utente, facilitando la creazione di un sistema di fatturazione multi-organizzazione.

## Container su larga scala e segmentazione di parole in cinese

- Archiviazione per centinaia di milioni di container: i container Hash, Set, ZSet, List, Stream e Bitmap in Valkey (Redis) vengono suddivisi in sottochiavi versionate e archiviati in TiKV. I container di grandi dimensioni vengono eliminati tramite il cambio di versione combinato con una pulizia asincrona in background, mentre le risvegliate per le code di blocco sono gestite tramite stream di modifiche e notifiche inter-core.
- Segmentazione di parole in cinese e ricerca full-text: sia la ricerca full-text SQL sia Valkey Search utilizzano [mcut](https://crates.io/crates/mcut) per la segmentazione di parole in cinese e [lexf](https://crates.io/crates/lexf) per la normalizzazione delle forme lessicali al fine di costruire indici invertiti.

## Roadmap: MariaDB e Oracle

Lo scope di consegna visibile all'utente per questa fase è PostgreSQL, Valkey e la base condivisa. Le suite di protocollo, dialetto, viste di sistema, replica e compatibilità per MariaDB e Oracle rimangono nel repository e nel gate di regressione, ma non fanno parte della distribuzione predefinita:

- Le feature Cargo predefinite di `app/srv` e `app/embed` includono solo `pg`, `valkey`, `builtin_all` e `pg_abi`; per compilare MariaDB o Oracle è necessaria l'abilitazione esplicita della feature `mariadb` o `oracle`.
- Le configurazioni per i container e lo sviluppo locale impostano di default `mariadb.enabled` e `oracle.enabled` su `false`; le configurazioni di integrazione dedicate possono riattivarle.
- Le relative task card si trovano in `issue/next/`, raggruppate per suite di compatibilità, amministrazione, replica, applicazioni dell'ecosistema e prestazioni. La main line attuale non gestisce lane concorrenti per esse.
- `./test.sh` e `./sh/clippy.sh` continuano a utilizzare `--all-features`, pertanto i test esistenti per entrambi i motori rimangono un gate anti-regressione anziché un obiettivo di accettazione attuale.

La loro riabilitazione richiede di esaurire il backlog P0/P1 di PostgreSQL, Valkey e della base condivisa, di fornire almeno un percorso di accettazione riproducibile basato su applicazioni reali e di confermare che non monopolizzino nuovamente i percorsi condivisi dell'esecutore o del protocollo.

## Struttura dei moduli

| Directory | Responsabilità |
| --- | --- |
| `core/` | Tipi agnostici rispetto al protocollo, codifica aritmetica, serializzazione di tuple e valutazione vettorizzata delle espressioni |
| `codec/` | Strumenti di codifica binaria e generazione del codice |
| `kv/` | Livello di trasporto gRPC di TiKV, controllo del flusso, gestori di Keyspace e coordinamento delle transazioni |
| `engine/` | Metadati del catalogo, AutoID, indici, storage transazionale, DDL online, partizionamento e ricerca full-text |
| `pg/` | Protocollo wire PostgreSQL, ingressione di rete, SPI, replica logica e server |
| `sql/` | Parsing SQL, ottimizzatore, generazione di piani di esecuzione, viste di sistema, linguaggi procedurali e trigger |
| `plugin/` | Plugin di estensione integrati e adattatori di compatibilità con l'ABI C di PG |
| `app/` | Runtime incorporato, daemon di servizio e strumenti da riga di comando |
| `tests/` | Valutazioni di compatibilità del core e casi di test di validazione end-to-end |

## Avvio rapido con i container

Clona il repository autonomo [per il deployment di container AnyDB](https://github.com/anydb-run/docker) per avviare in un solo clic un cluster demo o un ambiente di sviluppo locale con console integrata:

```bash
git clone --depth 1 https://github.com/anydb-run/docker.git anydb-docker
cd anydb-docker

# Cluster core minimale (persistenza dati montata in ./data/pd e ./data/tikv)
./up.js

# Oppure avvia l'ambiente di sviluppo locale con un solo clic, dotato di pgAdmin 4 senza password e console phpMyAdmin
./dev.js
```

Per le reti nella Cina continentale, è possibile utilizzare l'URL AtomGit `https://atomgit.com/anydb/docker.git` in alternativa; consultare [docker](https://atomgit.com/anydb/docker) per ulteriori informazioni sulle opzioni di configurazione e sui parametri.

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

I file di configurazione utilizzano il formato [NestedText](https://nestedtext.org/) e vengono analizzati da [serde_nt](https://crates.io/crates/serde_nt):

```nt
keyspace: anydb
auto_create_keyspace: true
worker_core_cnt: 4
plain_listen: 127.0.0.1:5432
admin_listen: 127.0.0.1:9187
default_org_timeout: 0
tls_mode: allow
tikv:
  pd_endpoint_li: 127.0.0.1:2379
```

- `keyspace`: nome del Keyspace per l'API v2.
- `auto_create_keyspace`: indica se creare automaticamente il Keyspace tramite PD in caso di assenza.
- `worker_core_cnt`: numero di core per i worker. Viene allocato automaticamente un core aggiuntivo per le infrastrutture relative a CDC e GC.
- `plain_listen`: indirizzo di ascolto per i servizi in chiaro.
- `admin_listen`: indirizzo di ascolto per l'interfaccia di amministrazione e le metriche di monitoraggio.
- `default_org_timeout`: modello di timeout predefinito per le organizzazioni di nuova creazione, in millisecondi (`0` indica assenza di limite).
- `tls_mode`: modalità di sicurezza del trasporto; supporta `disabled`, `allow` e `require`.
- `tikv.pd_endpoint_li`: elenco separato da virgole degli indirizzi dei nodi PD.

Consultare [bench](https://atomgit.com/anydb/bench) per i test di stress prestazionali e i risultati comparativi.
