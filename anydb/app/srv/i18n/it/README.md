# anydbd

`anydbd` è il daemon di servizio di anydb: lega i listener di PostgreSQL a `N` core di lavoro, affida a un core Infra dedicato il CDC del catalogo, la GC e la fatturazione, e fornisce contestualmente l'endpoint di gestione Prometheus.

Si rivolge a scenari in cui è necessario eseguire un servizio multi-tenant compatibile con PostgreSQL su un singolo host o all'interno di un container. Ogni core di lavoro lega il proprio listener `SO_REUSEPORT`, senza schedulazione centralizzata; ogni sessione appartiene a un solo core.

L'avvio di un cluster reale passa per `server::run_topology`: `anydb::run_topology` crea una topologia di binding `N + 1` (core Infra + core di lavoro), in cui ogni core di lavoro lega il proprio listener e il primo core di lavoro ospita anche l'endpoint di gestione. La configurazione `--mock` utilizza ancora `serve` single-thread, per essere pilotata direttamente dai test deterministici.

Quando si abilitano simultaneamente più funzionalità di motore, oltre a legare il listener PostgreSQL, lo stesso core di lavoro lega anche le porte predefinite degli altri motori secondo i descrittori `EngineModuleSpi` (MariaDB `3306`, Oracle `1521`, Valkey `6379`); tutti i protocolli condividono lo stesso event loop `hio`. La gestione dei protocolli dei motori non-PostgreSQL viene integrata successivamente dai rispettivi crate di servizio; l'assemblaggio attuale si occupa del listening, del numero di core di lavoro e dello spegnimento elegante.

La funzionalità `pg` abilita simultaneamente il servizio Wire e l'endpoint di gestione; quando si abilitano solo `mariadb`, `oracle` o `valkey`, `serve` lega únicamente la porta predefinita del motore corrispondente e l'endpoint di gestione non è disponibile. Ciascuna singola funzionalità è compilabile indipendentemente, senza trascinare stack di protocolli irrilevanti.

## Plugin personalizzati

`ServerApp` carica di default tutte le estensioni integrate abilitate dalle funzionalità correnti e consente di sovrapporvi estensioni personalizzate. I plugin senza stato vengono installati automaticamente all'avvio tramite `with_auto_plugin`, mentre `with_plugin` si limita a registrare l'estensione e attende il `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Esempio di estensione personalizzata")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Per i plugin che mantengono stato interno al core (es. `Rc`, `Cell`) si usano `with_plugin_factory` o `with_auto_plugin_factory`: la closure della fabbrica viene trasferita tra i core, mentre l'istanza del plugin non richiede `Send` e viene ricostruita da ciascun core di lavoro:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Un esempio completo è in `examples/custom_plugin.rs`.

Le estensioni integrate non necessarie possono essere tagliate in `Cargo.toml`, mantenendo al contempo le funzionalità di motore richieste:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

Vengono compilate soltanto quelle tra `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` e `hstore` che si sceglie di abilitare; le estensioni non abilitate e le loro dipendenze non finiscono nel binario.

## Compilazione ed esecuzione

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` usa un cluster deterministico in-process, adatto a sviluppo e test di integrazione. Senza questo parametro, legge `--pd-endpoint-li`, risolve il keyspace tramite PD, scopre gli store e crea un client TiKV reale.

Per arrestare il processo, usare `SIGTERM` o `SIGINT`: il servizio smette di accettare nuove connessioni e le connessioni inattive vengono chiuse dopo aver ricevuto `FATAL 57P01`; le sessioni ancora attive attendono al massimo `--shutdown-grace-ms`, dopodiché vengono annullate tramite token di interruzione e liberate.

Il valore `anydb_conn{state="active"|"idle"}` di `/metrics` è letto da ciascun `ServerStat` e riflette il numero corrente di sessioni attive e connessioni in attesa, non il conteggio delle istruzioni eseguite.

## Riga di comando

