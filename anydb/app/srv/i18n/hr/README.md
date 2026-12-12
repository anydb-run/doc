# anydbd

`anydbd` je servisni demon sustava anydb: na `N` radnih jezgri veže PostgreSQL poslušnik, dok zasebna Infra jezgra obavlja catalog CDC, GC i obračun, a istodobno pruža i Prometheus upravljački kraj.

Namijenjen je scenarijima u kojima na jednom stroju ili u kontejneru treba pokrenuti višestambene PostgreSQL-kompatibilne servise. Svaka radna jezgra veže vlastiti `SO_REUSEPORT` poslušnik, bez središnje orkestracije; svaka sesija pripada samo jednoj jezgri.

Pokretanje stvarnog klastera odvija se putem `server::run_topology`: `anydb::run_topology` uspostavlja topologiju s `N + 1` vezbama (Infra jezgra + radne jezgre), pri čemu svaka radna jezgra veže vlastiti poslušnik, a prva radna jezgra istodobno obavlja upravljački kraj. Konfiguracija `--mock` i dalje koristi jednojedenični `serve`, za izravno upravljanje determinističkih testova.

Kada se istodobno omogući više značajki mehanizama, ista radna jezgra, osim veza PostgreSQL poslužnika, prema deskriptoru `EngineModuleSpi` veže i zadane priključke za ostale mehanizme (MariaDB `3306`, Oracle `1521`, Valkey `6379`), pri čemu svi protokoli dijele isti `hio` ciklus događaja. Obradu protokola mehanizama koji nisu PostgreSQL poslije preuzimaju njihovi vlastiti servisni crateovi; trenutačna konfiguracija zadužena je za posluživanje, broj radnih jezgri i uredno gašenje.

Značajka `pg` istodobno omogućuje Wire servis i upravljački kraj; kada se omogući samo `mariadb`, `oracle` ili `valkey`, `serve` veže isključivo zadani priključak odgovarajućeg mehanizma, a upravljački kraj nije dostupan. Svaka pojedinačna značajka može se samostalno kompilirati, bez uključivanja nepovezanih protokolnih hrpova.

## Prilagođeni dodaci

`ServerApp` zadanom učitava sve ugrađene proširenja omogućena trenutačnom značajkom, a na njih se mogu dodati i prilagođena proširenja. Bezstanje dodaci automatski se instaliraju pri pokretanju putem `with_auto_plugin`, dok `with_plugin` samo registrira proširenje i čeka naredbu `CREATE EXTENSION`:

```rust
use std::process::ExitCode;

use anydb_srv::{PgPlugin, PluginFuncDef, PluginManifest, ServerApp};

#[derive(Clone)]
struct HelloPlugin;

impl PgPlugin for HelloPlugin {
  fn manifest(&self) -> PluginManifest {
    PluginManifest::simple("hello_ext", "1.0", "Primjer prilagođenog proširenja")
  }

  fn func_li(&self) -> Vec<PluginFuncDef> {
    Vec::new()
  }
}

fn main() -> ExitCode {
  ServerApp::new().with_auto_plugin(HelloPlugin).run_cli()
}
```

Dodaci koji drže stanje unutar jezgre, poput `Rc` ili `Cell`, koriste `with_plugin_factory` ili `with_auto_plugin_factory`. Tvornička se lambda prenosi među jezgrama, a sama instanca dodatka ne mora implementirati `Send` jer je svaka radna jezgra ponovno izgrađuje:

```rust
let app = ServerApp::new().with_auto_plugin_factory(|| MyCorePlugin::new());
```

Potpuni primjer nalazi se u `examples/custom_plugin.rs`.

Nepotrebna ugrađena proširenja mogu se izostaviti u `Cargo.toml`, uz zadržavanje potrebnih značajki mehanizama:

```toml
anydb_srv = { default-features = false, features = ["pg", "pg_trgm", "hstore"] }
```

U binarnu datoteku uključuju se samo ona proširenja iz `pg_trgm`, `pgcrypto`, `uuid_ossp`, `citext`, `unaccent`, `fuzzystrmatch`, `pgvector` i `hstore` koja su omogućena; onemogućena proširenja i njihove ovisnosti neće biti uključene.

## Izrada i pokretanje

```bash
cargo build -p anydbd
target/debug/anydbd --mock --worker-core-cnt 2
```

`--mock` koristi deterministički klaster unutar procesa, prikladno za razvoj i integracijsko testiranje. Bez tog parametra čita se `--pd-endpoint-li`, nakon čega PD analizira keyspace, pronalazi storeove i uspostavlja stvarnog klijenta TiKV-a.

