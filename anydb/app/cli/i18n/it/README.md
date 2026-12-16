# anydb_cli

`anydb` è il punto di accesso unificato da riga di comando per anydb: funge sia da client interattivo in puro Rust per PostgreSQL v3 sia da strumento operativo completo per organizzazioni, database, ruoli, replicazione e fatturazione. Il binario si chiama `anydb`, la crate si chiama `anydb_cli` e, per scelta, non dipende da `app/embed`, consentendo così di essere compilata in parallelo con il motore embedded.

Lo strato di protocollo riutilizza direttamente il framing e il trasporto TLS da [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), nonché i pacchetti di avvio, SCRAM-SHA-256, `RowDescription` e la codifica/decodifica di `DataRow` da [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). I comandi relativi al keyspace e al controllo di integrità sono accessibili tramite l'API HTTP v2 di PD e non richiedono l'avvio del runtime del client TiKV.

## Funzionalità

- Sul runtime `hio` a singolo core, connessioni, TLS e richieste HTTP a PD vengono gestite tutte sul core corrente, senza stato condiviso tra thread.
- `clap_args` gestisce l'analisi della riga di comando e supporta automaticamente `--version` / `--help`; ogni sottocomando dispone di una propria pagina di aiuto dedicata.
- `serde_nt` legge la configurazione NestedText; la priorità è fissata come segue: riga di comando > variabili d'ambiente > `.nt` > valori predefiniti.
- L'autenticazione supporta testo in chiaro, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controllano la sicurezza del trasporto; `--no-tls` ha la priorità più alta.
- I risultati vengono restituiti uniformemente come tabelle allineate, CSV o JSON; in formato JSON, interi, numeri in virgola mobile e booleani mantengono i loro tipi nativi, mentre tutti gli altri valori vengono emessi come stringhe.
- Quando il server restituisce `42501`, il processo termina con un codice diverso da zero e stampa un HINT operativo.

## Compilazione ed esecuzione

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

È anche possibile eseguirlo direttamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opzioni globali

| Opzione | Descrizione |
| --- | --- |
| `--host <HOST>` | Indirizzo di PostgreSQL / anydbd, predefinito `127.0.0.1` |
| `--port <PORT>` | Porta, predefinita `5432` |
| `--user <USER>` | Ruolo di accesso, che può essere specificato come `role@org` |
| `--password <PASSWORD>` | Password; se non fornita, legge `PGPASSWORD` |
| `--database <DATABASE>` | Database di destinazione |
| `--org <ORG>` | Organizzazione della sessione; ha la precedenza sull'organizzazione presente in `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefisso del keyspace per l'API v2, predefinito `anydb` |
| `--pd <PD>` | Indirizzo HTTP di PD, predefinito `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forza il testo in chiaro, ignorando `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; predefinito `table` |
| `--config <PATH>` | Legge un file di configurazione `.nt` |

Un `--keyspace-prefix` fornito esplicitamente viene inviato ad anydbd come parametro di avvio `keyspace` e viene contemporaneamente utilizzato dai sottocomandi `keyspace` / `doctor` per accedere all'API v2 di PD.

Il routing del login è allineato a `pg/server`:

1. `--org` viene passato tramite il parametro di avvio `org` e `options=-c org=...`.
2. `--user role@org` passa direttamente al server il nome del ruolo composito per la risoluzione.
3. TLS SNI utilizza `--host`; quando un certificato sovrascrive la convenzione `<org>.domain`, il server risolve l'org dall'etichetta più a sinistra.

## File di configurazione

Esempio di configurazione NestedText:

```nt
host: db.internal
port: 5432
user: postgres
password: secret
database: postgres
org: acme
keyspace_prefix: anydb
pd: 127.0.0.1:2379
sslmode: prefer
format: json
default_org_timeout: 5s
```

`default_org_timeout` funge da fallback per `statement_timeout` solo quando non sono specificati esplicitamente parametri di timeout in `org create` / `org set-timeout`. La CLI non impone alcun limite massimo globale; il limite effettivo è il valore non nullo più piccolo tra i livelli org, database, ruolo e sessione.

## Sottocomandi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` è ripetibile. In modalità interattiva, le istruzioni terminano con `;`, mentre `\q`, `quit` o `exit` chiudono la sessione. `RowDescription` e `DataRow` vengono analizzati direttamente dallo strato di protocollo; la modalità tabella raccoglie le righe per calcolare le larghezze delle colonne; sono supportati anche CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` esegue di default un caricamento solo; se lo keyspace manca, aggiungere `--auto-create` per emettere una richiesta `POST /pd/api/v2/keyspaces`. `state` restituisce un codice di uscita non nullo quando lo stato non è `ENABLED`.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` esegue `SET anydb.org` nella sessione corrente e non persiste dopo l'uscita del processo; i comandi successivi devono passare esplicitamente `--org acme`.