- `--config <PATH>`: legge il file di configurazione `.nt`.
- `--keyspace <NAME>`: nome del keyspace per l'API v2, predefinito `anydb`.
- `--keyspace-id <24-BIT>`: identificatore esplicito del keyspace.
- `--auto-create-keyspace <true|false>`: se il keyspace non esiste, lo crea tramite l'API v2 di PD; abilitato di default, un `false` esplicito sovrascrive il valore predefinito.
- `--worker-core-cnt <N>`: numero di core di lavoro SQL; è presente inoltre 1 core Infra.
- `--pin-cpu-li <0,2,4>`: elenco esplicito di CPU per il binding.
- `--default-tenant-timeout <MS>`: modello per il timeout di creazione di `CREATE TENANT`; il valore predefinito `0` indica assenza di limite.
- `--tls-mode <disabled|allow|require>`: modalità di sicurezza del trasporto; un `disabled` esplicito non viene riscritto in `allow` dalla presenza della coppia di certificati.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: certificato e chiave privata del server.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: indirici di listening per il traffico non cifrato e per TLS su porta separata; entrambi sono attivi contemporaneamente.
- `--admin-listen <ADDR>`: indirizzo dell'endpoint di gestione, predefinito `127.0.0.1:9187`.
- `--pg-port <PORT>`: porta da inserire nel nome del file del socket locale.
- `--uds-dir <DIR>`: directory per i socket locali; se impostata, ascolta inoltre su `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: periodo di grazia per lo spegnimento, predefinito `30000`.
- `--grpc-compression <none|gzip>` e `--grpc-gzip-level`, `--grpc-compress-min-byte`, `--grpc-max-decode-byte`: compressione gRPC di TiKV.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32`, `--autoid-ttl-ms`: cache di AutoID.
- `--pd-endpoint-li <A,B>`: indirizzi PD separati da virgola.
- `--mock`: usa un cluster deterministico in-process.

La priorità è fissata come segue: riga di comando > file `.nt` > valori predefiniti integrati.

## File di configurazione

```nt
keyspace: anydb
worker_core_cnt: 2
pin_cpu_li: 0, 2
plain_listen: 0.0.0.0:5432
admin_listen: 127.0.0.1:9187
default_tenant_timeout: 0
tls_mode: disabled
tikv:
  pd_endpoint_li:
  grpc_compression: none
  grpc_gzip_level: 2
  grpc_compress_min_byte: 1024
  grpc_max_decode_byte: 67108864
autoid:
  max_entries: 65536
  min_step: 8
  max_step: 32768
  max_step_i32: 4096
  ttl_ms: 60000
usage:
  flush_interval_ms: 1000
  hourly_retention_day: 90
  daily_retention_month: 24
```

Sia `autoid.max_entries` che `autoid.max_entry` sono utilizzabili; i due sono equivalenti.

`default_tenant_timeout` influisce solo sul modello di creazione quando `CREATE TENANT` non specifica esplicitamente un limite; non costituisce un limite massimo rigido durante l'esecuzione.

## Interfaccia di gestione

- `GET /healthz`: verifica di readiness, restituisce `ok`.
- `GET /livez`: verifica di liveness, restituisce `ok`.
- `GET /metrics`: dati in formato testo Prometheus, comprendenti numero di connessioni, latenza TSO, `slow_score` di TiKV, latenza CDC, scaricamento per la fatturazione, rollback di paging/bucket, risoluzione dei lock, ritentativi di Region e latenza di replica. Il numero di connessioni e il conteggio delle richieste provengono dai contatori in tempo reale dei core di lavoro e cambiano immediatamente dopo la query.

Ciascuna connessione all'interfaccia di gestione viene gestita in un task indipendente; la lettura dell'intestazione della richiesta ha un timeout e il grado di parallelismo è limitato. Client lenti non bloccano `/metrics`, `/healthz` o `/livez`.

## Rete e kernel

Il listener abilita `SO_REUSEPORT` e `TCP_DEFER_ACCEPT` e imposta sulle connessioni keep-alive e un `TCP_USER_TIMEOUT` best-effort. Si affida esclusivamente all'autoregolazione tramite i sysctl `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, senza forzare `SO_RCVBUF`, per evitare di disattivare la regolazione automatica della finestra di ricezione.