Proces se zaustavlja signalom `SIGTERM` ili `SIGINT`: servis prestaje primati nove veze, a neaktivne veze zatvaraju se nakon što prime `FATAL 57P01`; aktivne sesije čekaju najviše `--shutdown-grace-ms`, a nakon isteka roka poništavaju se putem tokena prekida i oslobađaju resursi.

Vrijednosti `anydb_conn{state="active"|"idle"}` na `/metrics` preuzimaju se iz pojedinačnih `ServerStat` i odražavaju trenutačni broj sesija i zadržanih veza, a ne broj izvršenih naredbi.

## Komandna linija

- `--config <PATH>`: čita datoteku konfiguracije `.nt`.
- `--keyspace <NAME>`: naziv keyspacea za API v2, zadan je `anydb`.
- `--keyspace-id <24-BIT>`: eksplicitni identifikator keyspacea.
- `--auto-create-keyspace <true|false>`: ako keyspace ne postoji, stvara se putem PD API v2; zadan je `true`, a eksplicitno `false` nadjačava zadanu vrijednost.
- `--worker-core-cnt <N>`: broj SQL radnih jezgri; dodatno postoji 1 Infra jezgra.
- `--pin-cpu-li <0,2,4>`: eksplicitni popis CPU-ova za vezanje.
- `--default-tenant-timeout <MS>`: predložak roka za izradu `CREATE TENANT`; zadan `0` znači da rok nije ograničen.
- `--tls-mode <disabled|allow|require>`: način sigurnog prijenosa; eksplicitno `disabled` neće se zbog certifikata preinačiti u `allow`.
- `--tls-cert <PATH>` / `--tls-key <PATH>`: serverov certifikat i privatni ključ.
- `--plain-listen <ADDR>` / `--tls-listen <ADDR>`: adresa za posluživanje bez šifriranja odnosno zasebni TLS poslušnik; obje su istodobno aktivne.
- `--admin-listen <ADDR>`: adresa upravljačkog kraja, zadan je `127.0.0.1:9187`.
- `--pg-port <PORT>`: priključak u nazivu lokalne umetnute datoteke.
- `--uds-dir <DIR>`: direktorij lokalnih umetnutih datoteka; nakon postavljanja dodatno se posluškuje `.s.PGSQL.<port>`.
- `--shutdown-grace-ms <MS>`: razdoblje opraštanja pri gašenju, zadan je `30000`.
- `--grpc-compression <none|gzip>` te `--grpc-gzip-level`, `--grpc-compress-min-byte` i `--grpc-max-decode-byte`: kompresija TiKV gRPC-a.
- `--autoid-max-entries`, `--autoid-min-step`, `--autoid-max-step`, `--autoid-max-step-i32` i `--autoid-ttl-ms`: predmemorija AutoID-a.
- `--pd-endpoint-li <A,B>`: zarezom odvojeni adresi PD-a.
- `--mock`: koristi deterministički klaster unutar procesa.

Prioritet je fiksan: naredbeni redak > datoteka `.nt` > ugrađene zadane vrijednosti.

## Konfiguracijska datoteka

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

`autoid.max_entries` i `autoid.max_entry` oba su dostupna i ekvivalentna.

`default_tenant_timeout` utječe samo na predložak u trenutku stvaranja kada `CREATE TENANT` ne navede ograničenje izričito; nije tvrda gornja granica tijekom rada.

## Administrativna strana

- `GET /healthz`: provjera spremnosti, vraća `ok`.
- `GET /livez`: provjera živosti, vraća `ok`.
- `GET /metrics`: Prometheusov tekstualni format koji obuhvaća broj veza, TSO kašnjenje, TiKV `slow_score`, CDC kašnjenje, flush obračuna, povratni mehanizam za paging/bucket, razrješavanje zaključavanja, ponovne pokušaje za Region i kašnjenje replikacije. Broj veza i brojači zahtjeva dolaze iz brojača radnih jezgri u stvarnom vremenu i mijenjaju se odmah nakon upita.

Svaka veza administrativne strane obrađuje se u zasebnom zadatku; čitanje zaglavlja zahtjeva ima vremensko ograničenje, broj istodobnih veza ima gornju granicu, a spori klijenti neće blokirati `/metrics`, `/healthz` ili `/livez`.

## Mreža i jezgra

Osluškivač omogućuje `SO_REUSEPORT` i `TCP_DEFER_ACCEPT`, a za veze postavlja keep-alive i best-effort `TCP_USER_TIMEOUT`. Oslanja se isključivo na automatsko podešavanje sysctl parametara `tcp_rmem` / `tcp_wmem` / `tcp_moderate_rcvbuf`, ne ograničava `SO_RCVBUF` i time izbjegava isključivanje automatskog podešavanja prijamnog prozora.
