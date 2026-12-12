# anydb_cli

`anydb` è l'ingresso unificato da riga di comando di anydb: è al tempo stesso un client interattivo PostgreSQL v3 implementato in Rust puro e uno strumento di gestione operativa tutto-in-uno per tenant, database, ruoli, replicazione e fatturazione. Il binario si chiama `anydb`, il crate si chiama `anydb_cli` e non dipende deliberatamente da `app/embed`, così da poter essere compilato in parallelo con il motore incorporato.

Il livello del protocollo riutilizza direttamente la frammentazione e la trasmissione TLS di [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), i pacchetti di avvio di [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto), SCRAM-SHA-256 e la codifica/decodifica di `RowDescription` e `DataRow`. I comandi keyspace e di ispezione accedono tramite l'API HTTP v2 di PD, senza bisogno di avviare un runtime del client TiKV.

## Caratteristiche

- Runtime `hio` a core singolo: connessioni, TLS e richieste HTTP PD vengono completate sul core corrente, senza stato condiviso tra thread.
- `clap_args` gestisce l'analisi della riga di comando e supporta `--version` / `--help` automatici; ogni sottocomando dispone di una propria pagina di aiuto.
- `serde_nt` legge la configurazione NestedText; la priorità è fissa: riga di comando > variabili di ambiente > `.nt` > valori predefiniti.
- L'autenticazione supporta cleartext, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controllano la sicurezza della trasmissione; `--no-tls` ha la priorità massima.
- I risultati vengono output uniformemente in formato tabella allineata, CSV o JSON; nel JSON, interi, numeri in virgola mobile e booleani mantengono i tipi nativi, mentre gli altri vengono restituiti come stringhe.
- Quando `42501` viene restituito dal server, il processo termina con codice non nullo e stampa un HINT azionabile.

## Compilazione ed esecuzione

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

È possibile anche eseguirlo direttamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opzioni globali

| Opzione | Descrizione |
| --- | --- |
| `--host <HOST>` | Indirizzo PostgreSQL / anydbd, predefinito `127.0.0.1` |
| `--port <PORT>` | Porta, predefinita `5432` |
| `--user <USER>` | Ruolo di accesso, scrivibile come `role@tenant` |
| `--password <PASSWORD>` | Password; se non specificata, viene letta da `PGPASSWORD` |
| `--database <DATABASE>` | Database di destinazione |
| `--tenant <TENANT>` | Tenant della sessione; ha la precedenza sul tenant in `role@tenant` |
| `--keyspace-prefix <PREFIX>` | Prefisso del keyspace API v2, predefinito `anydb` |
| `--pd <PD>` | Indirizzo HTTP di PD, predefinito `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forza la modalità in chiaro, ignora `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`, predefinito `table` |
| `--config <PATH>` | Legge il file di configurazione `.nt` |

Un `--keyspace-prefix` specificato esplicitamente viene inviato ad anydbd come parametro di avvio `keyspace` e, contestualmente, messo a disposizione dei sottocomandi `keyspace` / `doctor` per accedere all'API v2 di PD.

Il routing dell'accesso è allineato a `pg/server`:

1. `--tenant` viene trasmesso tramite il parametro di avvio `tenant` e `options=-c tenant=...`.
2. `--user role@tenant` passa direttamente il nome del ruolo composito al server per l'elaborazione.
3. Lo SNI TLS usa `--host`; quando i certificati sovrascrivono secondo la convenzione `<tenant>.domain`, il server ricava il tenant dall'etichetta più a sinistra.

## File di configurazione

Esempio di configurazione NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
tenant: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_tenant_timeout: 5s
```

`default_tenant_timeout` funge da valore di riserva per `statement_timeout` solo quando in `tenant create` / `tenant set-timeout` non viene specificato esplicitamente alcun parametro di timeout. La CLI non impone alcun limite massimo globale; il limite effettivo è il valore minimo non nullo tra i quattro livelli: tenant, database, ruolo e sessione.

## Sottocomandi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` è ripetibile. In modalità interattiva le istruzioni terminano con `;`; `\q`, `quit`, `exit` consentono di uscire. `RowDescription` e `DataRow` vengono analizzati direttamente dallo strato di protocollo; la modalità tabella raccoglie le righe per calcolare le larghezze delle colonne. Sono supportati anche CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` di default si limita a caricare; in caso di assenza, l'aggiunta di `--auto-create` esegue `POST /pd/api/v2/keyspaces`. `state` restituisce un codice di uscita non nullo se lo stato non è `ENABLED`.

### `tenant`

```bash
anydb tenant create acme --statement-timeout 5s --max-conn 100
anydb tenant list
anydb tenant set-timeout acme --lock-timeout 1s
anydb tenant set-tls acme require
anydb tenant use acme
anydb tenant drop acme --cascade
```

