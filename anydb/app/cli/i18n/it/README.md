# anydb_cli

`anydb` è il punto di accesso unificato a riga di comando di anydb: è sia un client interattivo in Rust puro per PostgreSQL v3, sia uno strumento operativo completo per la gestione di organizzazioni, database, ruoli, repliche e fatturazione. Il binario si chiama `anydb`, il crate `anydb_cli` e si evita deliberatamente di dipendere da `app/embed`, in modo da poter essere compilato in parallelo con il motore embedded.

Lo strato di protocollo riutilizza direttamente il formato dei frame e il trasporto TLS presenti in [`pg/net`](https://atomgit.com/anydb/anydb/tree/main/pg/net), nonché la codifica/decodifica dei pacchetti di avvio, di SCRAM-SHA-256, `RowDescription` e `DataRow` presenti in [`pg/proto`](https://atomgit.com/anydb/anydb/tree/main/pg/proto). Lo spazio delle chiavi e i comandi di controllo dello stato vengono accessi tramite l'API HTTP PD v2, senza necessità di avviare il runtime del client TiKV.

## Caratteristiche

- Con un runtime `hio` a singolo core, le connessioni, TLS e le richieste HTTP PD vengono elaborate tutte sul core corrente, senza condivisione di stato tra i thread.
- `clap_args` gestisce l'analisi della riga di comando e fornisce automaticamente `--version` / `--help`; ogni sottocomando dispone di una propria pagina di aiuto.
- `serde_nt` viene utilizzato per leggere le configurazioni NestedText; la priorità è fissa: riga di comando > variabili d'ambiente > file `.nt` > valori predefiniti.
- L'autenticazione supporta testo in chiaro, MD5 e SCRAM-SHA-256 (RFC 5802 / 7677).
- `--sslmode disable|allow|prefer|require|verify-ca|verify-full` e `--no-tls` controllano la sicurezza del trasporto; tra questi, `--no-tls` ha la priorità più alta.
- I risultati vengono restituiti in modo unificato in formato tabella allineata, CSV o JSON; in JSON, interi, numeri in virgola mobile e valori booleani mantengono il loro tipo nativo, mentre tutti gli altri valori vengono restituiti come stringhe.
- Quando il server restituisce `42501`, il processo termina con un codice di uscita non nullo e stampa un messaggio HINT operativo.

## Compilazione ed esecuzione

```bash
cargo build -p anydb_cli
target/debug/anydb --help
```

È anche possibile eseguire direttamente:

```bash
cargo run -p anydb_cli -- shell -c "SELECT 1"
```

## Opzioni globali

| Opzione | Descrizione |
| --- | --- |
| `--host <HOST>` | Indirizzo di PostgreSQL / anydbd, predefinito `127.0.0.1` |
| `--port <PORT>` | Porta, predefinita `5432` |
| `--user <USER>` | Ruolo di accesso, specificabile come `role@org` |
| `--password <PASSWORD>` | Password; se non fornita, viene letta da `PGPASSWORD` |
| `--database <DATABASE>` | Database di destinazione |
| `--org <ORG>` | Organizzazione della sessione; ha priorità sull'organizzazione contenuta in `role@org` |
| `--keyspace-prefix <PREFIX>` | Prefisso dello spazio delle chiavi per l'API v2, predefinito `anydb` |
| `--pd <PD>` | Indirizzo HTTP di PD, predefinito `127.0.0.1:2379` |
| `--sslmode <MODE>` | `disable`, `allow`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `--no-tls` | Forza il trasporto in testo in chiaro, ignorando `sslmode` |
| `--format <FORMAT>` | `table`, `json`, `csv`; predefinito `table` |
| `--config <PATH>` | Legge un file di configurazione `.nt` |

Un `--keyspace-prefix` fornito esplicitamente viene passato ad anydbd come parametro di avvio `keyspace` e utilizzato dai sottocomandi `keyspace` / `doctor` per accedere all'API PD v2.

L'instradamento dell'accesso è coerente con `pg/server`:

1. `--org` viene passato tramite il parametro di avvio `org` e `options=-c org=...`.
2. `--user role@org` trasmette direttamente al server il nome composto del ruolo per l'analisi.
3. Per l'SNI TLS si utilizza `--host`; quando il certificato copre la convenzione `<org>.domain`, il server estrae l'org dalla etichetta più a sinistra.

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

`default_org_timeout` funge da valore di riserva per `statement_timeout` solo quando non viene specificato esplicitamente un parametro di timeout in `org create` / `org set-timeout`. La CLI non impone un limite massimo globale fisso; il limite effettivamente applicato è il valore non nullo più piccolo tra i livelli di organizzazione, database, ruolo e sessione.

## Sottocomandi

### `shell`

```bash
anydb shell
anydb shell -c "SELECT * FROM pg_roles"
anydb --user alice@acme --format json shell -c "SELECT 1"
```

`-c` può essere specificato più volte. In modalità interattiva, le istruzioni terminano con `;` e `\q`, `quit` o `exit` terminano la sessione. `RowDescription` e `DataRow` vengono analizzati direttamente dallo strato di protocollo; la modalità tabella raccoglie le righe per calcolare le larghezze delle colonne; sono supportati anche i formati CSV / JSON.

### `keyspace`

```bash
anydb keyspace list
anydb keyspace load anydb --auto-create
anydb keyspace create anydb
anydb keyspace state anydb
```

`load` esegue di default solo l'operazione di caricamento; se lo keyspace non esiste, è possibile aggiungere `--auto-create` per emettere una richiesta `POST /pd/api/v2/keyspaces`. Se lo stato non è `ENABLED`, `state` restituisce un codice di uscita non nullo.

### `org`

```bash
anydb org create acme --statement-timeout 5s --max-conn 100
anydb org list
anydb org set-timeout acme --lock-timeout 1s
anydb org set-tls acme require
anydb org use acme
anydb org drop acme --cascade
```

`org use` esegue `SET anydb.org` nella sessione corrente, ma questa impostazione non viene conservata dopo l'uscita del processo; i comandi successivi devono passare esplicitamente `--org acme`.

I parametri di timeout supportano i suffissi `ms`, `s`, `m`, `h` e `d` e generano `CREATE ORG ... WITH (...)` o `ALTER ORG ... SET (...)`.

### `database`

```bash
anydb database create app --statement-timeout 2s --max-conn 20
anydb database alter app --lock-timeout 500ms
anydb database alter app --reset all
anydb database list
```

Quando un `SET` supera il limite corrente dell'organizzazione, oppure quando un limite interno all'organizzazione viene impostato a `0`, il server restituisce `42501`; la CLI mostra l'errore così com'è e suggerisce di ridurre il valore o di contattare l'`OrgAdmin`. Un `RESET` fa sì che i sottolivelli riereditino il limite dell'organizzazione.

### `role`

```bash
anydb role create alice --login --conn-limit 5 --role-password secret
anydb role alter alice --statement-timeout 1s
anydb role alter alice --reset idle-session
anydb role list
anydb role drop alice
```

I ruoli sono archiviati in `SYS_META_ROLE` (tabella fisica 14) e isolati per organizzazione; i ruoli con lo stesso nome non sono visibili in altre organizzazioni. Anche `--conn-limit` e i limiti di timeout sono soggetti ai limiti organizzativi.

### `repl`

```bash
anydb repl pub-list
anydb repl sub-list
anydb repl slot-status
anydb repl verify-sync --table public.orders --pk id --chunk 2000 \
  --target-host replica.internal --target-password secret
```

`verify-sync` esegue la paginazione dell'insieme di chiavi tramite `ORDER BY <pk>` (ovvero `WHERE (pk...) > (last_pk...)`), calcolando in streaming e con memoria O(1) un hash XOF deterministico a 256 bit (`ihash`). Per ogni blocco vengono confrontati il numero di righe e l'hash; al primo riscontro di una discrepanza, vengono visualizzate le righe verificate e viene restituito un codice di uscita non nullo. `--sslmode` / `--no-tls` vengono applicati a entrambi i lati.

### `usage` / `billing`

```bash
anydb usage org
anydb usage database --org-id 1
anydb billing current --format json
anydb billing hourly --limit 24
anydb billing export --kind daily --out daily.csv
```

Query di sola lettura su `pg_stat_org_usage`, `pg_stat_database_usage`, `pg_billing_current`, `pg_billing_usage_hourly` e `pg_billing_usage_daily`. Quando il formato globale è `table`, `export` passa automaticamente a CSV; utilizzare `--format json` per esportare in JSON.

### `doctor`

```bash
anydb doctor
anydb --keyspace-prefix anydb doctor --format json
```

Verifica in sequenza la versione di PD, lo stato dello spazio chiavi dell'API v2, il numero di Region, l'elenco degli Store (e, se PD fornisce `slow_score`, anche questo) nonché la connessione in chiaro e la risposta a `SSLRequest` sulla porta di PostgreSQL. Se il rilevamento di PD, TiKV (numero di Region o stato degli Store) o PostgreSQL fallisce, oppure se lo spazio chiavi è assente/disabilitato, gli Store sono offline/tombolled, o `slow_score` supera 1, il programma restituisce un codice di uscita diverso da zero; viene comunque generata un'output diagnostica completa.

## Note relative a TLS

- `disable`: invia solo un `StartupMessage` in chiaro.
- `allow`: invia prima un `StartupMessage` in chiaro; se il server lo rifiuta (ad esempio restituendo `28000`), si ricollega ed esegue l'upgrade a TLS tramite `SSLRequest`. Comportamento coerente con libpq.
- `prefer`: invia prima `SSLRequest`; se il server lo accetta, esegue l'upgrade a TLS; in caso di rifiuto o fallimento dell'handshake, passa a una connessione in chiaro.
- `require`: l'upgrade a TLS è obbligatorio, ma i certificati non vengono verificati (coerente con la semantica di libpq).
- `verify-ca`: verifica la catena dei certificati, ma non il nome host; `verify-full`: verifica sia la catena dei certificati sia il nome host. Si leggono innanzitutto i certificati radice da `SSL_CERT_FILE`; se non vengono trovati, si provano in sequenza i comuni pacchetti di certificati di sistema (Debian, RHEL, Alpine e altri percorsi), per poi ricorrere infine alla directory `SSL_CERT_DIR`.

## Limitazioni note

- `repl slot-status` restituisce l'LSN grezzo presente in `pg_replication_slots`; la latenza end-to-end di `pgoutput` e del `ResolvedTs` di TiKV richiede una connessione diretta al runtime di TiKV/CDC, che questa CLI non stabilisce.
- `doctor` riporta lo stato di PD, dello spazio chiavi, del numero totale di Region, della salute degli Store (incluso `slow_score` fornito da PD) e della raggiungibilità della porta PG; la distribuzione delle Region a livello di tabella e il rilevamento dei hotspot richiedono interfacce statistiche aggiuntive di PD.

## Test

```bash
CARGO_TARGET_DIR=/tmp/anydb_w_cli cargo nextest run -p anydb_cli
```

Copertura dei test:

- Parsing di `clap_args`, priorità di configurazione di `serde_nt`, `--sslmode` / `--no-tls` e formato di destinazione `role@org`.
- Generazione SQL, analisi della durata, formattazione JSON/CSV e logica di suddivisione in chunk tramite hash.
- Simulatore di risposta PG Wire leggero, costruito su un listener `pg/net`: supporta l'autenticazione in chiaro e SCRAM-SHA-256, `shell -c`, `billing current`, la verifica tramite passaggio trasparente delle operazioni DDL `org create` e il passaggio trasparente di `42501`.
- `sslmode=allow` si ricollega ed esegue l'upgrade a TLS dopo che una connessione in chiaro è stata rifiutata con l'errore `28000`; la connessione può essere riutilizzata anche in caso di errore `hash_page`.
- Simulazione degli endpoint PD e PG per verificare che `doctor` restituisca un codice di uscita diverso da zero quando gli Store sono offline o sovraccarichi, manca il conteggio delle Region o il TLS richiesto viene rifiutato.