I parametri di timeout supportano i suffissi `ms`, `s`, `m`, `h` e `d`, generando `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quando `SET` supera il limite corrente dell'org o imposta un limite intra-org a `0`, il server restituisce `42501`; la CLI lo visualizza così com'è e suggerisce di ridurre il valore o di contattare `OrgAdmin`. `RESET` fa sì che il livello figlio ri-erediti il limite dell'org.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

I ruoli sono archiviati in `SYS_META_ROLE` (tabella fisica 14) e sono isolati per org; un ruolo con lo stesso nome è invisibile in altri org. `--conn-limit` e i limiti di timeout sono anch'essi vincolati dal tetto massimo dell'org.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` esegue la paginazione tramite keyset con `ORDER BY <pk>` (`WHERE (pk...) > (last_pk...)`), calcolando in streaming un hash XOF deterministico a 256 bit (`ihash`) riga per riga con memoria O(1). Ogni blocco confronta il numero di righe e l'hash; alla prima discrepanza viene visualizzato il numero di righe verificate e restituito un codice di uscita diverso da zero. `--sslmode` / `--no-tls` si applicano contemporaneamente a entrambi i lati.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Query di sola lettura su `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. `export` passa automaticamente a CSV quando il formato globale è `table`; usare `--format json` per esportare in JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifica sequenzialmente la versione di PD, lo stato del keyspace dell'API v2, il numero di Region, l'elenco degli Store (incluso `slow_score` se fornito da PD) e la connettività in chiaro, oltre alla risposta a `SSLRequest` sulla porta PostgreSQL. Viene restituito un codice di uscita diverso da zero in caso di fallimento delle verifiche su PD, TiKV (numero di Region o stato degli Store) o PostgreSQL, oppure in assenza o disattivazione di un keyspace, in caso di Store offline o tombstoned, o se `slow_score` supera 1; l'output diagnostico completo viene comunque prodotto.

## Note su TLS

- `disable`: Invia solo un `StartupMessage` in chiaro.
- `allow`: Invia prima un `StartupMessage` in chiaro; se il server lo rifiuta (ad es. con `28000`), si ricollega e passa a TLS tramite `SSLRequest`. Coerente con libpq.
- `prefer`: Invia prima `SSLRequest`; passa a TLS se il server lo accetta, altrimenti ripiega su testo in chiaro se rifiutato o se l'handshake fallisce.
- `require`: L'aggiornamento a TLS è obbligatorio, ma il certificato non viene convalidato (coerente con la semantica di libpq).
- `verify-ca`: Convalida la catena di certificati ma non l'hostname; `verify-full`: convalida sia la catena che l'hostname. Il certificato radice viene letto prima da `SSL_CERT_FILE`; in caso contrario, vengono provati in sequenza i bundle di sistema comuni (Debian, RHEL, Alpine e altri percorsi), con un fallback finale alla directory `SSL_CERT_DIR`.

## Limitazioni note

- `repl slot-status` restituisce l'LSN grezzo da `pg_replication_slots`; la latenza end-to-end per `pgoutput` e `ResolvedTs` di TiKV richiede una connessione diretta al runtime di TiKV/CDC, che questa CLI non stabilisce.
- `doctor` riporta lo stato di PD, del keyspace, il numero totale di Region, la salute degli Store (incluso `slow_score` esposto da PD) e la raggiungibilità della porta PG; la distribuzione delle Region per tabella e il rilevamento dei hotspot richiedono interfacce statistiche aggiuntive di PD.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Copertura dei test:

- Parsing di `clap_args`, priorità di configurazione di `serde_nt`, `--sslmode` / `--no-tls` e formattazione del target `role@org`.
- Generazione SQL, parsing della durata, formattazione JSON/CSV e logica di suddivisione in chunk basata su hash.
- Un risponditore mock PG Wire leggero basato su un listener `pg/net`: autenticazione in chiaro e SCRAM-SHA-256, `shell -c`, validazione pass-through DDL per `billing current` e `org create`, e pass-through per `42501`.
- `sslmode=allow` si ricollega e passa a TLS dopo che il testo in chiaro è stato rifiutato con `28000`; la connessione rimane riutilizzabile dopo un errore `hash_page`.
- Simula gli endpoint PD e PG per verificare che `doctor` restituisca un codice di uscita diverso da zero quando uno Store è offline o sovraccarico, il numero di Region manca, o il TLS richiesto viene rifiutato.