`tenant use` esegue `SET anydb.tenant` nella sessione corrente; la modifica non viene conservata dopo l'uscita del processo. Nei comandi successivi, specificare esplicitamente `--tenant acme`.

I parametri di timeout accettano i suffissi `ms`, `s`, `m`, `h`, `d` e generano `CREATE TENANT ... WITH (...)` o `ALTER TENANT ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Se `SET` supera il limite massimo del tenant corrente o imposta a `0` un limite interno al tenant, il server restituisce `42501`; la CLI lo visualizza integramente e suggerisce di ridurre il valore o di contattare `TenantAdmin`. `RESET` fa sì che i livelli subordinati riereditino il limite massimo del tenant.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

I ruoli sono archiviati in `SYS_META_ROLE` (tabella fisica 14) e isolati per tenant; i ruoli con lo stesso nome non sono visibili in altri tenant. Anche `--conn-limit` e i limiti di timeout sono soggetti al massimale del tenant.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` esegue la paginazione con keyset secondo `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calcolando in streaming riga per riga un hash XOF deterministico a 256 bit (`ihash`), con un utilizzo di memoria pari a O(1). Per ogni blocco confronta il numero di righe e l'hash; alla prima discrepanza restituisce il numero di righe verificate e un codice di uscita diverso da zero. `--sslmode` / `--no-tls` si applicano contemporaneamente a entrambi i lati.

### `usage` / `billing`

```bash
anydb usage tenant
anydb usage database --tenant-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Esegue query in sola lettura su `pg_stat_tenant_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. Quando il formato globale è `table`, `export` passa automaticamente a CSV; è possibile esportare in JSON con `--format json`.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Controlla in sequenza la versione di PD, lo stato del keyspace dell'API v2, il numero di Region, l'elenco degli Store (incluso `slow_score`, se fornito da PD) e la connettività in chiaro della porta PostgreSQL, oltre alla risposta a `SSLRequest`. Restituisce un codice di uscita diverso da zero in caso di fallimento del rilevamento di PD, TiKV (numero di Region o stato degli Store) o PostgreSQL, oppure in caso di keyspace mancante o non abilitato, Store offline, tombstone o `slow_score` superiore a 1; i risultati diagnostici vengono comunque visualizzati integralmente.

## Note su TLS

- `disable`: invia solo il `StartupMessage` in chiaro.
- `allow`: invia prima il `StartupMessage` in chiaro; se il server rifiuta (ad esempio con `28000`), si ricollega e passa a TLS tramite `SSLRequest`. Coerente con libpq.
- `prefer`: invia prima `SSLRequest`; se il server accetta, passa a TLS; in caso di rifiuto o fallimento dell'handshake, ripiega sulla comunicazione in chiaro.
- `require`: la transizione a TLS è obbligatoria, ma i certificati non vengono verificati (coerente con la semantica di libpq).
- `verify-ca`: verifica la catena dei certificati, ma non il nome host; `verify-full`: verifica sia la catena dei certificati sia il nome host. Per il certificato radice si legge prima `SSL_CERT_FILE`; in assenza di esso, si provano in sequenza i bundle di sistema comuni (percorsi su Debian, RHEL, Alpine, ecc.), infine si ripiega sulla directory `SSL_CERT_DIR`.

## Limiti noti

- `repl slot-status` restituisce il LSN grezzo di `pg_replication_slots`; la latenza end-to-end di `pgoutput` e il `ResolvedTs` di TiKV richiedono una connessione diretta al runtime di TiKV/CDC, che questa CLI non stabilisce.
- `doctor` fornisce informazioni su PD, keyspace, numero totale di Region, stato di salute degli Store (incluso `slow_score` esposto da PD) e raggiungibilità della porta PG; per la distribuzione delle Region per tabella e l'individuazione dei hotspot sono necessarie ulteriori interfacce statistiche di PD.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Copertura dei test:

- Parsing di `clap_args`, priorità di configurazione di `serde_nt`, formattazione di `--sslmode` / `--no-tls` e del target `role@tenant`.
- Generazione SQL, analisi delle durate, formattazione JSON/CSV e logica di suddivisione degli hash in blocchi.
- Un mock PG Wire responder leggero implementato con il listener `pg/net`: autenticazione in chiaro e SCRAM-SHA-256, `shell -c`, `billing current`, verifica esatta del DDL `tenant create` e pass-through di `42501`.
- Con `sslmode=allow`, dopo che la comunicazione in chiaro è stata rifiutata con `28000`, la connessione viene ripristinata e aggiornata a TLS; in caso di errore in `hash_page`, la connessione può comunque essere riutilizzata.
- Si simulano gli endpoint di PD e PG per verificare che `doctor` restituisca un codice di uscita diverso da zero in presenza di Store offline o sovraccarichi, numero di Region mancante o rifiuto di TLS obbligatorio.
